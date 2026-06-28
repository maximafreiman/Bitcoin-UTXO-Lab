# Bitcoin UTXO Lab ₿

> **Learn Bitcoin UTXOs by interacting with them.**

A browser-only educational simulator for understanding how the Bitcoin UTXO model works — no installation, no backend, no blockchain connection. Just open and explore.

[![Live Demo](https://img.shields.io/badge/demo-live-8b5cf6?style=for-the-badge)](./bitcoin-utxo-lab.html)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](./LICENSE)
[![Pure HTML](https://img.shields.io/badge/stack-HTML%20%2B%20CSS%20%2B%20JS-f7931a?style=for-the-badge)](#)

---

![Bitcoin UTXO Lab — Dashboard](./assets/screenshot-dashboard.png)

---

## What is this?

Most people learn Bitcoin conceptually — UTXOs, inputs, outputs, fees — but never get to *touch* them. Bitcoin UTXO Lab fills that gap. It simulates a real Bitcoin wallet with 12 pre-seeded UTXOs, lets you build and broadcast transactions, compare coin selection strategies, and analyze privacy — all inside a single HTML file.

**Target audience:** developers learning Bitcoin, educators running workshops, curious people who want to understand what actually happens when they "send bitcoin."

---

## Features

| Feature | Description |
|---|---|
| 🗂 **UTXO Inventory** | View all 12 pre-seeded UTXOs with amounts, script types, confirmation status, and flags (dust, unconfirmed, address-reused) |
| ⚖️ **Coin Selection** | Compare 6 strategies side-by-side: Largest First, Smallest First, FIFO, Branch & Bound, Random, Consolidate All |
| 🔨 **Transaction Builder** | 3-step flow: select inputs → set outputs → preview with live SVG animation → broadcast |
| 🔐 **Privacy Analyzer** | Scores your UTXO set 0–100, detects address reuse, script type fingerprinting, and common chain analysis heuristics |
| 💸 **Fee Estimator** | Calculate transaction size in vbytes and fees by script type, with SegWit weight unit breakdown |
| 📚 **Learn Mode** | Contextual explanations on every page — concepts, analogies, and "why this matters" |
| 🔩 **Engineer Mode** | Toggle to raw technical data: hex scriptPubKeys, byte sizes, weight units, JSON transaction previews |
| 🔍 **Inspector Panel** | Click any UTXO to see full details, dust analysis, economic spend threshold at current fee rate |

---

## Quick Start

```bash
# Clone
git clone https://github.com/your-username/bitcoin-utxo-lab.git
cd bitcoin-utxo-lab

# Open (no build step needed)
open bitcoin-utxo-lab.html    # macOS
start bitcoin-utxo-lab.html   # Windows
xdg-open bitcoin-utxo-lab.html  # Linux
```

Or just download `bitcoin-utxo-lab.html` and open it directly — it's fully self-contained.

---

## Screenshots

<table>
  <tr>
    <td><img src="./assets/screenshot-inventory.png" alt="UTXO Inventory" width="400"/><br><em>UTXO Inventory — every coin with flags</em></td>
    <td><img src="./assets/screenshot-coin-selection.png" alt="Coin Selection" width="400"/><br><em>Coin Selection — 6 strategies compared</em></td>
  </tr>
  <tr>
    <td><img src="./assets/screenshot-tx-builder.png" alt="Transaction Builder" width="400"/><br><em>Transaction Builder — 3-step flow with animation</em></td>
    <td><img src="./assets/screenshot-privacy.png" alt="Privacy Analyzer" width="400"/><br><em>Privacy Analyzer — score + heuristic detection</em></td>
  </tr>
</table>

---

## The Simulated Wallet

On first load, the app seeds a wallet with **12 UTXOs totalling 1.06619720 BTC** — designed to demonstrate a range of real-world scenarios:

| # | Amount | Type | Confirmations | Notable |
|---|--------|------|---------------|---------|
| 1 | 0.50000000 BTC | P2WPKH | 1,843 | Largest UTXO |
| 2 | 0.25000000 BTC | P2WPKH | 142 | Address reused (same as #11) |
| 3 | 0.10000000 BTC | P2PKH | 280 | Legacy format |
| 4 | 0.08000000 BTC | P2WPKH | 0 | **Unconfirmed** |
| 5 | 0.05000000 BTC | P2WPKH | 68 | — |
| 6 | 0.03700000 BTC | P2WPKH | 55 | Address reused (same as #2) |
| 7 | 0.02500000 BTC | P2TR | 22 | Taproot |
| 8 | 0.01000000 BTC | P2SH | 6 | P2SH (multisig-style) |
| 9 | 0.00547100 BTC | P2WPKH | 14 | Near-dust at high fee rates |
| 10 | 0.00500000 BTC | P2WPKH | 100 | — |
| 11 | 0.00000320 sat | P2WPKH | 30 | Near-dust (economically) |
| 12 | **250 sat** | P2WPKH | 8 | **Below dust threshold (294 sat)** |

Hit **↺ Reset** anytime to restore this exact state.

---

## Simulation Rules

The simulator follows real Bitcoin protocol rules where possible. Key rules:

**UTXOs**
- A UTXO must be spent in full — no partial spending
- Unconfirmed UTXOs can be selected but produce a warning
- Spent UTXOs are archived (never deleted) for history

**Fees**
- All arithmetic is integer satoshi math — no floating point
- Fee = `ceil(vbytes × feeRate)`
- If change < dust threshold, change is added to the fee instead

**Transaction Size**
- SegWit inputs use weight units: `weight = (non_witness × 4) + witness_bytes`
- `vbytes = ceil(weight / 4)`
- The witness data discount makes P2WPKH ~40% cheaper than P2PKH per input

**Coin Selection**
- Branch & Bound tries all subsets up to 10 UTXOs to find an exact match (no change output)
- Falls back to Largest First if no exact match is found

See [`SIMULATION_RULES.md`](./SIMULATION_RULES.md) for the full spec.

---

## Architecture

```
bitcoin-utxo-lab.html  (single file, ~2,050 lines)
│
├── Design tokens      CSS custom properties (colors, spacing, typography)
├── Layout             Navbar / Sidebar / Workspace / Inspector / Statusbar
├── State              Single global State object (no framework)
├── Bitcoin logic      calcTxSize(), coinSelect(), branchAndBound(), calcPrivacyScore()
├── Page renderers     dashboard(), inventory(), txBuilder(), privacy(), ...
└── Inspector          showInspector() — UTXO detail panel
```

**No dependencies, no build step, no framework.** Everything runs in a single HTML file.

State management is a plain JavaScript object. Pages are functions that return DOM trees. Navigation is a `navigate(page)` call that re-renders the workspace.

---

## Script Type Reference

| Type | Era | Address prefix | Input vbytes | Use case |
|------|-----|---------------|--------------|----------|
| P2PKH | Legacy | `1...` | 148 vB | Original Bitcoin |
| P2SH | 2012 | `3...` | 297 vB | Multisig, scripts |
| P2WPKH | SegWit 2017 | `bc1q...` | 68 vB | Most common modern |
| P2WSH | SegWit 2017 | `bc1q...` | 105 vB | SegWit multisig |
| P2TR | Taproot 2021 | `bc1p...` | 57.5 vB | Best privacy + efficiency |

---

## Coin Selection Strategies

| Strategy | Description | Best for |
|---|---|---|
| **Largest First** | Spends biggest UTXOs first | Minimizing input count |
| **Smallest First** | Spends smallest UTXOs first | Cleaning up dust over time |
| **FIFO** | Oldest UTXOs first | Deterministic, privacy-neutral |
| **Branch & Bound** | Finds exact match, no change | Zero-change transactions |
| **Random** | Shuffles before selecting | Non-deterministic privacy benefit |
| **Consolidate All** | Uses every UTXO | Best when fees are low |

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `1`–`8` | Navigate to page |
| `L` | Toggle Learn / Engineer mode |
| `R` | Reset simulation |
| `Esc` | Close inspector / deselect |

---

## Deviations from Real Bitcoin

This is a simulator. Notable simplifications:

| Real Bitcoin | This Simulator |
|---|---|
| Cryptographic signing | Signing is simulated (no real keys) |
| P2P broadcast | "Broadcast" is local state mutation |
| Mempool fee estimation | Preset tiers only |
| Block time ~10 min | No block timer by default |
| Real TXIDs | Pseudo-random hex strings |

All monetary math, size calculations, fee formulas, and UTXO lifecycle rules are accurate.

---

## Tech Stack

- **HTML5** — structure
- **CSS3** — custom properties, grid, flexbox
- **Vanilla JS** — ES2020, no framework
- **Fonts** — [Sora](https://fonts.google.com/specimen/Sora) (UI) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (data) via Google Fonts
- **SVG** — transaction animation, inline in JS

---

## Contributing

Pull requests welcome. Some ideas for contributions:

- [ ] Confirmation simulator (mine a block, advance confirmations)
- [ ] RBF (Replace-By-Fee) demonstration
- [ ] Mempool view with fee rate histogram
- [ ] Export simulated transaction as valid Bitcoin hex
- [ ] Dark/light theme toggle
- [ ] Localization (the explanations could be translated)

**To contribute:**
1. Fork the repo
2. Edit `bitcoin-utxo-lab.html`
3. Test in Chrome, Firefox, and Safari
4. Open a PR with a description of what changed and why

---

## Educational Use

This tool is designed for workshops, courses, and self-study. Feel free to:

- Use it in Bitcoin developer education
- Fork it for your own workshop materials
- Embed it in a course or tutorial

If you use it in a workshop, I'd love to know — open an issue and let me know!

---

## License

MIT License — see [`LICENSE`](./LICENSE) for details.

---

## Acknowledgments

Bitcoin UTXO model: [Bitcoin Core](https://github.com/bitcoin/bitcoin)  
Branch and Bound coin selection: [Murch, 2016](https://murch.one/wp-content/uploads/2016/11/erhardt2016coinselection.pdf)  
SegWit weight calculation: [BIP141](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki)  
Taproot: [BIP340–342](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)

---

<div align="center">
  <sub>Built for learning. Not for real transactions.</sub>
</div>
