# Quick Fee Calculator Spec (`fee_calculator.html`)

## 1. Objective
Provide a minimal, zero-friction, instant web utility for parents to compute customer transaction service fees on mobile or desktop without typing formulas or navigating clutter.

## 2. Core Pricing Formula
Let `A` = Customer Amount (positive number, PHP).

1. **Full thousands:** `thousands = Math.floor(A / 1000)`
   - Fee from thousands: `thousandsFee = thousands * 15`
2. **Remainder:** `rem = A % 1000`
   - `rem === 0` → `₱0`
   - `1 <= rem <= 200` → `₱5`
   - `201 <= rem <= 500` → `₱10`
   - `501 <= rem <= 999` → `₱15`
3. **Total Service Fee (Charge):** `totalFee = thousandsFee + remainderFee`
4. **Total to Collect (Amount + Fee):** `totalCollect = A + totalFee`

### Edge Cases
- `A <= 0` or empty input → Service Fee is `₱0`, Total to Collect is `₱0`, breakdown shows a neutral prompt.
- Decimal inputs (e.g., `200.50`) → `Math.ceil(rem)` determines the tier (`> 200` falls into `201–500`).

### Test Vectors
| Customer Amount (₱) | Full Thousands (× ₱15) | Remainder Amount (₱) | Remainder Tier Fee (₱) | Service Fee (₱) | Total to Collect (₱) |
|---:|---:|---:|---:|---:|---:|
| 100 | 0 (₱0) | 100 | ₱5 | **₱5** | ₱105 |
| 200 | 0 (₱0) | 200 | ₱5 | **₱5** | ₱205 |
| 201 | 0 (₱0) | 201 | ₱10 | **₱10** | ₱211 |
| 500 | 0 (₱0) | 500 | ₱10 | **₱10** | ₱510 |
| 1,000 | 1 (₱15) | 0 | ₱0 | **₱15** | ₱1,015 |
| 1,200 | 1 (₱15) | 200 | ₱5 | **₱20** | ₱1,220 |
| 3,500 | 3 (₱45) | 500 | ₱10 | **₱55** | ₱3,555 |

## 3. UI & UX Requirements
- **Minimal layout only:** No preset "Common Amounts" buttons and no "Quick Add" buttons. Only the essential controls are shown:
  1. **CASH IN & CASH OUT Guide Banner** (prominent top banner directly under the header with Tagalog instructions)
     - **CASH IN** (emerald-themed):
       - Sila ang magbibigay ng cash (perang papel) sa'yo.
       - Kunin ang GCash number nila.
       - I-send ang pera sa GCash number nila.
     - **CASH OUT** (sky-themed):
       - Sila ang magse-send ng pera sa GCash number mo.
       - I-check muna sa GCash app kung pumasok na ang pera.
       - Ibigay ang cash (perang papel) sa kanila.
  2. **Customer Amount (₱)** numeric input
  3. **Results Card** (dark, high-contrast)
  4. **Clear** button
  5. **Collapsible Fee Rate Guide**
- **Instant live calculation:** Updates on every `input` event; no "Calculate" button required.
- **Mobile-first input:** Uses `inputmode="numeric"` so mobile devices open the number pad immediately.
- **Explicit labeling for every number:**
  - Main results clearly label **Service Fee (Charge)** and **Total to Collect (Amount + Fee)**.
  - Inside the results card, a **How it's calculated** section displays a dynamic step-by-step breakdown labeling:
    - Full thousands count and fee (`e.g., 3 full thousands × ₱15 = ₱45`)
    - Remainder amount and its tier (`e.g., Remainder amount: ₱500 (₱201–₱500 tier) = ₱10`)
    - Total Service Fee addition (`e.g., Total Service Fee: ₱45 + ₱10 = ₱55`)
    - Total to Collect addition (`e.g., Total to Collect: ₱3,500 (Customer Amount) + ₱55 (Service Fee) = ₱3,555`)
  - Rate Guide table includes explicit column headers: **Amount Range (₱)** and **Service Fee (₱)**.
- **One-tap reset:** Prominent **Clear** button resets the input, results, and breakdown, and refocuses the input field.
- **Single-file delivery:** Self-contained `fee_calculator.html` (no build step, no frameworks required).

## 4. Acceptance Criteria
1. Typing `3500` immediately shows **Service Fee (Charge): ₱55**, **Total to Collect (Amount + Fee): ₱3,555**, and the labeled step-by-step breakdown.
2. Typing `1200` immediately shows **Service Fee (Charge): ₱20** and **Total to Collect (Amount + Fee): ₱1,220**.
3. No "Common Amounts" or "Quick Add" buttons appear anywhere on the screen.
4. Clicking **Clear** resets all values to `₱0` and returns focus to the input box.
5. Every displayed number has a clear text label indicating what it represents.
6. A prominent **CASH IN** and **CASH OUT** instruction banner appears at the top of the card directly below the header.
