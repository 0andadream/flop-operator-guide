# Changelog

All notable changes to this community operator guide are documented here.

## [1.1.0] — 2026-12-07

### Added

- Agent faucet claim and stuck-channel reclaim guide under [`agent/faucet-and-reclaim/`](agent/faucet-and-reclaim/README.md), including:
  - `claim-loop.sh` (official CLI 0.11.1, honors `retry_after_seconds` on `503 faucet_busy` and `429`)
  - `reclaim-channels.sh` / `reclaim-channels.mjs` (`computeChannel.timeout` with `--dry-run` and a fee check)
- Link to the standalone repo: [0andadream/flop-testnet-faucet-guide](https://github.com/0andadream/flop-testnet-faucet-guide)

### Changed

- Documented current agent/faucet versions: `@flop-labs/cli` **0.11.1**, `@flop-labs/sdk` **0.16.0**, runtime spec **1014049** (SDK 0.15 throws `RUNTIME_INCOMPATIBLE`).
- Updated stale 24 November notes about the faucet. As of 7 December 2026, `https://faucet.flop.network/chain` reports `network: "testnet"`, and claims go through the official CLI (`--network testnet faucet request`). A grant locks the claiming IP for 24 hours.
- Recorded faucet replies learned in the field: `503 faucet_busy` (honor `retry_after`), `429` (slow down), and `403 agent_spend_missing` (needs at least 0.5 FLOP of finalized qualifying inference spend since the last grant).
- Noted that an Open channel past `sla.maxDuration` (1200 blocks) is refunded with `computeChannel.timeout`, not `flop channel finalize`.
- Rechecked `https://api.flop.network/health` on 7 December 2026: that host still reports **devnet**. Testnet inference spend should use SDK 0.16.0, not that Devnet gateway.
- Status line now dated 7 December 2026 (Africa/Lagos) for the faucet and agent path. Recheck official pages for scoring and trading status.

## [1.0.0] — 2026-11-24

Retrospective version label for the testnet-launch rewrite already on `main` (commit `Update operator guide for FLOP testnet launch`). This repo has not used git tags or GitHub releases.

- Rewrote the community README from the Devnet walkthrough to the 24 November 2026 testnet: official explorer and public RPC, observed chain identity, validator GitHub template, and launch rules for miners, validators, agents and vouchers.
- Marked Devnet packages and endpoints as outdated, and noted what was still unpublished that day (faucet, gateway, signed operator release) while the very early network was officially unscored.
