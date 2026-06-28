# Contributing to Bitcoin UTXO Lab

Thanks for your interest in contributing! This project is intentionally simple — a single HTML file — so the bar to contribute is low.

---

## Project Philosophy

Before contributing, understand what this project is and isn't:

**It is:** An educational simulator for learning Bitcoin UTXOs. Accuracy and clarity are the primary values.

**It isn't:** A production wallet, a Bitcoin library, or a showcase of web technology. Features that add complexity without educational value are out of scope.

When evaluating a contribution, the question is: **"Does this help someone understand Bitcoin UTXOs better?"**

---

## Getting Started

```bash
git clone https://github.com/your-username/bitcoin-utxo-lab.git
cd bitcoin-utxo-lab

# No install step. Open directly:
open bitcoin-utxo-lab.html
```

The entire application is in `bitcoin-utxo-lab.html`. Styles are in `<style>`, scripts are in `<script>`. No build step, no bundler, no package.json.

---

## Code Structure

```
bitcoin-utxo-lab.html
│
├── <style>
│   ├── Design tokens      :root { --color-*, --space-*, ... }
│   ├── Layout             #navbar, #sidebar, #workspace, #inspector, #statusbar
│   └── Components         .card, .badge, .btn, .data-table, ...
│
└── <script>
    ├── Constants           DUST_THRESHOLDS, INPUT_SIZES, OUTPUT_SIZES
    ├── Data                DEFAULT_UTXOS, RECIPIENT_ADDRESSES
    ├── State               const State = { mode, utxos, feeRate, ... }
    ├── Helpers             satsToDisplay(), isDust(), calcTxSize(), ...
    ├── Coin selection      coinSelect(), branchAndBound()
    ├── Privacy             calcPrivacyScore()
    ├── DOM helpers         el(), append(), learnBanner(), engineerBanner()
    ├── Page renderers      dashboard(), inventory(), txBuilder(), ...
    ├── Inspector           showInspector(), updateInspector()
    ├── Navigation          navigate()
    └── Init                init()
```

---

## Guidelines

### JavaScript

- **No frameworks.** Vanilla JS only.
- **No floating-point for satoshis.** Always use `Math.ceil()` with integers. Bitcoin arithmetic must be exact.
- **State lives in `State`.** Don't store state in DOM attributes or module-level variables outside `State`.
- **Pages are functions.** Each page renderer is a function that returns a DOM element. Side effects go in event handlers, not in the renderer itself.
- **Learn/Engineer modes.** Every page should respect `State.mode`. Use `learnBanner()` for educational content and `engineerBanner()` for technical raw data. Never show technical jargon in Learn mode without an explanation.

### CSS

- **Use design tokens.** Colors must reference CSS custom properties from `:root` — never hardcode hex values in component styles.
- **Dark theme only.** The app is dark-theme-only by design. Don't add light-mode styles.
- **Responsive is secondary.** The app is desktop-first. Mobile layout is not a priority, but don't break it either.

### Educational Content

- **Accuracy first.** If an explanation simplifies something, note where the simplification is.
- **No financial advice.** The app must never imply this is useful for real Bitcoin transactions or make any statement about price, investment, or financial strategy.
- **Deviations from real Bitcoin must be noted.** If the simulator doesn't match real protocol behavior, document the deviation in `SIMULATION_RULES.md` and note it in the UI where relevant.

---

## Types of Contributions

### Bug Fixes

Found something broken? Open an issue first with:
- Steps to reproduce
- Expected behavior
- Actual behavior
- Browser and version

### New Features

Before building a feature, open an issue to discuss it. Not everything fits — the app is intentionally focused. Good feature candidates:

- [ ] Confirmation simulator (mine a block, advance all confirmations)
- [ ] RBF (Replace-By-Fee) demonstration
- [ ] CPFP (Child-Pays-for-Parent) simulation
- [ ] Mempool fee rate histogram
- [ ] Address book / label UTXOs
- [ ] Keyboard shortcut help overlay
- [ ] Export as valid Bitcoin transaction hex (for educational inspection)

### Educational Content Improvements

Improvements to Learn Mode explanations are very welcome:
- Clearer analogies
- Better examples
- Corrections to inaccuracies
- Additional context for Engineer Mode

### Translations

The explanation text in Learn Mode could be translated. If you want to add a language, open an issue to discuss the approach (likely a language switcher in the navbar).

---

## Submitting a Pull Request

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature-name`
3. Make your changes to `bitcoin-utxo-lab.html`
4. Test in Chrome, Firefox, and Safari
5. Verify that Learn Mode and Engineer Mode both work correctly
6. Verify Reset simulation restores default state
7. Open a PR with:
   - What changed
   - Why it was changed
   - Any Bitcoin protocol accuracy considerations

---

## Bitcoin Accuracy

If your contribution involves Bitcoin protocol details, please cite a source:

- [Bitcoin Developer Guide](https://developer.bitcoin.org/devguide/)
- [Bitcoin Core source](https://github.com/bitcoin/bitcoin)
- Relevant BIPs (bips.dev or github.com/bitcoin/bips)

Common areas where accuracy matters most:
- Fee calculation (weight units, vbytes, dust thresholds)
- Coin selection algorithm behavior
- Script type byte sizes
- UTXO lifecycle rules

---

## Questions?

Open an issue. This is an educational project — there are no dumb questions.
