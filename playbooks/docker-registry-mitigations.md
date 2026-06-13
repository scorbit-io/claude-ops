<!-- Governing: SPEC-0002 REQ-1 (markdown as sole instruction format), REQ-3 (Playbook Document Structure), REQ-8 (no build step), REQ-9 (self-documenting), REQ-11 (Playbook Tier Gating) -->
# Playbook: Docker Registry Network Mitigations

**Tier**: 3 (Opus) minimum — modifies daemon configuration

## When to Use

Apply when ANY of the following symptoms are observed on a host that runs Docker builds (CI runners, build hosts):

- `dockerd` journal repeatedly logs `net/http: TLS handshake timeout` against `registry-1.docker.io` (Docker Hub)
- BuildKit job logs show `failed to do request: Head "https://registry-1.docker.io/...": net/http: TLS handshake timeout` during `[internal] load metadata for docker.io/library/...` steps
- CI jobs fail very early with image-pull errors despite the host having normal connectivity to other endpoints
- Docker Hub `ratelimit-remaining` header from `https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest` (with token from `auth.docker.io/token?service=registry.docker.io&scope=repository:ratelimitpreview/test:pull`) is approaching zero

**Do NOT use this playbook if** the failures are against a private registry, GHCR, or any non-`docker.io` registry — those have different root causes and remediations.

## Prerequisites

- Confirm the host is one we manage (not a vendor-controlled runner)
- Confirm `dockerd` version supports `registry-mirrors` reload via SIGHUP (Docker 23.0+ does)
- Confirm there is no existing pull-through cache or mirror configured (run `docker info | grep -A4 "Registry Mirrors"` first — if mirrors are already listed, skip to the diagnosis section to verify they are healthy rather than re-introducing them)
- Note any in-flight builds — even though `systemctl reload docker` does NOT restart the daemon, treat this as a sensitive operation

## Host Access

This playbook requires `method: root` or `method: sudo` on the target host (writes to `/etc/docker/daemon.json`, runs `systemctl reload docker`, runs new container). If access is `method: limited`, follow the limited-access fallback in the tier prompt.

## Diagnosis (do this first)

1. **Confirm Docker Hub is the failing endpoint, not GitHub or others**
   ```bash
   for h in registry-1.docker.io api.github.com ghcr.io; do
     printf "%-30s " "$h"
     ssh <user>@<host> curl -s -o /dev/null -w "tls=%{time_appconnect}s code=%{http_code}\n" --max-time 12 "https://$h/v2/" 2>&1
   done
   ```
   If only `registry-1.docker.io` is slow / returning errors, this playbook applies.

2. **Check whether mitigations are ALREADY in place**
   ```bash
   ssh <user>@<host> docker info 2>/dev/null | grep -A4 "Registry Mirrors"
   ssh <user>@<host> docker ps --filter name=registry-cache --format '{{.Names}} {{.Status}}'
   ```
   If a `registry-cache` container is running and `Registry Mirrors` already lists `127.0.0.1:5000`, the mitigation is in place — this is a different problem (likely cache disk full, cache crashed, upstream genuinely unreachable). Skip to "If It Doesn't Work" rather than re-applying.

3. **Check the rate-limit headers from this IP**
   ```bash
   ssh <user>@<host> bash -c '
     TOKEN=$(curl -s --max-time 10 "https://auth.docker.io/token?service=registry.docker.io&scope=repository:ratelimitpreview/test:pull" | python3 -c "import sys,json;print(json.load(sys.stdin)[\"token\"])");
     curl -s -I --max-time 10 -H "Authorization: Bearer $TOKEN" "https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest"
   ' | grep -iE "^ratelimit|^http/"
   ```
   `ratelimit-remaining: <low>;w=21600` indicates anonymous-pull quota exhaustion as a contributing factor.

## Steps

The mitigation has three layers; apply in order, stopping when symptoms clear.

### Layer 1: Add registry mirror (no restart required, lowest risk)

