# Simulation Rules

This document defines the authoritative rules for all simulation behavior in Bitcoin UTXO Lab. Deviations from the real Bitcoin protocol are noted explicitly.

---

## 1. UTXO Lifecycle

### 1.1 — Creation
A UTXO enters the simulated UTXO set when:
- The simulation initializes (12 pre-seeded UTXOs)
- A transaction is broadcast and produces a change output
- (Future) The user manually adds a UTXO via Settings

New UTXOs start with `confirmations: 0` and `blockHeight: 0`.

### 1.2 — Confirmation
When a simulated block is mined:
- All UTXOs with `confirmations: 0` advance to `confirmations: 1`
- Their `blockHeight` is set to `currentBlockHeight`
- Each subsequent block increments `confirmations` by 1

### 1.3 — Spending
A UTXO is spent when used as an input in a broadcast transaction:
1. Removed from the active UTXO set
2. Archived with `spent: true` and `spentInTxid` populated
3. Never deleted — history is always preserved

### 1.4 — Indivisibility
A UTXO must be spent in full. There is no concept of partial spending.

```
Example: UTXO worth 0.25 BTC, paying 0.10 BTC
→ Entire 0.25 BTC consumed as input
→ 0.10 BTC to recipient output
→ 0.14999??? BTC returned as change (minus fee)
```

### 1.5 — Unconfirmed Spending
Unconfirmed UTXOs (`confirmations: 0`) may be selected as inputs but display a warning:
> "This UTXO has 0 confirmations. Spending an unconfirmed UTXO creates a chain of unconfirmed transactions."

---

## 2. Fee Calculation

### 2.1 — Integer Arithmetic Only
All fee calculations use integer satoshi math. No floating-point operations.

```javascript
// ✅ Correct
const feeSats = Math.ceil(feeRateSatPerVbyte * vbytes);

// ❌ Wrong
const feeSats = feeRateSatPerVbyte * 0.167; // float
```

### 2.2 — Minimum Fee Rate
The minimum enforced fee rate is **1 sat/vbyte**.

### 2.3 — Size Estimate Includes Change Output
Fee estimation always includes the change output in the size calculation, even before it's determined whether change exists. If computed change is below dust, the size is recalculated without the change output.

### 2.4 — Change Dust Handling
If `changeAmountSats < DUST_THRESHOLDS[changeScriptType]`:
- The change output is omitted
- The change amount is added to the miner fee
- The user is warned before proceeding

### 2.5 — Zero Change
If `changeAmountSats === 0`, no change output is created. This is valid and requires no confirmation — it's the ideal outcome of Branch and Bound coin selection.

---

## 3. Transaction Construction

### 3.1 — Minimum Inputs
A valid transaction must have at least 1 input.

### 3.2 — Minimum Outputs
A valid transaction must have at least 1 output (the recipient). A change output is optional.

### 3.3 — Transaction Version
Default version: **2** (enables relative locktimes per BIP68).

### 3.4 — Locktime
Default locktime: **0** (no locktime).

### 3.5 — Sequence
Default for all inputs: `0xFFFFFFFE` (enables locktime, signals non-RBF by one standard).

### 3.6 — TXID Generation
Simulated TXIDs are pseudo-random 64-character hex strings. They do not encode real transaction data.

---

## 4. Transaction Size Calculation

### 4.1 — SegWit Weight Units

```
weight = (non_witness_bytes × 4) + witness_bytes
vbytes = ceil(weight / 4)
```

### 4.2 — Input Sizes by Script Type

| Script Type | Non-witness bytes | Witness bytes | Effective vbytes |
|---|---|---|---|
| P2PKH | 148 | 0 | 148.0 |
| P2SH (2-of-3) | 297 | 0 | 297.0 |
| P2WPKH | 41 | 107 | 67.75 |
| P2WSH (2-of-3) | 41 | 253 | 104.25 |
| P2TR (key path) | 41 | 65 | 57.25 |

### 4.3 — Output Sizes

