# Error Handling Guide

Reference for integrators consuming the `VestingDrips` contract on Stellar.

---

## Error Code Table

| Code | Name | Trigger | Recommended Action |
|------|------|---------|-------------------|
| 1 | `ScheduleNotFound` | No active vesting schedule exists for the recipient | Verify the recipient address; do not retry without creating a stream first |
| 2 | `CliffNotReached` | `claim_vested` called before `cliff_ledger` | Wait until the cliff ledger is reached; poll `is_cliff_passed` |
| 3 | `InvalidDuration` | `total_duration` ≤ `cliff_duration` | Fix input: `total_duration` must be strictly greater than `cliff_duration` |
| 4 | `InvalidRate` | `rate` is zero or negative | Fix input: `rate` must be a positive integer |
| 5 | `DepositOverflow` | `rate × total_duration` overflows `i128` | Reduce `rate` or `total_duration` |
| 6 | `ScheduleAlreadyExists` | A stream already exists for this recipient | Cancel the existing stream first, or use a different recipient address |
| 7 | `NothingToClaim` | Claimable amount is zero at the current ledger | Wait for more ledgers to accrue; check `claimable_amount` view before calling |

---

## JavaScript (Stellar SDK)

```js
import { Contract, SorobanRpc, TransactionBuilder, Networks, BASE_FEE } from "@stellar/stellar-sdk";

const ERRORS = {
  1: { name: "ScheduleNotFound",    retryable: false, message: "No vesting schedule found for this address." },
  2: { name: "CliffNotReached",     retryable: true,  message: "Tokens are still locked. The cliff period has not passed yet." },
  3: { name: "InvalidDuration",     retryable: false, message: "Stream duration is invalid." },
  4: { name: "InvalidRate",         retryable: false, message: "Token rate must be a positive number." },
  5: { name: "DepositOverflow",     retryable: false, message: "Deposit amount is too large." },
  6: { name: "ScheduleAlreadyExists", retryable: false, message: "A vesting stream already exists for this recipient." },
  7: { name: "NothingToClaim",      retryable: true,  message: "No tokens available to claim yet." },
};

async function claimVested(server, contract, recipient, keypair) {
  const account = await server.getAccount(keypair.publicKey());

  const tx = new TransactionBuilder(account, {
    fee: BASE_FEE,
    networkPassphrase: Networks.TESTNET,
  })
    .addOperation(contract.call("claim_vested", recipient))
    .setTimeout(30)
    .build();

  const prepared = await server.prepareTransaction(tx);
  prepared.sign(keypair);

  const result = await server.sendTransaction(prepared);

  if (result.status === "ERROR") {
    const code = parseContractErrorCode(result);
    const err = ERRORS[code];
    if (!err) throw new Error(`Unknown contract error code: ${code}`);

    console.error(`[${err.name}] ${err.message}`);

    if (err.retryable) {
      // For code 2: poll is_cliff_passed; for code 7: poll claimable_amount
      console.log("This error is transient — retry after waiting for more ledgers.");
    }

    throw Object.assign(new Error(err.message), { code, ...err });
  }

  return result;
}

// Extract the u32 error code from a failed simulation or transaction result.
function parseContractErrorCode(result) {
  // result.resultXdr contains a ScVal of type ScvError with the contract error code.
  const match = result.resultXdr?.match(/contractError:(\d+)/);
  return match ? parseInt(match[1], 10) : null;
}
```

### Checking claimability before submitting

```js
async function getClaimableAmount(server, contractId, recipientAddress) {
  const contract = new Contract(contractId);
  const result = await server.simulateTransaction(
    buildReadOnlyTx(contract.call("claimable_amount", recipientAddress))
  );
  // Returns i128; 0 means cliff not yet reached or stream finished.
  return BigInt(result.result.retval.value());
}
```

---

## Rust (soroban-client / test harness)

```rust
use soroban_sdk::Error;

// Map a contract invocation error to a user-facing string.
fn describe_error(code: u32) -> &'static str {
    match code {
        1 => "No vesting schedule found. Verify the recipient address.",
        2 => "Cliff not reached. Wait until the cliff ledger passes.",
        3 => "Invalid duration: total_duration must exceed cliff_duration.",
        4 => "Invalid rate: must be a positive integer.",
        5 => "Deposit overflow: reduce rate or total_duration.",
        6 => "Schedule already exists for this recipient.",
        7 => "Nothing to claim yet. Try again after more ledgers accrue.",
        _ => "Unknown contract error.",
    }
}

fn is_retryable(code: u32) -> bool {
    matches!(code, 2 | 7)
}

// Usage in an integration test or CLI tool:
fn handle_claim_result(result: Result<i128, Error>) {
    match result {
        Ok(amount) => println!("Claimed {} tokens", amount),
        Err(e) => {
            let code = e.type_code() as u32; // extract the u32 discriminant
            eprintln!("Contract error {}: {}", code, describe_error(code));
            if is_retryable(code) {
                eprintln!("Retryable — wait for more ledgers before retrying.");
            }
        }
    }
}
```

---

## Retry Logic

Only errors **2** (`CliffNotReached`) and **7** (`NothingToClaim`) are transient. All others indicate a programming error or invalid state and should not be retried without fixing the root cause.

Before calling `claim_vested`, use the view functions to avoid unnecessary transactions:

```
1. is_cliff_passed(recipient)  → false? Wait. Don't submit.
2. claimable_amount(recipient) → 0?     Wait. Don't submit.
3. claim_vested(recipient)     → submit.
```

Suggested polling interval: one Stellar ledger ≈ 5 seconds. Exponential backoff is unnecessary; ledger close times are predictable.
