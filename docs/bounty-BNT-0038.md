# BNT-0038 — Build & Show with the Ledger Agent Stack

- **Source:** https://www.college.xyz/bounties/38
- **Sponsor:** Ledger N3XT (Content)
- **Status:** Open · Posted Jun 2 · **Deadline Jun 12 (23:59 CET)**
- **Prize pool:** $5,000 USD — *$100 for each of the first 50 valid submissions · 5 Ledger Flex™ raffled randomly among participants · best content reshared by Ledger.*
- **Tags:** AI Agents · Agentic Economy · Hardware Security · Web3 · Open Source · intermediate

## About the brief

AI agents are already moving money, signing transactions, and operating autonomously — and most of them do it on software secrets (API keys in `.env` files: copyable, stealable, unsuited to high-stakes autonomy). Ledger spent years building the hardware root of trust for humans. The Agent Stack extends it to agents. LLMs gave us intelligence. Agents gave us action. Hardware gives us control.

**No physical Ledger device on hand? You can still qualify.** Speculos — Ledger's open-source device emulator (github.com/LedgerHQ/speculos) — reproduces the device screen and the full signing flow, so you can demonstrate the CLI/DMK end-to-end without hardware. Emulator-based submissions count as valid proof-of-use.

### What Ledger shipped — 4 open-source components

- **DMK Skills** — SDK to talk to a Ledger device from any app; agent-readable instruction sets (ETH/BTC/SOL/Cosmos + FIDO2 human-in-the-loop)
- **Ledger Wallet CLI** — agentic entry point; agent assembles a tx → you review on the device → device signs → CLI broadcasts. Hardware in the loop by default.
- **Ledger Enterprise CLI** — scriptable Enterprise API, HSM-anchored policies
- **Ledger Multisig CLI** — programmatic treasury bots, scheduled transfers, payroll — every signing path ends on a Ledger device

> The idea to land: the missing layer in every agentic crypto stack is **deterministic, hardware-enforced guardrails** — and Ledger just shipped it as open-source primitives any builder can drop in.

### Pick a lane (your format)

- **A — Zero to Signed Transaction** (beginner-friendly): install the CLI/DMK, wire it into your agent, show the signing flow ending on a Ledger device.
- **B — When Your Agent Has No Kill Switch:** editorial breakdown of why software-only security fails for agents touching value.
- **C — Build Something Real:** an AI trading agent / treasury bot / multisig workflow → repo + README + walkthrough.

### To qualify

Genuinely use the DMK/Wallet CLI (include proof) · post on X or LinkedIn, tag **@Ledger**, and add **#Sponsored** or **#LedgerSponsor** · fill the form. Live until Friday June 12, 23:59 CET.

## Requirements (8)

1. You actually use the DMK or Wallet CLI (proof required — command, signing flow, or repo)
2. Your post is public on X or LinkedIn and tags **@Ledger**
3. Your post includes a clear, visible **#Sponsored** or **#LedgerSponsor** disclosure (paid collaboration — legally required)
4. You are at least 18 years old
5. One submission per person
6. No security or financial/investment claims you can't back
7. You are not located in an excluded territory and not on any sanctions list (see full T&C)
8. Ledger employees and their family members are not eligible

## Deliverables (6)

1. A project built with the Ledger Agent Stack (DMK and/or Wallet CLI)
2. A public post on X or LinkedIn (video, written post, or thread) showing your build
3. The **@Ledger** tag in your post
4. A visible **#Sponsored** or **#LedgerSponsor** disclosure in your post
5. Proof you used the DMK or Wallet CLI (a command, the signing flow on screen, or a public repo)
6. Your submission filed via the official Google Form on the bounty page

## Judging criteria

TBD — Sponsor reviews on merit. No rubric listed.

## Resources

- Docs — https://developers.ledger.com/docs/ai-tools/overview
- Agent Skills — https://github.com/LedgerHQ/agent-skills
- Github (Speculos) — https://github.com/LedgerHQ/speculos
- Full info doc — https://docs.google.com/document/d/1YGY8ewOu8QYESB1XvgjW8ePG-S5o_zLDGvQ7IxByLZA/edit?usp=sharing
