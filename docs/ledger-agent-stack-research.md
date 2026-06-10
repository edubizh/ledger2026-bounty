# Ledger Agent Stack — Builder's Technical Brief

> Research compiled 2026-06-10. Goal: stand up a working agent-signing demo in ~2 days on the **Speculos emulator** (no hardware). What's real, what's verified, exact package names/commands, and the gotchas that will actually bite you.

**One critical architecture finding up front:** there are *two distinct surfaces* in the "Ledger Agent Stack," and **only one of them works against Speculos with no hardware**:

| Surface | Runtime | Speculos support | Use for your demo? |
|---|---|---|---|
| **DMK (Device Management Kit)** + signer kits | TypeScript / Node + browser | **Yes — first-class Speculos transport** (`@ledgerhq/device-transport-kit-speculos`, HTTP :5000) | **YES. This is your demo path.** |
| **Ledger Wallet CLI** (`@ledgerhq/wallet-cli`) | Node CLI | **No documented Speculos support** — uses USB HID to a real device | No (needs hardware) |

If "no physical hardware" is a hard constraint, **build on the DMK + ETH signer kit + Speculos transport.** The Wallet CLI is a real, installable tool but its documented transport is USB HID; no Speculos/TCP-proxy option was found for it (see §2).

Overview source: https://developers.ledger.com/docs/ai-tools/overview

---

## 1. DMK (Device Management Kit)

**What it is:** A TypeScript library that lets applications discover, connect to, and command Ledger devices (send APDUs, manage apps, sign). Modern replacement for the old `@ledgerhq/hw-*` LedgerJS transports. Heavily uses **RxJS Observables** — you subscribe to device/action state streams rather than awaiting.

**Runtime:** TypeScript/JavaScript. Runs in **browser** (WebHID/WebBLE), **Node.js** (node-hid), **React Native**, and against **Speculos** (HTTP). Not Python.

**Repo (monorepo):** https://github.com/LedgerHQ/device-sdk-ts (note: the repo is `device-sdk-ts`, *not* `device-management-kit`; that URL 404s).

**Package names (verified on npm + dev portal, versions as observed):**
- Core: `@ledgerhq/device-management-kit` (~v1.6.0)
- Transports:
  - `@ledgerhq/device-transport-kit-web-hid` (browser USB)
  - `@ledgerhq/device-transport-kit-web-ble` (browser BLE)
  - `@ledgerhq/device-transport-kit-node-hid` (Node USB)
  - `@ledgerhq/device-transport-kit-react-native-hid` / `-react-native-ble`
  - **`@ledgerhq/device-transport-kit-speculos`** (~v1.2.1) ← the one you want
- Signer kits: `@ledgerhq/device-signer-kit-ethereum` (~v1.16.0), `-bitcoin` (~v1.3.1), `-solana` (~v1.9.1)
- Also `@ledgerhq/speculos-device-controller` (~v0.3.0) referenced for test control.

**How it connects (Speculos vs USB):** Instantiate `DeviceManagementKitBuilder`, `.addTransport(...)`, then `startDiscovering()` → `connect()` → get a `sessionId`. The *only* thing that changes between real hardware and Speculos is which transport factory you add.

**Minimal connect + ETH sign (composed from dev-portal examples; starting skeleton, not copy-paste-perfect):**

```ts
// dmk.ts — point DMK at Speculos instead of USB
import { DeviceManagementKitBuilder, ConsoleLogger } from "@ledgerhq/device-management-kit";
import { speculosTransportFactory } from "@ledgerhq/device-transport-kit-speculos";

export const dmk = new DeviceManagementKitBuilder()
  .addLogger(new ConsoleLogger())
  .addTransport(speculosTransportFactory("http://localhost:5000")) // default Speculos API port
  .build();
```

```ts
// connect.ts — discover -> connect -> sessionId
import { firstValueFrom } from "rxjs";
import { dmk } from "./dmk";

const device = await firstValueFrom(dmk.startDiscovering({})); // first emitted device
const sessionId = await dmk.connect({ device });
// const connected = dmk.getConnectedDevice({ sessionId });
```

```ts
// sign-eth.ts — build ETH signer against the session and sign
import { SignerEthBuilder } from "@ledgerhq/device-signer-kit-ethereum";
import { DeviceActionStatus } from "@ledgerhq/device-management-kit";

const signerEth = new SignerEthBuilder({ sdk: dmk, sessionId, originToken: "your-origin-token" }).build();

const { observable, cancel } = signerEth.signTransaction(
  "44'/60'/0'/0/0",          // derivationPath (developer-set constant; never user input)
  transactionBytes,          // Uint8Array (RLP-encoded tx)
  { /* options: { domain?: "name.eth" } */ }
);

observable.subscribe((state) => {
  if (state.status === DeviceActionStatus.Completed) {
    console.log("signature", state.output); // { r, s, v }
  }
});
```

