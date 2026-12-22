# Review instructions

Failure in this repo means somebody reads or publishes on a channel they have no token for, a client that keeps up gets disconnected or misses messages, or an upgrade loses the API keys. That's always Important.

- A claim about behavior needs a file and a line as evidence.
- If a bug is part of a pattern, say so, so every case gets fixed.
- When the pumps, the send queue or a rate limit changes, check that a subscriber that is reading survives the largest burst the limits allow, and that an idle one that answers pings stays connected. Both have been cut off by mistake before.
- When a credential check in `internal/auth` or `internal/server` changes, check that a test covers the refusal, and that a key store it can't read still answers 503, not 401.
- When reconnecting changes in `clients/js/src/index.ts`, check that a temporary refusal such as `RATE_LIMITED` keeps the channel, and that closing one subscription leaves the others on that channel alone.
- When `deploy/deploy.sh` changes, check that a step that fails still leaves a working server running.
- A change that makes a test, `scripts/check.sh`, the Stop hook or a workflow less strict is Important, even when CI is green.
- Skip lockfiles, generated files and anything CI already checks.
- Style and naming are a Nit. Report five of those at most.
