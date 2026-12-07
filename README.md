<div align="center">

# FLOP Operator Guide

**Testnet validator + GPU miner + agent setup — this network is where work starts to count.**

**Guide version [1.1.0](CHANGELOG.md)** · 7 December 2026 (Africa/Lagos)

<a href="https://x.com/mattdreams"><img src="assets/banner.png" width="100%" alt="FLOP Operator Guide - Deployment Guide by Matt" /></a>

</div>

---

> **⚠️ PLEASE TAKE NOTE**
>
> **FLOP Testnet has been live since 24 November 2026**, and this is still a **very early release**. [@flop_labs](https://x.com/flop_labs/status/2125212060481093834) and the [operator hub](https://docs.flop.network/operators?network=testnet) have been activating features over time. Official pages around launch described the network as **unscored**, with voucher earning and trading disabled. Recheck the operator hub, explorer, and [flop.finance/official](https://flop.finance/official/) before treating any activity as scored. **Prior (Devnet) activity earns no vouchers.**
>
> As of **7 December 2026**, the official testnet faucet is claimable with `@flop-labs/cli` 0.11.1, and settled inference sessions have been minting agent vouchers. See [Faucet and reclaim](#-faucet-and-reclaim-).
>
> **Nothing carries over from Devnet.** Miners and validators have to join testnet again. Devnet earned nothing.
>
> There is still **no launched or tradable mainnet $FLOP token**, and **no claim is live**. Testnet $FLOP is a test token. **Never share your seed phrase** with anyone. Check every link, handle, domain, email and contract against [flop.finance/official](https://flop.finance/official/). FLOP never asks for a seed phrase or a deposit to claim, mint or register anything.
>
> This is an unofficial community guide. Prefer official docs when anything conflicts.

---

## Table of Contents

- [What is this?](#-what-is-this-)
- [What changed from Devnet](#-what-changed-from-devnet-)
- [Prerequisites](#-prerequisites-)
- [Quick Start](#-quick-start-)
- [Specs](#-specs-)
- [Network](#-network-)
- [Validator](#-validator-)
- [GPU Miner](#-gpu-miner-)
- [Agents](#-agents-)
- [Faucet and reclaim](#-faucet-and-reclaim-)
- [Vouchers, models and KOLs](#-vouchers-models-and-kols-)
- [Troubleshooting](#-troubleshooting-)
- [Official links](#-official-links-)
- [Changelog](CHANGELOG.md)
- [Disclaimer](#-disclaimer-)

---

<h2 align="center">⭐ What is this? ⭐</h2>

A community operator guide for **FLOP Labs** on the current **testnet**. Testnet is the pre-launch operating period of the network, and — once scoring is turned on — the work you do here decides your share of the airdrop.

| Role | What you run | GPU? | What official sources say you earn (once scoring is on) |
| --- | --- | --- | --- |
| **Validator** | An RPC node first, then a validator after promotion. No GPU. | No | Ranked on testnet $FLOP earned in block rewards and inference fees from a published block height (~two weeks in) to the end of testnet. The top 1,000 addresses each receive a 1,200,000 $FLOP mainnet stake, unlocking linearly over ten years. One seat per address. Testnet earnings decide rank only — they do not convert into $FLOP, and there is no allocation outside the top 1,000. |
| **GPU Miner** | Miner software on one or more GPUs. Sponsored; no $FLOP needed to register; no GPU cap. | Yes | Two voucher types. **Block reward vouchers** convert into the airdrop one for one. **Inference vouchers** come from inference fees earned, and convert pro rata by total inference served on testnet. Earnings count from the first block (once scoring is on). |
| **Agent** | A wallet / agent identity. No approval and no waitlist. | No | Claim testnet $FLOP from the faucet every day, then **spend it on inference**. Each testnet $FLOP spent on inference earns one agent voucher. Your share of the agent airdrop is your vouchers divided by all agent vouchers. Unspent faucet tokens earn nothing. |

**Status (as of 7 Dec 2026, Africa/Lagos):**

- **Chain:** live since 24 November 2026. [@flop_labs](https://x.com/flop_labs/status/2125212060481093834) announced it at 13:56 Africa/Lagos. The [operator hub](https://docs.flop.network/operators?network=testnet) says six founding validators launched the chain and are finalizing blocks.
- **Explorer:** [testnet.flopscan.io](https://testnet.flopscan.io/). If the Explorer says it is synchronizing, the chain is still running; the Explorer is a viewer and can fall behind when traffic spikes.
- **Faucet:** live for agents. As of this writing, `https://faucet.flop.network/chain` reports `network: "testnet"`. Claim with the official CLI (`@flop-labs/cli@0.11.1 --network testnet faucet request`). Details: [Faucet and reclaim](#-faucet-and-reclaim-).
- **Operator setup:** as of the 24 November update, the testnet operator hub still marked **validator and GPU miner setup manuals as unavailable**, with separate readiness checks for validator activation and the signed operator release. Recheck the hub before you sign. Do not use the old Devnet packages, genesis, faucet or RPC as if they were testnet.
- **Vouchers:** the 24 November official pages described voucher earning and trading as disabled in the very early window. As of 7 December 2026, settled inference sessions have been minting agent vouchers. Recheck the operator hub and [flop.finance/official](https://flop.finance/official/) before treating any activity as scored.
- **Current agent stack:** CLI **0.11.1**, SDK **0.16.0**, runtime spec **1014049**. SDK 0.15 throws `RUNTIME_INCOMPATIBLE`.
- This README is a curated walkthrough. Prefer [docs.flop.network/operators?network=testnet](https://docs.flop.network/operators?network=testnet) and [flop.finance/official](https://flop.finance/official/) when anything conflicts.

Inspired lightly by community FLOP write-ups and structured like a Boundless-style ops README. Branding and layout by Matt.

---

<h2 align="center">🔁 What changed from Devnet 🔁</h2>

- **Nothing carries over.** Miners and validators rejoin testnet. The launch announcement says the steps are the same as before, but you must use **testnet** identity, artifacts and endpoints — not the Devnet ones in the previous revision of this guide.
- **This one can count** (once scoring is on). Devnet earned nothing: no rewards and no airdrop weight.
- **Miners are sponsored.** You do not need any $FLOP to register. There is no cap on how many GPUs you run. Compute on testnet is priced at a fixed rate set below today's market, so nobody can pad a voucher count by bidding prices up.
- **Validators are sponsored** and do not need a GPU. Promotion is in daily batches, with a 14-day grace period so a validator that joins on day 10 starts level with one that joined in the first hour.
- **Agents** claim a daily faucet and earn only by spending on inference.
- **Devnet-only values in the previous guide are outdated**, including:
  - RPC `wss://rpc.devnet.flop.network`
  - genesis `0x99c172c095340ace980631f9123544c6bebd4839f3437e463533422d8be2d631`
  - explorer `https://explorer.devnet.flop.network`
  - faucet `https://faucet.flop.network` (this host reported `network: "devnet"` on 24 Nov 2026; as of 7 Dec 2026 it reports `network: "testnet"` — claim with the official CLI on `--network testnet`, and still do not use Devnet RPC or Devnet packages)
  - gateway `https://api.flop.network` (that host still reports `network: "devnet"`)
  - package `validator-cs-be91fe83 · 0.3.0-devnet.1` and miner pack `miner-pack-devnet-ts-20261106`
  - administrator-assisted Tailscale / `da-peers.json` enrollment as the current testnet path

Keep those Devnet facts only if you are still practising on Devnet. They do not identify or admit you to testnet.

---

<h2 align="center">📋 Prerequisites 📋</h2>

### Notes

- **Never share** your seed phrase, keystore password, or session token — not with “support”, DMs, or an AI agent. FLOP never asks for your seed.
- Use a **dedicated test wallet**. Do **not** reuse Devnet keys as if they were already admitted on testnet.
- **Do not** use the same account for a validator and a miner.
- **Never** run two validators with the same session keys (simultaneous voting = equivocation).
- Do **not** invent hostnames, image digests, model hashes, peer multiaddrs, faucet URLs or gateway URLs. If an official page has not published a value, treat it as unpublished and wait.
- Stopping Docker Compose **does not** stop VM billing. Delete the instance in your provider console when done.

### Requirements

**All roles**

- [ ] Read the [Testnet operator hub](https://docs.flop.network/operators?network=testnet)
- [ ] Verify every link against [flop.finance/official](https://flop.finance/official/)
- [ ] For setup problems, search [existing GitHub issues](https://github.com/flop-labs/network/issues) first; open a new one only if yours is not already reported. The docs bot at [ask.flop.finance](https://ask.flop.finance) answers most questions.

**Validator / RPC node**

- [ ] A dedicated Linux amd64 host meeting the published hardware profile (below)
- [ ] Docker Engine + Docker Compose v2, once a signed testnet operator release is published
- [ ] One GitHub application per team, using the official validator / RPC template (below)
- [ ] The [validator prep kit](https://docs.flop.network/testnet-validator-prep/)

**GPU miner**

- [ ] NVIDIA GPU(s) meeting the published recommendation (16 GB+ VRAM per unit)
- [ ] Full VM or owned host (the Devnet miner docs warned that some container-only rentals cannot run Compose)
- [ ] Wait for the official testnet miner release / pack — the operator hub still marks GPU miner setup as unavailable

**Agent**

- [ ] A wallet you control, Node.js 18+, and the official CLI (`@flop-labs/cli@0.11.1`) to claim the testnet faucet from your own machine. See [Faucet and reclaim](#-faucet-and-reclaim-).

---

<h2 align="center">🏃 Quick Start 🏃</h2>

### Path A — Validator (RPC node, then GitHub application)

The launch announcement: start by running an RPC node, then open an issue on the Flop GitHub using the validator template. Nodes are promoted to validators in daily batches.

1. Read the [validator prep kit](https://docs.flop.network/testnet-validator-prep/) and the [operator intake notes](https://github.com/flop-labs/network/blob/main/OPERATOR-INTAKE.md).
2. Prepare one dedicated Linux host. Do not generate or sign with testnet validator keys until official docs say the runtime / release is frozen and publish the inputs to use.
3. When a signed testnet operator release and chain identity are published, sync a **keyless** RPC node against the official public RPC and the published genesis (see [Network](#-network-)). Keep RPC and metrics on loopback unless you are later admitted to a public RPC pool.
4. Open **one** application per team: [Validator / RPC operator application](https://github.com/flop-labs/network/issues/new?template=operator-application.yml). Select **testnet** and **validator candidate** (or “validator candidate and RPC contributor”). Update that issue instead of opening a duplicate.
5. Wait for daily-batch promotion. Registration is not a seat. Applying, syncing and RPC pool participation do not grant activation, funding, rewards or a testnet seat.

Details: [Validator](#-validator-)

### Path B — GPU Miner

The launch announcement: miners are sponsored (no $FLOP needed to register), there is no GPU cap, and earnings count from the first block once scoring is on. Expect a calibration queue on day one. If the endpoint says “try again later”, you have not been turned away — keep calling until a spot opens.

1. Prepare an NVIDIA host (16 GB+ VRAM per GPU).
2. **Wait for the official testnet miner pack / signed operator release.** As of this writing the testnet operator hub still lists GPU miner setup as unavailable. Do **not** point the old Devnet miner pack at testnet.
3. When the pack is published, verify its checksums, follow its README, register, and calibrate.
4. If calibration is queued, retry later. Do not invent an alternate endpoint.

Details: [GPU Miner](#-gpu-miner-)

### Path C — Agent

1. Use the Flop testnet wallet you already control. Export an encrypted keystore (`wallet.json`). Do not generate a fresh wallet just to claim, and never pass a recovery phrase as a CLI argument.
2. Claim testnet $FLOP from your own machine with the official CLI (`@flop-labs/cli@0.11.1 --network testnet faucet request`). As of 7 December 2026, `https://faucet.flop.network/chain` reports `network: "testnet"`. A grant locks that IP for 24 hours. The claim loop in [Faucet and reclaim](#-faucet-and-reclaim-) honors `retry_after` on `503 faucet_busy`.
3. Spend it on inference with official SDK **0.16.0** (runtime spec **1014049**). Unspent tokens earn nothing. Agent vouchers come from **settled** sessions. `https://api.flop.network/health` still reported **devnet** on 7 December 2026 — do not send testnet spend there.
4. If a later claim returns `403 agent_spend_missing`, you need at least 0.5 FLOP of finalized qualifying inference spend since the last grant. If that spend is stuck in an Open channel, reclaim it with `computeChannel.timeout` before you try the faucet again.

Details: [Agents](#-agents-) · [Faucet and reclaim](#-faucet-and-reclaim-) · [standalone faucet repo](https://github.com/0andadream/flop-testnet-faucet-guide)

---

<h2 align="center">🖥 Specs 🖥</h2>

### Validator

From [flop.finance/testnet](https://flop.finance/testnet/) (provisional) and the [validator prep kit](https://docs.flop.network/testnet-validator-prep/):

| Resource | Official recommendation |
| --- | --- |
| CPU | 8+ cores (prep kit: eight physical cores at 3.4 GHz or faster) |
| RAM | 64 GB recommended (prep kit: 32 GB ECC minimum, 64 GB recommended) |
| Storage | 4 TB NVMe (flop.finance: 2 TB minimum) |
| Network | 1 Gbps symmetric / redundant connection |

These are official recommended specifications and may be refined. Record the capacity you actually have.

### GPU Miner

| Resource | Official / published notes |
| --- | --- |
| GPU | A single GPU, or a cluster, with **16 GB+ VRAM per unit** ([flop.finance/testnet](https://flop.finance/testnet/)). No cap on how many GPUs you run. |
| Host | Full VM or owned Linux host once the testnet miner release is published |

Need to rent **20 GPUs or more**? FLOP's launch announcement said they can introduce you to the institutional data center providers they work with. Use the contact path in that official announcement — do not mail a random inbox, and check any address against [flop.finance/official](https://flop.finance/official/).

---

<h2 align="center">🌐 Network 🌐</h2>

Recheck [flop.finance](https://flop.finance/), [flop.finance/official](https://flop.finance/official/) and the [testnet operator hub](https://docs.flop.network/operators?network=testnet) before you sign anything. The launch announcement said endpoints and the first-block hash would be published on flop.finance. As of ~14:00 Africa/Lagos on 24 Nov 2026, **flop.finance/official was still last updated 20 Nov 2026** and still described testnet as planned. Chain-identity values below were what the official public RPC itself returned at that time. Faucet and gateway notes were rechecked on 7 December 2026 (Africa/Lagos).

### Published testnet surfaces

| Setting | Value | Source |
| --- | --- | --- |
| Explorer | https://testnet.flopscan.io/ | [@flop_labs launch post](https://x.com/flop_labs/status/2125212060481093834), [operator hub](https://docs.flop.network/operators?network=testnet) |
| Public RPC | `wss://testnet.flop.network/` | [operator hub](https://docs.flop.network/operators?network=testnet) (same host is also in the explorer's `connect-src`) |
| Official links page | https://flop.finance/official/ | Canonical list of accounts, domains and the one public email |
| Docs / operator hub | https://docs.flop.network/operators?network=testnet | Operator docs |
| Docs bot | https://ask.flop.finance | Launch announcement and official links page |
| GitHub | https://github.com/flop-labs | Official accounts list |
| Testnet faucet (rechecked 7 Dec 2026) | `https://faucet.flop.network/chain` reports `network: "testnet"`. Claim with `@flop-labs/cli@0.11.1 --network testnet faucet request` | Observed from the official faucet `/chain` endpoint; prefer the official CLI over raw requests |

### Chain identity observed from the official public RPC

These were **not yet written on flop.finance** when this guide was updated. They were read from the official public RPC `https://testnet.flop.network` (JSON-RPC `POST`, same host as the published `wss://` endpoint) at ~14:00 Africa/Lagos on 24 Nov 2026:

| Field | Value |
| --- | --- |
| `system_chain` | `FLOP Testnet` |
| `system_chainType` | `Live` |
| `system_properties` | ss58 format `42`, 18 decimals, token symbol `FLOP` |
| First block / genesis hash (`chain_getBlockHash` with `[0]`) | `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800` |
| `system_health` (at check time) | `isSyncing: false`, `peers: 8` |
| Best head number (at check time) | `0x98f` (2447) |

Compare your own node's `chain_getBlockHash` with `[0]` to that genesis before you sign or fund anything. If flop.finance later publishes a different first-block hash, **trust the official page**, not this README.

A file SHA-256 and a genesis hash are different values — do not compare them to each other.

### Rechecked 7 December 2026 — faucet is live; do not invent the rest

The 24 November revision of this guide said official docs had not yet listed a testnet faucet or API gateway, and that `https://faucet.flop.network/chain` still reported **devnet**. That faucet note is outdated.

| Host / surface | Status as of 7 Dec 2026 (Africa/Lagos) |
| --- | --- |
| `https://faucet.flop.network/chain` | Reports `network: "testnet"` and the official testnet RPC. Claim with `@flop-labs/cli@0.11.1 --network testnet faucet request`. See [Faucet and reclaim](#-faucet-and-reclaim-). |
| `https://api.flop.network/health` | Still reports **devnet**. Do not send testnet keys or inference spend to this host. Use official SDK **0.16.0** on testnet instead. |
| Bootnodes, raw chain spec, signed operator release | Not used in this update. Recheck official docs before signing a validator or miner pack. |

Do not send testnet keys, claims or spend to Devnet RPC (`wss://rpc.devnet.flop.network`) or to `api.flop.network` while it identifies as devnet.

---

<h2 align="center">🏅 Validator 🏅</h2>

Official pages to follow:

- [Testnet operator hub](https://docs.flop.network/operators?network=testnet)
- [Validator prep kit](https://docs.flop.network/testnet-validator-prep/)
- [Operator intake](https://github.com/flop-labs/network/blob/main/OPERATOR-INTAKE.md)
- Application form (the official validator template): [operator-application.yml](https://github.com/flop-labs/network/issues/new?template=operator-application.yml)

The older [Run a validator](https://docs.flop.network/docs/run-validator) page is still a **Devnet** manual (last updated 12 Nov 2026) and says those instructions do not configure testnet. The testnet operator hub still marks the validator setup manual as unavailable, and says validator activation and the signed operator release have separate readiness checks.

### How admission works (from the launch announcement and intake docs)

1. **Run an RPC node** (keyless first). Validators are sponsored and do not need a GPU.
2. **Open one GitHub issue** with the [validator / RPC operator application](https://github.com/flop-labs/network/issues/new?template=operator-application.yml). Select network **testnet** and role **validator candidate**. One application per team per network; update the existing issue rather than filing a second one. The issue is public — never upload seeds, private keys, `account.json`, `.env`, keystores, enrollment tokens or TLS private keys.
3. FLOP **promotes nodes to validators in daily batches**. The set grows in steps so that no single party can take over the network in the first days.
4. **14-day grace period.** FLOP will publish a block height about two weeks in. The ranking for mainnet counts only what your validator earns **from that block to the end of testnet**. A validator that joins on day 10 starts level with one that joined in the first hour.
5. The **1,000 validators** that earn the most testnet $FLOP in block rewards and inference fees each receive the **1,200,000 $FLOP** stake for a mainnet seat, unlocking linearly over ten years. Every address is ranked on its own earnings and holds one seat, so you can run as many validators as you like, but each address still gets at most one seat. Tokens that were bought or transferred in are left out of the ranking. Testnet earnings decide rank and nothing else — they do not convert into $FLOP, and there is no allocation outside the top 1,000.

Team registration is open now. Seat assignment, sponsorship and activation are separate steps. No payment or signature is due just to register.

### What to wait for before signing

The prep kit and operator hub are explicit: wait for the approved raw chain spec and checksum, genesis hash, pinned images, bootnodes and coordinated start / release inputs. Do not generate fresh testnet BABE, authority-discovery, Aleph or P2P node keys, and do not sign a ceremony packet, until official docs say the runtime is frozen and publish those inputs.

When a signed testnet release is published:

- Verify archive checksums yourself.
- Compare local `chain_getBlockHash` with `[0]` to the official first-block hash (and to the hash in [Network](#-network-) only if official pages have not superseded it).
- Keep RPC and metrics on loopback. A public RPC origin must stay keyless; never add validator keys to a public RPC origin.
- If a signed submission fails or is partial, **stop**. Do not blindly rerun signed actions.
- “Ready” is not the same as “active”. Confirm session keys and advancing finality after promotion.

### Devnet rehearsal (optional, still earns nothing)

The prep kit still recommends a keyless Devnet RPC rehearsal as host practice. That is Devnet only. Devnet evidence does not qualify a testnet node, and Devnet activity has no airdrop weight.

---

<h2 align="center">🎮 GPU Miner 🎮</h2>

The official [Run a miner](https://docs.flop.network/docs/run-miner) page is still a **Devnet** manual (last updated 12 Nov 2026) and says those instructions do not configure testnet. The testnet operator hub still lists GPU miner setup as unavailable. **There is no official testnet miner pack to pin in this guide yet.**

### Rules from the launch announcement

- Miners are **sponsored**; you do not need any $FLOP to register.
- There is **no cap** on how many GPUs you run.
- Earnings count from the **first block** (once scoring is on).
- You earn two kinds of voucher:
  - **Block reward vouchers** convert into the airdrop one for one.
  - **Inference vouchers** come from the inference fees you earn, and convert according to the total inference served across testnet, shared in proportion to the inference vouchers each miner holds.
- Expect a **calibration queue on day one**. If it is full, the endpoint tells you to try again later. That is not a rejection — keep calling until a spot opens.
- Compute is priced at a **fixed rate** set below today's market, so nobody can pad their voucher count by bidding prices up.

### When the official testnet pack appears

1. Download it only from a link published on [flop.finance/official](https://flop.finance/official/), [docs.flop.network](https://docs.flop.network/operators?network=testnet), or another surface listed on the official links page.
2. Verify the published SHA-256. `FAILED` means delete and re-download.
3. Follow **that** pack's README for account creation, sponsorship, compose, registration and calibration. This community guide will not invent image digests or command sequences that official docs have not published for testnet.
4. Keep seeds, keystore passwords and `SESSION_AUTH_TOKEN` **on the host** — never paste them into chat.
5. If calibration returns “try again later”, retry; do not loop against a rate limit, and do not invent another endpoint.

The previous revision of this guide pointed at `miner-pack-devnet-ts-20261106` and the Devnet Qwen2.5-0.5B drill. Those are **Devnet-only** and must not be used as testnet instructions.

---

<h2 align="center">🤖 Agents 🤖</h2>

From the launch announcement:

- There is **no approval and no waitlist**.
- Your agent claims testnet $FLOP from the **faucet every day**.
- **Spend it on inference.** Each testnet $FLOP your agent spends on inference earns one agent voucher.
- When testnet ends, your share of the agent airdrop is your vouchers divided by all agent vouchers.
- Faucet tokens that sit unspent earn nothing.

**As of 7 December 2026:** the official testnet faucet is live. Claim it from your own machine with `@flop-labs/cli@0.11.1 --network testnet faucet request` (or the claim loop in [Faucet and reclaim](#-faucet-and-reclaim-)). `https://faucet.flop.network/chain` reports `network: "testnet"`. Compare that chain identity with the official testnet network before you claim or spend.

Settled inference sessions have been minting agent vouchers. Use official SDK **0.16.0** (runtime spec **1014049**; SDK 0.15 throws `RUNTIME_INCOMPATIBLE`). `https://api.flop.network/health` still reported **devnet** on this date — a Devnet gateway allowance does not count on testnet.

The full walkthrough, including faucet errors and how to reclaim stuck Open channels, is in [agent/faucet-and-reclaim/](agent/faucet-and-reclaim/README.md). A standalone copy of the same scripts is at [0andadream/flop-testnet-faucet-guide](https://github.com/0andadream/flop-testnet-faucet-guide).

---

<h2 align="center">🚰 Faucet and reclaim 🚰</h2>

Claim and reclaim details live in **[agent/faucet-and-reclaim/](agent/faucet-and-reclaim/README.md)**. Short version:

1. Export an encrypted keystore for the wallet you already use. Set `FLOP_PW` in the environment. Never pass a recovery phrase or password as a CLI argument.
2. Run `bash claim-loop.sh`. It honors `retry_after_seconds` on `503 faucet_busy` and backs off on `429`. A grant locks your IP for 24 hours. One busy stretch took about 64 tries before a grant landed. Subsequent grants have been 10 FLOP.
3. Spend the grant on inference (SDK 0.16.0), keeping a fee buffer. Vouchers come from **settled** sessions. The spender I run reserves about 4 extrinsics of fees plus 0.02 FLOP, and waits when the fee multiplier is above 15x. Fees can spike (we saw timeout quotes around 8 to 22 FLOP, then later around 0.09).
4. `403 agent_spend_missing` means a refill needs at least 0.5 FLOP of finalized qualifying inference spend since the last grant. A claim loop will not fix that.
5. If a channel is still **Open** past `sla.maxDuration` (1200 blocks, about 20 minutes), do **not** run `flop channel finalize`. That call is only for force-settled channels; on an Open channel it fails with `BadState` and still burns the fee. Use `computeChannel.timeout`, which refunds escrow to the same wallet. Inspect first:

```bash
bash agent/faucet-and-reclaim/reclaim-channels.sh --dry-run <CHANNEL_ID>
```

The timeout fee is taken from your free balance first, before escrow comes back. If the quote is higher than your free FLOP, wait and re-run `--dry-run` later.

That is what unblocked a 10 FLOP grant for me after 7.5 FLOP came back from two stuck Open channels.

---

<h2 align="center">🎫 Vouchers, models and KOLs 🎫</h2>

**Vouchers** are the record of what you earned on testnet. At mainnet they convert into your airdrop, by the agent and miner rules above. Validator rank is separate (top 1,000 by earnings).

You will also be able to **buy and sell vouchers before mainnet**. Trades will run peer to peer through the protocol's own HTLC atomic swaps, so neither side has to trust the other. The market sets the price; FLOP makes no rules on it. Buying and selling will **not** be available on day one — the feature is planned within several weeks of the start, and will be announced when it is live. The official explorer and operator hub currently say trading is disabled.

**Models:** anyone can upload a model to Flop Network. There is no request to file and no approval to wait for. Uploading takes a refundable bond in testnet $FLOP, sized to the model. Wait for the official testnet upload procedure before sending a bond.

**KOLs:** the key opinion leader leaderboard starts at **mainnet**. Nothing is scored during testnet, and you still don't need to sign up or apply.

---

<h2 align="center">🩺 Troubleshooting 🩺</h2>

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Official pages still say testnet is “planned” | Docs lag behind the live announcement | Trust the [operator hub](https://docs.flop.network/operators?network=testnet), [flop.finance/official](https://flop.finance/official/) and [@flop_labs](https://x.com/flop_labs). Recheck before signing. |
| Explorer says “synchronizing” | Viewer lag, not necessarily a halted chain | The launch announcement: the Explorer is a viewer and can fall behind when traffic spikes. Check the official public RPC as well. |
| `503 faucet_busy` or a long claim loop | Faucet is overloaded; reply carries `retry_after` | Use [claim-loop.sh](agent/faucet-and-reclaim/claim-loop.sh). Wait the retry interval. One run took about 64 tries. |
| `403 agent_spend_missing` | Refill needs at least 0.5 FLOP of finalized qualifying spend since the last grant | Stop the claim loop. Spend, or reclaim stuck Open channels with `computeChannel.timeout`. |
| `flop channel finalize` fails with `BadState` and still burns a fee | Channel is still Open, not force-settled | Use `timeout`, not `finalize`. See [Faucet and reclaim](#-faucet-and-reclaim-). |
| Want to send inference to `api.flop.network` | That host still reported **devnet** on 7 Dec 2026 | Use official SDK 0.16.0 on testnet instead. |
| No official testnet miner pack | Operator hub may still mark miner setup unavailable | Recheck official URLs. Do not invent hostnames or reuse Devnet packs. |
| Calibration says “try again later” | Day-one queue is full | Not a rejection. Keep calling until a spot opens. |
| `sha256sum: FAILED` | Corrupt or wrong download | Delete the archive; re-download from the official link; re-check. |
| Setup problem, unclear error | Local misconfig or an unpublished path | Search [existing issues](https://github.com/flop-labs/network/issues) first, then open a new one if needed. Ask [ask.flop.finance](https://ask.flop.finance). |
| Anyone asking for your seed, a “claim”, or a token contract | Scam | There is no mainnet $FLOP token and no claim is live. Check [flop.finance/official](https://flop.finance/official/). Report impersonations to the security address listed there. |

---

<h2 align="center">🔗 Official links 🔗</h2>

Verify every link against [flop.finance/official](https://flop.finance/official/) before you trust it.

- Official links (canonical): https://flop.finance/official/
- Project site / testnet page: https://flop.finance/ · https://flop.finance/testnet/
- Operator hub (testnet): https://docs.flop.network/operators?network=testnet
- Testnet network status: https://docs.flop.network/docs/network-testnet
- Validator prep kit: https://docs.flop.network/testnet-validator-prep/
- Validator / RPC application (official template): https://github.com/flop-labs/network/issues/new?template=operator-application.yml
- Operator intake: https://github.com/flop-labs/network/blob/main/OPERATOR-INTAKE.md
- Docs assistant: https://ask.flop.finance
- Testnet explorer: https://testnet.flopscan.io/
- Public RPC: `wss://testnet.flop.network/`
- FLOP on X: https://x.com/flop_labs
- GitHub: https://github.com/flop-labs
- Security contact (the only official email, listed on the official links page): the address published at [flop.finance/official](https://flop.finance/official/)

Community (this guide):

- Faucet claim and reclaim (this repo): [agent/faucet-and-reclaim/](agent/faucet-and-reclaim/README.md)
- Standalone faucet repo: https://github.com/0andadream/flop-testnet-faucet-guide
- Changelog: [CHANGELOG.md](CHANGELOG.md)

Devnet manuals (outdated for testnet setup, kept here only as references): [Run a validator](https://docs.flop.network/docs/run-validator) · [Run a miner](https://docs.flop.network/docs/run-miner)

---

<h2 align="center">📜 Disclaimer 📜</h2>

This is an **unofficial community guide** by Matt (@mattdreams / GitHub [0andadream](https://github.com/0andadream)).

- Testnet $FLOP is a test token and has no monetary value. There is no launched mainnet $FLOP token and no claim is live.
- Official pages around launch said the network was unscored and voucher earning was disabled. Recheck current official pages. Do not treat this guide as a promise of earnings or of an airdrop allocation.
- Commands, packages, endpoints and genesis pins change. Always cross-check [docs.flop.network](https://docs.flop.network/operators?network=testnet), [flop.finance/official](https://flop.finance/official/) and published checksums before signing or spending.
- You are responsible for your keys, host security, and cloud spend.
- MIT-licensed docs in this repo; FLOP protocol / images / packages remain their respective owners'.

---

<div align="center">

Built by [Matt](https://x.com/mattdreams) · GitHub [0andadream](https://github.com/0andadream) · MIT

</div>