Notes:
- `signTransaction(derivationPath, transaction: Uint8Array, options?)` → returns `{ observable, cancel }`. Output is `{ r, s, v }`. (Ref: https://developers.ledger.com/docs/device-interaction/references/signers/eth)
- The builder argument is named `sdk` in the docs — pass your DMK instance.
- `originToken` appears in the builder; for a demo, docs use a placeholder string. **Confirm exact value semantics against the live signer README — this is the one parameter not fully verified (npm page 403'd).**
- The DMK returns the **signature only**. It does **not** broadcast — you broadcast yourself via an RPC (ethers/viem). See §5.

Sources: getting-started, init_dmk, transports how-to (developers.ledger.com/docs/device-interaction/...), npm `@ledgerhq/device-management-kit`.

---

## 2. Ledger Wallet CLI

**Is it real / installable?** Yes. Published npm package **`@ledgerhq/wallet-cli`**, status "v1 experimental."

```bash
npm i -g @ledgerhq/wallet-cli      # or pnpm add -g / yarn global add / bun add -g
wallet-cli --version
```

**Commands (verified from dev portal + the agent-skill):**
- `wallet-cli account discover <network>` — derive accounts (device required, once)
- `wallet-cli balances <label>` — read-only
- `wallet-cli operations <label>` — tx history, read-only
- `wallet-cli receive <label>` — show + verify address on device
- `wallet-cli send <label> --to <addr> --amount '<qty> <ticker>'` — sign + broadcast
- `wallet-cli swap quote|execute|status ...`
- `wallet-cli assets token <network> <address>` — resolve ERC-20/SPL by contract
- `wallet-cli genuine-check` — device authenticity
- `wallet-cli session view|reset`
- Global: `--format json`; `--dry-run` on `send` (fee estimate, no device).
- Chain-specific: ETH `--data` (calldata); BTC `--fee-per-byte`, `--rbf`; SOL `--mode`, `--validator`, `--stake-account`, `--memo`.

**Documented end-to-end flow (assemble → review → sign → broadcast):**
```bash
wallet-cli account discover ethereum
wallet-cli balances eth-1
wallet-cli send eth-1 --to 0xRECIPIENT --amount '0.01 ETH'   # on-device review, then signs + broadcasts
wallet-cli operations eth-1                                   # confirm it landed
```
The CLI assembles the tx, pushes it to the device for **on-device review + button confirm**, gets the signature, and **broadcasts** — it owns the full loop (unlike the DMK, which only signs).

**The catch for your demo (verified):** The Wallet CLI talks to the device over **USB HID**. The accompanying skill notes hardware commands need `dangerouslyDisableSandbox: true` because "the Claude Code sandbox blocks USB syscalls." **No documented Speculos/TCP option** for the Wallet CLI exists. Separately, Speculos **cannot be reached over USB at all** — APDUs only over a TCP proxy. So the Wallet CLI is **not** a no-hardware path today. Also: `send`/`receive`/`operations` are documented as **mainnet-only** in the skill (testnets out of scope).

Sources: https://developers.ledger.com/docs/ai-tools/ledger-cli ; agent-skills `wallet-cli-usage` SKILL + `references/business-logic.md`.

---

## 3. `agent-skills` repo

**Repo:** https://github.com/LedgerHQ/agent-skills — **not MCP, not Claude tool-call JSON.** A set of **Markdown "skills"** in the `npx skills add` convention — `SKILL.md` files with YAML frontmatter (`name`, `description`) plus supporting `.md` reference files. They install into Claude Code / Cursor / Copilot / Windsurf / Cline as agent-readable instruction sets (best-practice patterns + verified API signatures), *not* runnable code.

**Verified directory tree (via GitHub API):**
```
README.md
.github/CODEOWNERS
skills/dmk/README.md
skills/dmk/manifest.json
skills/dmk/dmk-business-logic/SKILL.md
skills/dmk/dmk-intent-vocabulary/SKILL.md
skills/dmk/ledger-dmk-implementation/SKILL.md
skills/dmk/ledger-dmk-implementation/dmk-code-patterns.md
skills/dmk/ledger-dmk-implementation/dmk-platform-patterns.md
skills/dmk/ledger-dmk-implementation/dmk-sdk-reference.md
skills/wallet-cli/README.md
skills/wallet-cli/wallet-cli-usage/SKILL.md
skills/wallet-cli/wallet-cli-usage/references/business-logic.md
```

**Install:**
```bash
# DMK skill set
npx skills add ledgerhq/agent-skills -s ledger-dmk-implementation dmk-intent-vocabulary dmk-business-logic
# wallet-cli skill (docs show a global install)
npx skills add -g LedgerHQ/agent-skills -s wallet-cli-usage
```
(Overview page shows the shorthand `npx skills add ledgerhq/agent-skills`. Some doc snippets reference a repo named `developer-ai-skills` for the global install — treat `ledgerhq/agent-skills` as canonical and verify the exact `-g` slug at install time.)

**Skill format / example (`ledger-dmk-implementation` SKILL, verified content):** YAML frontmatter (`name`, `description`) + a Markdown body encoding a **5-step sequential "gate" model**, each gate a human-in-the-loop checkpoint:
1. SDK init (validate DMK singleton + transport)
2. Device session (discover/connect — HITL: requires user gesture)
3. Device state (Ready/Busy/Locked/Disconnected)
4. App management (open the chain app — HITL: confirm on device)
5. Operation (sign tx/message/typed-data — HITL: approve on device)

Hard constraints baked in: no step is optional; derivation paths are developer constants, never user input; every signature requires fresh on-device authorization (no reuse); the device screen is the only trusted display. These are **guidance docs for the coding agent**, not an executable runtime — your actual code still calls the npm packages from §1.

---

## 4. Speculos

**Repo:** https://github.com/LedgerHQ/speculos · Docs: https://speculos.ledger.com/ . Runs real Ledger app ELFs under **QEMU**.

**Install — two paths:**
```bash
# pip (simplest on native Linux; use a virtualenv)
pip install speculos
speculos.py apps/eth.elf --model nanosp     # then open http://127.0.0.1:5000
```
```bash
# Docker (recommended on macOS) — see arm64 note below
docker pull ghcr.io/ledgerhq/speculos
docker image tag ghcr.io/ledgerhq/speculos speculos
docker run --rm -it -v "$(pwd)"/apps:/speculos/apps \
  -p 5000:5000 -p 1234:1234 -p 40000:40000 -p 41000:41000 speculos \
  --model nanox ./apps/eth.elf \
  --display headless --apdu-port 40000 --vnc-port 41000
```

**Ports / transports:**
- **HTTP API + web UI: `:5000`** (`--api-port` to change). This is what the **DMK Speculos transport uses** (`speculosTransportFactory("http://localhost:5000")`).
- **Raw APDU TCP proxy: `:9999`** by default (overridable, e.g. `--apdu-port 40000`). Speculos has **no USB** — APDUs only over this TCP proxy. Python tooling targets it via `LEDGER_PROXY_ADDRESS` / `LEDGER_PROXY_PORT`.
- VNC display port for headless (`--vnc-port`).

**Pointing the DMK at the emulator:** swap the transport — `speculosTransportFactory("http://localhost:5000")` instead of `webHidTransportFactory`. No env vars needed for the DMK path.

**Approving a transaction on the emulated screen — two ways, both verified:**

REST API (manual/scripted, port 5000):
```bash
curl -o screen.png http://127.0.0.1:5000/screenshot                          # capture the signing screen
curl -d '{"action":"press-and-release"}' http://127.0.0.1:5000/button/right  # scroll
curl -d '{"action":"press-and-release"}' http://127.0.0.1:5000/button/both   # confirm (Nano: both buttons)
# also: GET /events  (the text shown on screen)
```
Auto-approve via `--automation` (hands-off demo): JSON rule file that fires button presses when matching text appears.
```json
{
  "version": 1,
  "rules": [
    { "regexp": "Accept|Approve|Sign", "actions": [["button", 1, true], ["button", 2, true],
                                                    ["button", 1, false], ["button", 2, false]] }
  ]
}
```
Actions: `["button", num, pressed]` (1=left, 2=right), `["finger", x, y, touched]` (touch devices), `["setbool", ...]`, `["exit"]`. Only the first matching rule fires.

**Capturing the signing screen:** `GET /screenshot` returns a PNG of the current device screen. For a live demo use the web UI at `http://127.0.0.1:5000` (screen recording) and/or `/events` to assert displayed text.

Sources: REST API, automation, clients, Docker docs at speculos.ledger.com / github.

---

## 5. Easiest chain to demo end-to-end on testnet

**Recommendation: Ethereum (ETH).**
- ETH signer kit is the most mature (`@ledgerhq/device-signer-kit-ethereum` ~v1.16.0); the dev-portal example you'll copy is ETH.
- You control broadcast yourself (DMK only signs) → point ethers/viem at any testnet RPC. No Wallet-CLI mainnet-only restriction.
- Speculos `eth.elf` (from https://github.com/LedgerHQ/app-ethereum) is widely available.

**Concrete ETH testnet loop:**
1. Build an unsigned tx with viem/ethers against **Sepolia** (or Holesky). Get RLP bytes → `Uint8Array`.
2. `signerEth.signTransaction(path, txBytes)` → device shows review on Speculos → auto-approve via `--automation` → get `{ r, s, v }`.
3. Assemble the signed tx and `eth_sendRawTransaction` via your RPC.
- **Faucets/RPC:** Sepolia faucets (Google Cloud Web3 / Alchemy / pk910 PoW); RPC via Alchemy/Infura free tier or a public Sepolia endpoint. (Specific faucet URLs rotate — pick a current one at demo time.)

Other chains: **SOL** signer kit exists but serialization is fiddlier; **BTC** (UTXO/PSBT) is the most involved; **Cosmos** — **no first-party DMK signer kit** found (only ETH/BTC/SOL published as `device-signer-kit-*`). Don't pick Cosmos for a 2-day demo.

---

## 6. FIDO2 "human-in-the-loop" piece (brief)

The Ledger runs a **Security Key app** (https://github.com/LedgerHQ/app-security-key) implementing **WebAuthn/FIDO2** — the Ledger acts as a hardware passkey/2FA for services like GitHub, npm, 1Password, Discord. In the **agent** context: an agent can ride a session a human already authenticated, but it **cannot independently open a new FIDO2-gated session** — a human had to be physically present to satisfy the challenge. Distinct from the **OpenPGP** human-in-the-loop feature, where a Ledger-held OpenPGP key gates secret decryption (strict mode requires per-decryption on-device confirmation). Common theme: **agents propose, humans verify on the Trusted Display.**

---

## 7. Gotchas that will bite a builder

- **macOS arm64 + Speculos = use Docker with `--platform linux/amd64`.** Speculos is QEMU/x86-oriented; pip/source build on Apple Silicon is painful. Docker image is x86 → runs under emulation on M-series (slower startup).
- **Native (non-Docker) Speculos on macOS needs XQuartz** (Allow client connections). For demos/CI, use `--display headless` + the `:5000` web UI / `/screenshot` and skip X entirely.
- **Speculos has no USB.** APDUs only over the TCP proxy → any USB-HID-only tool (notably the **Wallet CLI**) won't talk to Speculos. Use the **DMK Speculos transport**. Biggest trap for "demo without hardware."
- **Two different "Speculos transport" families — don't mix them up:**
  - DMK era: `@ledgerhq/device-transport-kit-speculos` → **HTTP API on :5000** (`speculosTransportFactory("http://localhost:5000")`).
  - Legacy LedgerJS: `@ledgerhq/hw-transport-node-speculos` (raw APDU TCP) / `-speculos-http`. Use `SpeculosTransport.open({ apduPort })` against the **:9999/:40000 APDU port**, not :5000. On DMK, use the DMK one.
- **You need the right app ELF for the model.** Match `--model` (nanos/nanosp/nanox/flex/stax) to the ELF. Build ETH from app-ethereum or use the ledger-app-dev-tools Docker image.
- **DMK is RxJS-first.** `startDiscovering`, `signTransaction` etc. return **Observables**, not Promises. Wrap with `firstValueFrom` or subscribe, or the demo silently does nothing.
- **`sessionId` is the linchpin.** From `dmk.connect()`, threaded into `SignerEthBuilder`. Stale/disconnected session = common failure.
- **DMK signs but does NOT broadcast.** Broadcast yourself (viem/ethers + testnet RPC).
- **Everything is early/experimental — pin versions.** Overview warns "breaking changes may happen between releases"; Wallet CLI is "v1 experimental." Pin exact npm versions (DMK ~1.6.0, eth signer ~1.16.0, speculos transport ~1.2.1) and a fixed Speculos image tag/digest; don't float `latest`.
- **`originToken` on the ETH signer builder is under-documented.** Could not fully verify required value (npm README 403'd). Verify against the live README; a placeholder may work in dev.

## Could-not-verify / explicit unknowns

- Exact `originToken` semantics for `SignerEthBuilder` (npm README 403-blocked).
- Whether Wallet CLI can be coerced to Speculos via any undocumented flag/env — no evidence found; treat as hardware-only.
- Specific live Sepolia faucet URLs (they rotate).
- `@ledgerhq/device-management-kit-devtools-*` packages exist but not deep-dived; not needed for the core demo.

## TL;DR build path for 2 days

1. `docker run ... ghcr.io/ledgerhq/speculos --platform linux/amd64 ... eth.elf --display headless` (API on :5000).
2. Node/TS app: `@ledgerhq/device-management-kit` + `@ledgerhq/device-transport-kit-speculos` + `@ledgerhq/device-signer-kit-ethereum`.
3. Discover → connect → `sessionId` → `signerEth.signTransaction`.
4. Auto-approve the Speculos screen with `--automation` (or `curl /button/...`); capture with `GET /screenshot`.
5. Broadcast the signed tx to Sepolia via viem/ethers.
6. Install `agent-skills` (`npx skills add ledgerhq/agent-skills -s ledger-dmk-implementation ...`) so the coding agent follows the 5-gate HITL patterns.
