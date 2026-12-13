# Antony Vo

**Founder, Vo Enterprises, Inc. · Lead Maintainer, [Mastercoin Core](https://github.com/mastercoin-MSC/mastercoin-core) (2013 Founding Board) · Multi-Agent Systems & Robotics Builder**

Based in Fishers, Indiana. Coding since fifth grade and a founding board member of the original Mastercoin Foundation (2013–2016) — Bitcoin's first token and stablecoin protocol layer. Today I design and ship protocol infrastructure, multimodal computer-vision platforms, and patent-pending robotics end to end, operating a daily peer-agent engineering mesh across **Grok**, **Gemini (Antigravity)**, and **Muse** where every push, merge, and deploy passes human review and adversarial QA.

- **Web:** **[antonyvo.com](https://antonyvo.com)** · **X:** **[@AntonyVo](https://x.com/AntonyVo)** · **Instagram:** **[@antonyvo4prez](https://www.instagram.com/antonyvo4prez/)** · **LinkedIn:** **[Antony Vo](https://www.linkedin.com/in/antony-vo-678756182/)** · **Direct:** **[hello@antonyvo.com](mailto:hello@antonyvo.com)**
- *As featured in Forbes (2013, Mastercoin), Rolling Stone (2024), and The New York Times (2025).*

---

## Protocol Stewardship — Mastercoin Core

- **[Mastercoin Core (`mastercoin-MSC/mastercoin-core`)](https://github.com/mastercoin-MSC/mastercoin-core)** — Leading the revival of Bitcoin's original token and stablecoin protocol (Omni Layer, where `USDT` began as Property `#31`). Mainnet L1 stays 100% consensus-compatible with `v0.12.0.1` (`C++`), paired with an **11-crate zero-dependency (`std`-only) Rust L2 and commerce stack**:
  - **Hybrid Post-Quantum Shielded Privacy (`mastercoin-shielded`):** `ML-KEM-768 + X25519` note envelopes, 64-bit Bulletproofs, Triptych linkable rings, `msc1...` PQ subaddresses, and programmable time-boxed compliance disclosure.
  - **Quantum-Safe Bitcoin (`QSB`):** Hash-based bare-script post-quantum L1 UTXO spend authorization (`qs1`/`qsb1`) and public-only multi-GPU fleet grinding (gated at `NEVER_ACTIVATED_BLOCK` on mainnet).
  - **Non-Custodial Commerce & Cross-Chain Atomic Swaps:** Pair-agnostic `SwapLeg` atomic swaps (`BTC/MSC ↔ XMR` via `secp256k1 ↔ ed25519` cross-curve DLEQ adaptor signatures, extensible across Bitcoin/UTXO, EVM, and Ed25519 chains), 2-of-3 multisig escrow with Private Web-of-Trust, gasless PSBT fee sponsorship, and **Mastercoin-Qt** 0-Download Light Mode (`-light`).
  - **10/10 Whitepaper Completion:** Canonical architecture in **[MASTERCOIN-SPEC.md](https://github.com/mastercoin-MSC/mastercoin-core/blob/main/doc/mastercoin/MASTERCOIN-SPEC.md)** · **[REVIVAL-ROADMAP.md](https://github.com/mastercoin-MSC/mastercoin-core/blob/main/doc/mastercoin/REVIVAL-ROADMAP.md)** · **[WHITEPAPER-AUDIT.md](https://github.com/mastercoin-MSC/mastercoin-core/blob/main/doc/mastercoin/WHITEPAPER-AUDIT.md)**.

---

## Ventures & Hardware R&D

- **[OpenCourtVision](https://antonyvo.com/#venture-opencourtvision)** — Multimodal computer-vision and audio engine turning a single fixed-camera 4K60 court recording into lossless point cuts, broadcast score overlays, Kalman-smoothed 9:16 ball-follow recruiting reels, and RFC 8032 Ed25519-signed `ocv.verified_match.v1` match telemetry across Apple Silicon and Linux/CUDA workers ([public OSS archive](https://github.com/voantony/opencourtvision-oss)).
- **[Vo Robotics](https://antonyvo.com/#venture-vo-robotics)** — Post-harvest agricultural optical, ultrasonic, and differential thermal pneumatic robotics for specialty crops. **Patent pending** (U.S. Provisional Patent Application No. 64/217,527, filed Dec 11, 2026).

---

## Multi-Agent Infrastructure & Open-Source Software

| Project | Summary | Stack / Status |
| --- | --- | --- |
| **[Mastercoin Core](https://github.com/mastercoin-MSC/mastercoin-core)** | Forward implementation of Mastercoin / Omni Layer on Bitcoin: Core 24.1 L1 (`v0.12.0.1` consensus), **Mastercoin-Qt** (Quantum, Shielded, Commerce & Light Mode), and 11 `std`-only Rust L2/commerce crates. | Lead Maintainer · C++ & Rust · MIT |
| **[Agent Routing (`agent-routing`)](https://github.com/voantony/agent-routing)** | How one operator routes continuous engineering work across peer AI agents (**Grok Bot**, **Gemini / Antigravity**, **Muse**), Colab GPUs, and cloud VMs via event-driven queues, load-gated workers, and `age`-encrypted secrets. | PowerShell / Scripts · MIT |
| **[Muse Approver (`muse-approver`)](https://github.com/voantony/muse-approver)** | Policy-gated macOS approval automation for agent permission cards with strict human-in-the-loop guardrails. | macOS · Agent Ops |
| **[MTP Mount (`mtp-mount`)](https://github.com/voantony/mtp-mount)** | Mounts any Android phone, tablet, Kindle, or MTP device on macOS as a native Finder drive (`macFUSE` / `FSKit` + `libmtp`) with the Mount MTP menu-bar app, resumable batch transfers, and two-way folder sync. | [`v0.1.1`](https://github.com/voantony/mtp-mount/releases/tag/v0.1.1) · C · MIT |
| **[Library GUI for KOReader](https://github.com/voantony/koreader-library-gui)** | Kindle-style cover grid, search-as-you-type, filters, Collections, Genres, Authors, Series, and optional Reading log home screen. | [`v1.0.5`](https://github.com/voantony/koreader-library-gui/releases/tag/v1.0.5) · Lua · MIT |
| **[Rocksmith Song Manager for Mac](https://github.com/voantony/rocksmith-song-manager-mac)** | Native macOS manager to list, enable/disable, organize, and deduplicate custom songs for Rocksmith 2014. | [`v0.3.0`](https://github.com/voantony/rocksmith-song-manager-mac/releases/tag/v0.3.0) · C# · GPL-3.0 |
| **[Fedimint Protocol Docs (`#80`)](https://github.com/fedimint/fedimint.org/pull/80)** | Source-verified BFT guardian quorum & Chaumian e-cash privacy specification aligning availability math with `NumPeers::max_evil()`. | Merged · Bitcoin Spec |

---

## Selected Technical Writing

Source-audited specifications and references written from live systems (full portfolio in **[voantony/writing-samples](https://github.com/voantony/writing-samples)**):

1. **[Mastercoin v2 Protocol Specification](https://github.com/mastercoin-MSC/mastercoin-core/blob/main/doc/mastercoin/MASTERCOIN-SPEC.md)** — The canonical architecture for the Mastercoin revival (December 2026): absolute `v0.12.0.1` mainnet consensus compatibility, with Hybrid-PQ privacy, non-custodial commerce, and cross-chain atomic swaps on a `std`-only Rust L2 stack. Drafted by my agents (Gemini, with Grok and Muse) under my direction as lead maintainer, and hardened through independent adversarial QA before merging.
2. **[Mastercoin Core design documents](https://github.com/voantony/writing-samples/tree/main/samples/mastercoin-core)** — From the Mastercoin revival (December 2026), written and revised under my direction as lead maintainer: the bonded-fund peg specification, its adversarial red-team review, and a research brief on BitVM-bridged BTC as bond collateral.
3. **[Fedimint privacy and trust page (`fedimint.org#80`)](https://github.com/fedimint/fedimint.org/pull/80)** — Source-checked rewrite of the guardian trust model: a federation needs more than two thirds of guardians to sign (`NumPeers::max_evil() = ⌊(n − 1) / 3⌋`), and guardians see each transaction's amount and timing but can't link the notes. Merged 7 December 2026 ([`1d8aa77`](https://github.com/fedimint/fedimint.org/commit/1d8aa77b5b54dad2ad35d8561f6caa93c945d4de)).
4. **[Omni Core documentation](https://github.com/voantony/writing-samples/tree/main/samples/omni-core-docs)** — Volunteer docs written against the Omni Core source (October 2026): a guide to reducing transaction fees, a reference for every `-omnidebug` log category, and a correction to the `redeemaddress` RPC docs.

I also steward the **[Mastercoin Core protocol documentation suite](https://github.com/mastercoin-MSC/mastercoin-core/tree/main/doc/mastercoin)** (30+ specifications, red-team audits, and runbooks, indexed in [`doc/mastercoin/README.md`](https://github.com/mastercoin-MSC/mastercoin-core/blob/main/doc/mastercoin/README.md)) and the user and install docs for **[OpenCourtVision](https://github.com/voantony/opencourtvision-oss)**.