Adds `mirror.gcr.io` (Google's public Docker Hub mirror for `library/*`) as a fallback. Safe to apply with active jobs.

1. **Back up the current daemon config**
   ```bash
   ssh <user>@<host> sudo cp /etc/docker/daemon.json /etc/docker/daemon.json.bak.$(date +%Y%m%d-%H%M%S)
   ```

2. **Read the current config**
   ```bash
   ssh <user>@<host> sudo cat /etc/docker/daemon.json
   ```
   Plan the edit: add a top-level `"registry-mirrors": ["https://mirror.gcr.io"]` key. Preserve all existing keys and indentation. If `registry-mirrors` already exists, append rather than replace.

3. **Write the updated config and validate JSON before installing**
   Write to a temp file first; only move into place if `python3 -c 'import json; json.load(open(...))'` succeeds. A malformed daemon.json will cause docker to fail to reload — never write directly.

4. **Reload (do NOT restart)**
   ```bash
   ssh <user>@<host> sudo systemctl reload docker
   ```

5. **Verify**
   ```bash
   ssh <user>@<host> docker info 2>/dev/null | grep -A2 "Registry Mirrors"
   ssh <user>@<host> sudo journalctl -u docker --since "30 seconds ago" --no-pager | grep -i "Reloaded configuration"
   ```

### Layer 2: Stand up a local pull-through cache

Apply if Layer 1 alone does not resolve the failures, or proactively on hosts with multiple concurrent runners. Uses a `registry:2` container on `127.0.0.1:5000` to cache layers locally.

1. **Confirm disk space** (cache will grow with unique pulled layers; budget ~10 GB minimum)
   ```bash
   ssh <user>@<host> df -h /var/lib/docker
   ```

2. **Pull `registry:2` and create a persistent volume**
   ```bash
   ssh <user>@<host> docker pull registry:2
   ssh <user>@<host> docker volume create registry-cache
   ```

3. **Run the cache container**
   ```bash
   ssh <user>@<host> docker run -d \
     --name registry-cache \
     --restart=always \
     -p 127.0.0.1:5000:5000 \
     -v registry-cache:/var/lib/registry \
     -e REGISTRY_PROXY_REMOTEURL=https://registry-1.docker.io \
     -e REGISTRY_STORAGE_DELETE_ENABLED=true \
     registry:2
   ```
   Bind to `127.0.0.1` ONLY — never expose the cache to a public interface.

4. **Verify the cache is healthy**
   ```bash
   ssh <user>@<host> curl -s -o /dev/null -w "cache: code=%{http_code}\n" --max-time 5 http://127.0.0.1:5000/v2/
   ```
   Expect HTTP 200.

5. **Update daemon.json to make the cache the FIRST mirror**, with `mirror.gcr.io` as fallback. The local cache must be `http://127.0.0.1:5000` (not https). The host must already have `127.0.0.0/8` in `Insecure Registries` (verify with `docker info`); this is usually the default. Apply the same back-up → write-temp → validate → move → reload sequence as Layer 1.

   Final mirror list:
   ```json
   "registry-mirrors": [
       "http://127.0.0.1:5000",
       "https://mirror.gcr.io"
   ]
   ```

6. **Verify the cache is being used**
   ```bash
   ssh <user>@<host> docker pull <some-library-image-not-locally-cached>
   ssh <user>@<host> docker logs registry-cache --tail 20
   ssh <user>@<host> curl -s http://127.0.0.1:5000/v2/_catalog
   ```
   Expect cache logs to show the pull and `_catalog` to list the new repository.

### Layer 3: Authenticate to Docker Hub

This is a per-user docker-client change, not a daemon change. It bumps anonymous-pull quota (100/6h shared per IP) to authenticated-pull quota (200/6h per account). Lowest priority once Layers 1 and 2 are in place — the mirrors handle the bulk of pulls without auth.

This step REQUIRES human input (a Docker Hub account + a Personal Access Token). Do NOT attempt to create accounts or generate tokens autonomously. Notify the human via Apprise with the request:

```bash
apprise -t "Claude Ops: Docker Hub auth needed on <host>" \
  -i markdown \
  -b "## Docker Hub Auth Request

To finish the registry mitigation on **<host>**, please:
1. Create (or use existing) Docker Hub account at https://hub.docker.com
2. Account Settings → Personal Access Tokens → Generate New Token
3. Description: \`<host>-runners\`, Permissions: \`Public Repo Read-only\`
4. Reply to this notification with the username + token

We will then write the auth blob to \`~/.docker/config.json\` for the runner users so all pulls authenticate." \
  "$CLAUDEOPS_APPRISE_URLS"
```

When credentials are received, write them via `docker login` as each runner user (do NOT use `echo password | docker login` in shell history; use `--password-stdin`).

## Verification

After applying any layer:

1. Re-run a pull that was previously failing:
   ```bash
   ssh <user>@<host> docker pull <previously-failing-image>
   ```
   Expect success in seconds with no TLS timeouts.

2. Watch the dockerd journal for 5 minutes for any `TLS handshake timeout` recurrence:
   ```bash
   ssh <user>@<host> sudo journalctl -u docker -f --since "5 minutes ago" | grep -iE "tls|timeout"
   ```

3. Confirm in-flight CI jobs were not interrupted (the reload should have preserved them):
   ```bash
   ssh <user>@<host> ps -ef | grep "Runner.Worker" | grep -v grep
   ```
   Expect the same PIDs as before the reload.

## If It Doesn't Work

- **`docker info` does NOT show the new mirror after reload**: dockerd silently rejected the reload due to malformed JSON. Check `sudo journalctl -u docker --since "1 minute ago"` for the rejection reason. Restore the backup and re-edit.
- **Cache container starts but pulls still time out**: verify the cache is bound to `127.0.0.1` (not just `5000:5000` which would expose it on `0.0.0.0`), and verify `127.0.0.0/8` is in `Insecure Registries`. If not, `dockerd` will refuse to use the `http://` mirror.
- **Cache container crashes or is unreachable after warm-up**: check disk space (`df -h /var/lib/docker`), check `docker logs registry-cache` for `no space left on device` or upstream errors. Falling back to `mirror.gcr.io` should keep builds working while you investigate.
- **Pulls succeed but only for `library/*` images, not third-party (`docker.io/<org>/<image>`)**: `mirror.gcr.io` only mirrors official images. The local pull-through cache covers everything (Layer 2). If only Layer 1 is in place and you need third-party coverage, escalate by adding Layer 2.
- **Symptoms persist after all three layers**: this playbook does not apply — the failure is upstream of Docker Hub itself or the host's network egress. Notify human; do not attempt further infrastructure changes.

## Rollback

To revert all changes from this playbook:
```bash
ssh <user>@<host> docker rm -f registry-cache
ssh <user>@<host> docker volume rm registry-cache
ssh <user>@<host> sudo cp /etc/docker/daemon.json.bak.<timestamp> /etc/docker/daemon.json
ssh <user>@<host> sudo systemctl reload docker
```