| Script Type | Bytes |
|---|---|
| P2PKH | 34 |
| P2SH | 32 |
| P2WPKH | 31 |
| P2WSH | 43 |
| P2TR | 43 |

### 4.4 — Transaction Overhead
~10 bytes: version (4) + locktime (4) + SegWit marker/flag (2, if applicable).

---

## 5. Coin Selection

### 5.1 — Confirmed-Only Default
Coin selection algorithms only consider UTXOs with `confirmations > 0` by default. Unconfirmed UTXOs must be manually selected.

### 5.2 — Dust Warning
If a selected UTXO is below the dust threshold (or uneconomical to spend), a warning is shown. The user may still proceed.

### 5.3 — Strategy Definitions

**Largest First:** Sort by `valueSats DESC`, select until input total covers `amount + fee`.

**Smallest First:** Sort by `valueSats ASC`, select until covered.

**FIFO (Oldest First):** Sort by `blockHeight ASC`, select until covered.

**Branch and Bound:** Enumerate subsets (up to 10 UTXOs) to find one where `sum - fee = amount` within 1% tolerance. Falls back to Largest First if no match found.

**Random:** Shuffle available UTXOs, select until covered. Non-deterministic.

**Consolidate All:** Select every confirmed UTXO. Useful when fees are low. Creates a single output to recipient (no change unless over-paying significantly).

### 5.4 — Insufficient Funds
If no strategy can cover `amount + fee`, the broadcast button is disabled and an error is shown.

---

## 6. Dust Thresholds

The dust threshold is the minimum output value at which an output is considered economically viable. Defined in satoshis:

| Script Type | Dust Threshold |
|---|---|
| P2PKH | 546 sat |
| P2SH | 540 sat |
| P2WPKH | 294 sat |
| P2WSH | 330 sat |
| P2TR | 294 sat |

**Economic dust** (not covered by static threshold): A UTXO is also considered dust if the cost to spend it exceeds its value at the current fee rate:

```javascript
const inputVbytes = nonWitnessBytes + witnessBytes / 4;
const spendCost = Math.ceil(inputVbytes * feeRate);
const isEconomicDust = spendCost > utxo.valueSats;
```

---

## 7. Privacy Analysis

### 7.1 — Address Reuse
Flagged when more than one UTXO shares the same address. Each reused address deducts 10 points from the privacy score.

### 7.2 — Script Type Mixing
Multiple script types in a wallet can reveal transaction graph information. Each type beyond the first deducts 5 points.

### 7.3 — UTXO Set Size
Large UTXO sets (>8 UTXOs) are noted — consolidation transactions reveal that all inputs belong to the same wallet (Common Input Ownership Heuristic). Deducts 5 points.

### 7.4 — Privacy Score Formula

```javascript
score = 100
score -= reusedAddresses × 10
score -= (scriptTypeCount - 1) × 5
score -= (utxoCount > 8) ? 5 : 0
score = clamp(score, 0, 100)
```

---

## 8. Deviations from Real Bitcoin

| Property | Real Bitcoin | This Simulator | Reason |
|---|---|---|---|
| Key generation | BIP32/39/44 derivation | Display-only seed phrase | Educational, no real keys |
| Signing | ECDSA / Schnorr signatures | Simulated (no cryptography) | No real private keys |
| Broadcast | P2P network propagation | Local state mutation | No network access |
| TXID | SHA256d of serialized TX | Pseudo-random hex | No real serialization |
| Block time | ~10 minutes | Manual / no timer | Educational focus |
| Mempool | Real fee market | Preset tiers | Simplification |
| RBF | Sequence `0xFFFFFFFD` | Noted but not demonstrated | Scope |
| Addresses | Real on-chain addresses | Simulated, valid format | No real keys |
| Fee estimation | Mempool-based | Static fee rate slider | Simplification |

All monetary arithmetic, byte-level size calculations, weight unit math, and UTXO lifecycle rules match the Bitcoin protocol.
