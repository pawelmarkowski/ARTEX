# Fork customizations

What `fork-main` adds to upstream `BaaRai/ARTEX`, and why it must stay. Last rebuilt on upstream
`b750e3f2` (2026-12-24). List the current difference with `git diff main...fork-main --stat`.

The fork runs ARTEX as an isolated security validation worker in Kubernetes: PodSecurity
`restricted`, non-root, read-only root filesystem, no outbound messaging. The upstream image
starts as root, ships brute-force and L2 tools, and can post findings to chat services. Details of
the runtime are in [sysait-hardening.md](sysait-hardening.md) (PLAT-26).

## What must stay

| Customization | Files | Why | Without it |
|---|---|---|---|
| Hardened image | `Dockerfile.hardened` | UID 1000, no setuid files, offensive L2/brute-force tools removed, tool caches outside `/root` | The pod is refused by PodSecurity `restricted`, or tools fail on the read-only filesystem |
| Writable directories at startup | `start.sh`, `cmd/artex/main.go` | `emptyDir` mounts start empty; the data directory, `$HOME/.cache` and the bbot links must be created | bbot and browser tools fail in a fresh pod |
| External channel kill switch | `server/external_channels_gate.go` and its calls in `server/notifier.go`, `notify_api.go`, `chatbridge.go`, `chatbridge_api.go`, `server.go` | `ARTEX_DISABLE_NOTIFY=1` (or `ARTEX_DISABLE_EXTERNAL_CHANNELS=1`) blocks notifications and chat bridges, so findings cannot leave through them | Upstream ignores the variable: the channels work again and nothing reports it |
| WebFetch dial logs | `agent/webfetch.go` (`logWebFetchDialErrors`) | Shows whether a failed fetch was the proxy, DNS or the gate; proxy credentials are removed from the logged proxy URL | Egress failures in the isolated cluster cannot be diagnosed from the pod log |
| Image publishing | `.github/workflows/fork-ghcr.yml` | Tests, then publishes `Dockerfile.hardened` to `ghcr.io/pawelmarkowski/artex` | No hardened image is built |
| GHCR cleanup | `.github/workflows/fork-cleanup.yml` | Removes old images and artifacts. Scheduled workflows run only from the default branch, so with `main` as default the cron does not fire | Storage grows |
| Upstream triage bot off | `.github/workflows/bot.yml` deleted | It answers issues and pull requests on behalf of the upstream project | The bot replies in this fork |
| bbot skill text | `skills/bbot-recon/SKILL.md` | Does not point agents to `subfinder` and `nmap`, which the hardened image lacks | Agents call missing tools |

`.github/scripts/bot.sh` and its tests stay, because upstream `ci.yml` runs them.

## Syncing with upstream

1. Update `main` from upstream, then `git switch fork-main && git merge main`.
2. Two files are copies of upstream files, so git reports **no conflict** when the original changes.
   Carry upstream changes over by hand each time, or the image keeps old versions and CVEs:
   - `Dockerfile` -> `Dockerfile.hardened`
   - `.github/workflows/ci.yml` -> `.github/workflows/fork-ghcr.yml`
3. Look for new ways to send messages. Every path that calls `notify` or `chatbridge` must check
   `ExternalChannelsDisabled()`. This has happened: upstream added `runChatBridgeApprovals` and
   `Deliver`, which bypass `chatBridgeRunner.Run`; the check in `openBridge` covers them.
4. Run `go test ./server -run ExternalChannels` and `go test ./agent -run WebFetch`.

## Dropped on purpose

- **Planner end-turn nudge**: upstream solved it in #676 (our PR #691 was closed as superseded).
  Adding it back would relaunch the planner twice.
- **Tolerating DNS failure behind a proxy** (`intercept/target_gate.go`): not ported. Upstream now
  requests unapproved names without resolving them, but an approved name that does not resolve is
  still blocked with `resolve_failed`, also behind a proxy. If the cluster cannot resolve external
  names, this has to be redesigned against the current gate; the old patch weakens its fail-closed
  check.
