# Changelog

All notable changes to Bitcoin UTXO Lab are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [1.0.0] — 2024-01-01

### Added

**Core Application**
- Single-file HTML application (`bitcoin-utxo-lab.html`) with zero dependencies and no build step
- Dark theme UI with purple accent, Sora + JetBrains Mono fonts, and CSS custom property design token system

**UTXO Simulation**
- Pre-seeded wallet with 12 UTXOs (1.06619720 BTC) covering all major script types (P2PKH, P2SH, P2WPKH, P2TR) and edge cases (dust, unconfirmed, address-reused)
- Full UTXO lifecycle: creation → confirmation → spending → archival
- Dust detection using both static thresholds (294–546 sat by type) and economic dust (cost-to-spend > value)

**Pages**
- **Dashboard** — wallet overview with proportional UTXO chip visualization, script type distribution, and warning banners for dust/reuse
- **UTXO Inventory** — sortable table of all UTXOs with confirmation indicator, flags, and live Inspector panel
- **Coin Selection** — side-by-side comparison of 6 strategies with real-time fee/size/change calculations
- **Transaction Builder** — 3-step flow (select inputs → set outputs → preview & broadcast) with SVG transaction animation
- **TX History** — record of all transactions broadcast in the session
- **Privacy Analyzer** — 0–100 score with detection of address reuse, CIOH exposure, script type fingerprinting, and change output heuristics
- **Fee Estimator** — vbyte/weight calculator by script type with SegWit breakdown and simulated mempool fee tiers
- **Learn: UTXO Model** — 5-step UTXO lifecycle with properties and analogies
- **Learn: Script Types** — breakdown of all 5 script types with byte sizes, era, address format, pros/cons

**Coin Selection Strategies**
- Largest First
- Smallest First
- FIFO (Oldest First)
- Branch and Bound (exact match search, up to 10 UTXOs)
- Random
- Consolidate All

**UI Features**
- Learn / Engineer mode toggle (contextual explanations vs raw technical data)
- Inspector panel with full UTXO details and dust/economic analysis
- Live status bar (balance, UTXO count, confirmed balance, fee rate)
- Block height display in navbar
- Reset simulation button (restores all 12 UTXOs, clears TX history)
- Toast notifications for broadcast, reset, and errors
- Copy-to-clipboard for TXIDs

**Bitcoin Accuracy**
- SegWit weight unit calculation (non-witness × 4 + witness / 4 = vbytes)
- Per-script-type input/output byte sizes
- Dust thresholds by script type (P2WPKH: 294 sat, P2PKH: 546 sat, etc.)
- Integer-only satoshi arithmetic throughout
- Branch and Bound coin selection with 1% tolerance and Largest First fallback
- Privacy score formula based on address reuse, script diversity, and UTXO set size
- Transaction version 2, locktime 0, sequence 0xFFFFFFFE defaults
