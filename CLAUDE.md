# wirefan

Single-binary Go WebSocket fanout server: channel pub/sub with HMAC-signed subscribe tokens, for one small Ubuntu 24.04 VPS from any provider. `ARCHITECTURE.md` says where things are, `docs/DESIGN.md` why, and `docs/PROTOCOL.md` what goes over the wire.

Run `bash scripts/check.sh` before you call a change done. CI runs it too, and adds two checks it leaves out:
- One 65-second keepalive test in `internal/conn`, which `-short` skips. After changing the pumps, pings or timeouts, run `go test -race ./internal/conn` yourself.
- The `vuln` job. If it fails on a change that didn't touch dependencies, a new Go advisory is out. Fix that in a commit of its own that bumps the Go patch release everywhere it's named, like 8d9a691 did.

After a change in `clients/js/src`, run `npm run vendor:web` in `clients/js` and never edit `web/wirefan-client.js` by hand. The demo page serves that build, and CI fails when it's stale.

## Ethan's Windows PC
Go and gcc (WinLibs) are often not on PATH in spawned shells. If one is missing, put these first on PATH: `C:\Program Files\Go\bin` and `C:\Users\ethan\AppData\Local\Microsoft\WinGet\Packages\BrechtSanders.WinLibs.POSIX.UCRT.LLVM_Microsoft.Winget.Source_8wekyb3d8bbwe\mingw64\bin`. Without gcc the build still succeeds, but the SQLite store fails at startup, because `mattn/go-sqlite3` needs CGO.

## Demo server
https://wirefan.ethanyucetepe.dev/ is a GCP e2-micro in project `wirefan-demo-ey`, us-east1-b. SSH as `ethan@` with `~/.ssh/wirefan_vps`, upgrade with `deploy/deploy.sh`.

## Rules
- 1.x is frozen by `docs/COMPATIBILITY.md` (protocol, HTTP API, flags, env vars, metric names, key DB), because upgrading within 1.x is promised to be safe. Add, but never remove, rename or change what something means. `internal/` and the subscribe-token layout aren't covered.
- Follow the plan by default. Departing from `docs/superpowers/plans/2026-05-04-wirefan-implementation.md` needs a justification noted at the diff site. One commit per task. Known departures from the spec's locked-in features: no OTel hook (feature 7), slow-consumer policy and resource limits hardcoded with no flags (features 4 and 8), a 10 s pong wait with no read deadline (feature 5), and a sharded pool sized to `GOMAXPROCS`, not NumCPU x2 (feature 9).
- Tokens are signed with one server-held HMAC secret, new on every boot (option b in `docs/DESIGN.md` 5.3). Per-key signing (option a) was rejected, so don't revive it without a spec change.
- `sendChanSize` (256, `internal/conn/conn.go`) has to stay above the per-key burst (200, `cmd/wirefan/main.go`), so raise them together. Otherwise a burst the limits allow overflows the send queue, and clients that are reading get disconnected.
- Frames that carry client data go through `marshalFrame` in `internal/conn/handler.go`. `json.Marshal` escapes HTML, which inflates the payload.
- Don't lock a channel for a whole broadcast. That lock was removed in 803d7a9, because one paused subscriber held up every publisher. Order is only promised per subscriber.
- A feature that starts goroutines extends `internal/server/leak_test.go`. Only the ping goroutine is tested in `internal/conn` instead (`TestPingGoroutineEndsWithConn`), because no other package can shorten the keepalive timers.

## Settled, or not for 1.x
- Settled, so don't reopen them: `GET /v1/keys` leaves out `SecretHash`, a slow consumer gets its 1008 close before its context is cancelled (both aa2c0a5), and `X-Forwarded-For` counts only from a proxy in `WIREFAN_TRUSTED_PROXIES` (5621483).
- Reopen the design before starting on multi-process fanout, presence member lists or join/leave events, message history or replay, per-key signing secrets, or OTel tracing. Publishing `@wirefan/client` to npm is planned for v1.2 (`ROADMAP.md`).
- Still hardcoded, and fine to turn into a flag, because that only adds: the backpressure policy and the per-key rate (`cmd/wirefan/main.go`), and the per-conn limits and caps (`internal/conn/conn.go`).
