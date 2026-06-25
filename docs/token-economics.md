# Token Economics

A reference for sponsors on the financial implications of `rate`, `cliff_duration`, and `total_duration`.

---

## Deposit Formula

The full allocation is transferred upfront at stream creation:

```
total_deposit = rate × total_duration
```

The cliff does **not** reduce the deposit — tokens accrue from `start_ledger` and are locked until `cliff_ledger`.

### Ledger-to-time reference

Stellar averages ~5 seconds per ledger:

```
ledgers_per_day   = 86_400 / 5  = 17_280
ledgers_per_week  = 17_280 × 7  = 120_960
ledgers_per_month = 17_280 × 30 = 518_400
ledgers_per_year  = 17_280 × 365 = 6_307_200
```

### Cliff catch-up amount

On the first claim after the cliff, all tokens accrued since `start_ledger` are released at once:

```
cliff_catchup = rate × cliff_duration
```

### Remaining linear drip

After the cliff catch-up, tokens continue to drip linearly until `end_ledger`:

```
remaining = rate × (total_duration - cliff_duration)
daily_drip = rate × ledgers_per_day
```

### Overflow guard

All values are stored as `i128`. The maximum safe deposit is:

```
max_deposit = 2^127 - 1  ≈  1.7 × 10^38
```

If `rate × total_duration` overflows `i128`, the contract returns `DepositOverflow` (error 5).

---

## Cliff Impact Analysis

A longer cliff increases the one-time catch-up payment relative to the total deposit:

```
cliff_ratio = cliff_duration / total_duration
catchup_pct = cliff_ratio × 100  (percent of total released at cliff)
```

| cliff / total ratio | Catch-up % at cliff |
|---|---|
| 10 % | 10 % |
| 25 % | 25 % |
| 33 % | 33 % |
| 50 % | 50 % |

A 50 % cliff means half the deposit is released in a single transaction — plan recipient wallet readiness and liquidity accordingly.

**Cancellation behaviour before the cliff:** if the sponsor cancels before `cliff_ledger`, the full deposit is refunded and the recipient receives nothing. This makes the cliff an all-or-nothing commitment gate.

---

## Worked Examples

### Example 1 — Employee 1-year vesting with 3-month cliff

Typical 4-year total vesting, but this example covers the first year.

```
rate           = 1 token/ledger
cliff_duration = 518_400 ledgers  (30 days × 3 months ≈ 90 days)
total_duration = 2_110_500 ledgers (≈ 365 days / 2 for illustration: use 6_307_200 for full year)

-- Simplified 90-day cliff, 365-day stream --
cliff_duration = 518_400   (≈ 30 days)
total_duration = 6_307_200 (≈ 365 days)
rate           = 10 tokens/ledger

total_deposit  = 10 × 6_307_200 = 63_072_000 tokens
cliff_catchup  = 10 × 518_400   =  5_184_000 tokens  (released at day 30)
remaining      = 10 × 5_788_800 = 57_888_000 tokens  (drip days 30–365)
daily_drip     = 10 × 17_280    =    172_800 tokens/day
```

### Example 2 — Grant vesting with 6-month cliff

```
rate           = 5 tokens/ledger
cliff_duration = 3_110_400 ledgers  (≈ 180 days)
total_duration = 6_220_800 ledgers  (≈ 360 days)

total_deposit  = 5 × 6_220_800 = 31_104_000 tokens
cliff_catchup  = 5 × 3_110_400 = 15_552_000 tokens  (50% released at cliff)
remaining      = 5 × 3_110_400 = 15_552_000 tokens
daily_drip     = 5 × 17_280    =     86_400 tokens/day
```

### Example 3 — Short contributor bounty (no meaningful cliff)

```
rate           = 100 tokens/ledger
cliff_duration = 17_280 ledgers   (1 day — effectively immediate)
total_duration = 120_960 ledgers  (7 days)

total_deposit  = 100 × 120_960 = 12_096_000 tokens
cliff_catchup  = 100 × 17_280  =  1_728_000 tokens  (released after day 1)
remaining      = 100 × 103_680 = 10_368_000 tokens
daily_drip     = 100 × 17_280  =  1_728_000 tokens/day
```

---

## Recommended Parameters

### Employee vesting (standard 4-year / 1-year cliff)

```
cliff_duration = 6_307_200   # ~365 days
total_duration = 25_228_800  # ~4 years
rate           = <allocation> / 25_228_800
```

### Grant vesting (6-month cliff, 2-year stream)

```
cliff_duration = 3_110_400   # ~180 days
total_duration = 12_614_400  # ~2 years
rate           = <allocation> / 12_614_400
```

### Advisor / short-term contributor (1-month cliff, 6-month stream)

```
cliff_duration = 518_400     # ~30 days
total_duration = 3_110_400   # ~180 days
rate           = <allocation> / 3_110_400
```

To find `rate` for a target allocation:

```
rate = floor(total_allocation / total_duration)
```

Note: any remainder from integer division is **not deposited** — size your allocation to be exactly divisible by `total_duration`, or accept a small rounding loss.

---

## Rate Calculator

> A JavaScript rate calculator tool is planned. Once available, it will be linked here.
> See the [sponsor cost calculator](./sponsor-cost-calculator.md) for a code snippet you can run today.
