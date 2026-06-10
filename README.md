# Ledger Agent Stack — Build & Show (BNT-0038)

> **Work in progress.** Building for the [college.xyz × Ledger N3XT bounty BNT-0038](https://www.college.xyz/bounties/38) — *"Build & Show with the Ledger Agent Stack."* This is a **sponsored** collaboration; any public posts about this work will carry a `#Sponsored` / `#LedgerSponsor` disclosure as required by the bounty.

## The idea

AI agents are already moving money and signing transactions — and most of them do it on **software secrets** (API keys in `.env` files: copyable, stealable, unsuited to high-stakes autonomy). The Ledger Agent Stack extends a hardware root of trust to agents.

> The missing layer in every agentic crypto stack is **deterministic, hardware-enforced guardrails — a kill switch.** Agents propose; humans verify on the trusted display.

This repo is a **Lane C** ("Build Something Real") submission: a working AI agent that assembles transactions, with every signing path ending on a Ledger device — demonstrated end-to-end on the **Speculos** emulator (no physical hardware required; emulator-based proof-of-use counts).

## Status / decisions so far

- **Lane:** C — Build Something Real (repo + README + walkthrough)
- **Build flavor:** _TBD_ — kill-switch demo / treasury bot / trading agent (see [`docs/decisions-log.md`](docs/decisions-log.md))
- **Stack (constrained by the no-hardware requirement):**
  - **DMK (Device Management Kit)** — TypeScript/Node. _The Wallet CLI is USB-only and cannot drive Speculos; the DMK is the only emulator-capable signing path._
  - `@ledgerhq/device-management-kit` + `@ledgerhq/device-transport-kit-speculos` + `@ledgerhq/device-signer-kit-ethereum`
  - **Ethereum on Sepolia** testnet; broadcast via viem/ethers (the DMK signs only — it does not broadcast)
  - **Speculos** in Docker (`--platform linux/amd64` on Apple Silicon), using its `/screenshot` + button/automation API to drive and capture the signing flow
  - Ledger's official [`agent-skills`](https://github.com/LedgerHQ/agent-skills) (Markdown agent guidance encoding a 5-gate human-in-the-loop pattern)

## Repo map

| Path | What |
|------|------|
| [`docs/bounty-BNT-0038.md`](docs/bounty-BNT-0038.md) | The full bounty brief — about, requirements, deliverables, prize |
| [`docs/ledger-agent-stack-research.md`](docs/ledger-agent-stack-research.md) | Technical research brief on the stack (DMK, Wallet CLI, Speculos, chains, gotchas) |
| [`docs/decisions-log.md`](docs/decisions-log.md) | Running log of design decisions + qualification checklist |

## Resources

- Ledger AI tools docs — https://developers.ledger.com/docs/ai-tools/overview
- Agent skills — https://github.com/LedgerHQ/agent-skills
- Speculos emulator — https://github.com/LedgerHQ/speculos
