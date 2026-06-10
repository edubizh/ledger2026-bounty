# Decisions Log

## 2026-06-10 — Kickoff

- **Bounty:** BNT-0038 "Build & Show with the Ledger Agent Stack" (college.xyz × Ledger N3XT). Tagged *Content*.
- **Deadline:** **2026-06-12 23:59 CET.**
- **Prize structure:** $100 to each of the first 50 *valid* submissions · 5 Ledger Flex™ raffled randomly among participants · best content reshared by Ledger. (Not winner-take-all.)
- **Lane chosen:** **C — Build Something Real** (repo + README + walkthrough).

### Key technical constraint discovered (research)

- No physical Ledger device on hand. **Speculos emulator counts as valid proof-of-use.**
- BUT the **Wallet CLI is USB-HID only** and cannot talk to Speculos. The **DMK (TypeScript)** is the *only* emulator-capable signing path. This forces the stack below.

### Stack

- DMK + `device-transport-kit-speculos` + `device-signer-kit-ethereum`
- **Ethereum on Sepolia** testnet; broadcast via viem/ethers (DMK signs only)
- **Speculos** in Docker (`--platform linux/amd64` on Apple Silicon)
- Install Ledger's `agent-skills` so the build follows the documented 5-gate human-in-the-loop pattern

### Open question

- **Build flavor:**
  - (a) **Kill-switch demo** — _recommended_. Agent decides to move funds; the device gates it; approve the good tx and reject a bad/unauthorized one on the Speculos screen.
  - (b) Treasury / payroll bot — scheduled/assembled transfers, every signing path ends on device.
  - (c) Trading agent — watch a signal, decide, assemble, hardware-sign.

### Qualification checklist (from the bounty)

- [ ] Genuinely use DMK/Wallet CLI — proof (command, signing flow on screen, or repo) → this repo + recorded Speculos signing flow
- [ ] Public post on X or LinkedIn (video / written / thread) showing the build
- [ ] Tag **@Ledger**
- [ ] Visible **#Sponsored** or **#LedgerSponsor** disclosure (legally required — paid collaboration)
- [ ] Submit via the official Google Form on the bounty page
- [ ] 18+ · one submission per person · no security/financial claims that can't be backed
- [ ] Not in an excluded territory / not on a sanctions list
