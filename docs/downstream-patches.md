# Downstream patch ledger

Status: current for the direct upstream `v0.12.10` synchronization

The fork-only runtime and test-harness changes below are preserved by
`archive/fork-private-main-c55165a8` at
`c55165a8b042715e6e613028d3d3039fff79d90f`. They are not selectively carried
into the v0.12.10 runtime candidate. The archive branch is the recovery point;
this ledger is only an index of what was deliberately left behind.

| Archived patch | Former surface | Candidate disposition |
| --- | --- | --- |
| GitHub App installation tokens | `adapters/githubappauth`, daemon wiring, Go dependencies | archived; upstream v0.12.10 source is authoritative |
| Linear credential isolation | `runtime/runtimeenv`, tmux and ConPTY launch paths | archived; upstream v0.12.10 source is authoritative |
| Read-only Linear intake | tracker domain/config, adapter, observer, and CLI config | archived; upstream v0.12.10 source is authoritative |
| Bot-review continuation | project config and lifecycle reactions | archived; upstream v0.12.10 source is authoritative |
| Commented-review refresh | SCM observer provider timestamps and thread hashes | archived; upstream v0.12.10 source is authoritative |
| tmux integration-test isolation | `tmux_integration_test.go` and test environment | archived; upstream v0.12.10 source is authoritative |
| Symphony workflow scheduler | workflow issue-run runtime and state machine | retired and archived |

Published SQLite migrations are the exception required by the repository
contract. Their immutable files and the append-only reconciliation checks stay
in the candidate solely so existing fork databases can upgrade; they do not
authorize restoring the archived runtime behavior. See
[`upstream-migration-map.md`](upstream-migration-map.md) for the exact source
paths, destination paths, commits, and hashes.

## Retained candidate corrections

The candidate retains bounded release-quality corrections that remain visible
relative to upstream v0.12.10. They are not a fork of AO lifecycle behavior:

| Correction | Surface | Removal condition |
| --- | --- | --- |
| Desktop telemetry opt-out gates Sentry initialization | `frontend/src/main.ts` | upstream ships the same opt-out contract and its regression check passes without the patch |
| Favicon reads are bounded before decoding and while streaming | `frontend/src/main/browser-view-host.ts` | upstream bounds both data URLs and HTTP response bodies equivalently |
| OAuth callback commits are generation- and PKCE-fenced | `frontend/src/main/cloud-auth.ts` | stale callbacks cannot overwrite a newer sign-in or sign-out in upstream tests |
| Mobile pairing configuration updates are serialized | `backend/internal/httpd/controllers/mobile.go` | concurrent mutations are lossless upstream |
| Tailscale teardown failures remain observable | `backend/internal/httpd/controllers/mobile.go` | upstream returns the teardown failure instead of hiding it |

The landing-page rendering patches retained during the v0.12.8 review also
remain because removing them reproduces the recorded React Doctor errors. They
stay bounded to the existing demo components and are not generalized into
product runtime code.
