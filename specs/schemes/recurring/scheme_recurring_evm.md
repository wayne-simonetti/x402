# Scheme: `recurring` on `EVM`

## Summary

The `recurring` scheme on EVM enables periodic, fixed-amount payments authorized by a single client signature. The client signs a Permit2 `PermitSingle` granting an allowance of `amount × maxPeriods` to a new on-chain contract, the `x402SubscriptionProxy`. The proxy enforces per-subscription cadence and period-count bounds on-chain so that the client's worst-case loss is the full allowance only if `maxPeriods` settlements occur at the agreed cadence — never more, never sooner.

This scheme uses Permit2's **AllowanceTransfer** flow (not SignatureTransfer). AllowanceTransfer is what makes a single client signature usable across many settlements while preserving on-chain revocability via `Permit2.lockdown` or by setting the allowance to zero.

| AssetTransferMethod      | Use Case                                                                          | Notes                                                          |
| :----------------------- | :-------------------------------------------------------------------------------- | :------------------------------------------------------------- |
| **Permit2 AllowanceTransfer** | All ERC-20 tokens. Client signs an allowance once; the proxy pulls one period at a time. | Requires the new `x402SubscriptionProxy` contract.             |

> **Note**: EIP-3009 (`transferWithAuthorization`) is **not supported** for `recurring` because it is single-shot by construction. The `upto` scheme's `permitWitnessTransferFrom` (Permit2 SignatureTransfer) is similarly unsuitable because it consumes the signature in one settlement.

---

## Use Cases

- **Streaming subscriptions**: $9.99 / month for video access, auto-renewing for up to 24 months
- **API plans**: $50 / month for a fixed call quota, auto-renewing
- **Recurring sponsorship**: $10 / month to an open-source maintainer for up to 12 months

---

## 1. AssetTransferMethod: `Permit2` (AllowanceTransfer)

This scheme uses Permit2's `permit` + `transferFrom` flow combined with the new [`x402SubscriptionProxy`](#reference-implementation-x402subscriptionproxy) contract, which enforces cadence and period-count on-chain.

The `permitSingle.details.amount` represents the **total** authorized exposure (`amount × maxPeriods`). The proxy pulls exactly `amount` per period from this allowance.

### Phase 1: One-Time Gas Approval

Identical to `upto` and `exact`: the user MUST approve the [**Permit2 Contract** (Canonical Address)](#canonical-permit2) to spend their tokens. This is a one-time setup. The same three approval methods apply:

- Option A: Direct user approval (standard, user pays gas)
- Option B: Sponsored ERC20 approval (extension: [`erc20ApprovalGasSponsoring`](../../extensions/erc20_gas_sponsoring.md))
- Option C: EIP-2612 permit (extension: [`eip2612GasSponsoring`](../../extensions/eip2612_gas_sponsoring.md))

See [`scheme_upto_evm.md`](../upto/scheme_upto_evm.md#phase-1-one-time-gas-approval) for the detailed flows.

### Phase 2: `PAYMENT-SIGNATURE` Header Payload

The `payload` field MUST contain:

- `signature`: The signature over the Permit2 `PermitSingle` structure.
- `permit2Authorization`: Parameters to reconstruct the message.
- `subscription`: The subscription parameters bound to the authorization.

> **Requirement**: The `x402SubscriptionProxy` contract MUST be deployed to the same address across all supported EVM chains using `CREATE2`.

**Example PaymentRequired (402 Response):**

```json
{
  "x402Version": 2,
  "error": "PAYMENT-SIGNATURE header is required",
  "resource": {
    "url": "https://stream.example.com/subscribe",
    "description": "Monthly streaming access",
    "mimeType": "application/json"
  },
  "accepts": [
    {
      "scheme": "recurring",
      "network": "eip155:8453",
      "amount": "9990000",
      "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
      "payTo": "0x209693Bc6afc0C5328bA36FaF03C514EF312287C",
      "maxTimeoutSeconds": 300,
      "extra": {
        "name": "USDC",
        "version": "2",
        "period": 2592000,
        "maxPeriods": 24,
        "deadline": "1893456000",
        "tokenTtlSeconds": 2592000
      }
    }
  ]
}
```

**Example PaymentPayload (Client Request, first period):**

```json
{
  "x402Version": 2,
  "resource": {
    "url": "https://stream.example.com/subscribe",
    "description": "Monthly streaming access",
    "mimeType": "application/json"
  },
  "accepted": {
    "scheme": "recurring",
    "network": "eip155:8453",
    "amount": "9990000",
    "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    "payTo": "0x209693Bc6afc0C5328bA36FaF03C514EF312287C",
    "maxTimeoutSeconds": 300,
    "extra": {
      "name": "USDC",
      "version": "2",
      "period": 2592000,
      "maxPeriods": 24,
      "deadline": "1893456000",
      "tokenTtlSeconds": 2592000
    }
  },
  "payload": {
    "signature": "0x2d6a7588d6acca505cbf0d9a4a227e0c52c6c34008c8e8986a1283259764173608a2ce6496642e377d6da8dbbf5836e9bd15092f9ecab05ded3d6293af148b571c",
    "permit2Authorization": {
      "details": {
        "token": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
        "amount": "239760000",
        "expiration": "1893456000",
        "nonce": "0"
      },
      "from": "0x857b06519E91e3A54538791bDbb0E22373e36b66",
      "spender": "0xx402SubscriptionProxyAddress",
      "sigDeadline": "1740672154"
    },
    "subscription": {
      "subscriptionId": "0xb5c4...e9a1",
      "payee": "0x209693Bc6afc0C5328bA36FaF03C514EF312287C",
      "amount": "9990000",
      "period": 2592000,
      "maxPeriods": 24
    }
  }
}
```

Subsequent in-subscription settlement requests (period 2 onwards) MUST reference the same `subscriptionId` and MAY omit the `permit2Authorization` block, because the on-chain allowance has already been recorded by the proxy from the first settlement.

### Phase 3: Verification Logic

The verifier MUST execute these checks in order:

1. **Verify** `payload.signature` recovers to `permit2Authorization.from` over the Permit2 `PermitSingle` typed-data hash. (Required only on the first settlement of a subscription.)

2. **Verify** the client has enabled the Permit2 approval. If `ERC20.allowance(from, Permit2_Address) < permit2Authorization.details.amount`:

   - Check for the [`erc20ApprovalGasSponsoring`](../../extensions/erc20_gas_sponsoring.md) extension.
   - Check for the [`eip2612GasSponsoring`](../../extensions/eip2612_gas_sponsoring.md) extension.
   - **If neither exists**: Return `412 Precondition Failed` (Error Code: `PERMIT2_ALLOWANCE_REQUIRED`).

3. **Verify** the client has sufficient balance of `asset` to cover `subscription.amount`.

4. **Verify** the requirement bindings:

   - `permit2Authorization.details.token == requirements.asset`
   - `permit2Authorization.details.amount == subscription.amount × subscription.maxPeriods`
   - `permit2Authorization.spender == x402SubscriptionProxy address for this chain`
   - `permit2Authorization.details.expiration == requirements.extra.deadline`
   - `subscription.payee == requirements.payTo`
   - `subscription.amount == requirements.amount`
   - `subscription.period == requirements.extra.period`
   - `subscription.maxPeriods == requirements.extra.maxPeriods`

5. **Verify** the `permit2Authorization.sigDeadline` is in the future.

6. **Verify** the token and network match the requirement.

7. **Verify** cadence and period count against on-chain proxy state:

   - Read `subscriptions[subscriptionId]` from `x402SubscriptionProxy`.
   - If the subscription exists:
     - `state.cancelledAt == 0` MUST hold (not cancelled).
     - `state.chargesCount < maxPeriods` MUST hold.
     - `now >= state.lastChargedAt + period` MUST hold (cadence).
   - If the subscription does not exist (first settlement), no on-chain state check is required.

8. **Simulation**: Simulate `x402SubscriptionProxy.charge(subscriptionId, ...)` (or `chargeFirst` for the first settlement, which also calls `Permit2.permit`) and confirm it would succeed.

### Phase 4: Settlement Logic

Settlement is performed by calling `x402SubscriptionProxy`. The first settlement and subsequent settlements use different entrypoints:

**First settlement:**

Call `x402SubscriptionProxy.chargeFirst(permitSingle, signature, subscription)`. The proxy MUST:

1. Call `Permit2.permit(owner, permitSingle, signature)` to register the allowance.
2. Hash the canonical subscription parameters into `subscriptionId = keccak256(abi.encode(owner, payee, asset, amount, period, maxPeriods, expiration))`.
3. Initialize `subscriptions[subscriptionId] = { lastChargedAt: now, chargesCount: 1, cancelledAt: 0 }`.
4. Call `Permit2.transferFrom(owner, payee, amount, asset)` for `subscription.amount`.

**Subsequent settlements:**

Call `x402SubscriptionProxy.charge(subscriptionId)`. The proxy MUST:

1. Load `state = subscriptions[subscriptionId]` and revert if `state.cancelledAt != 0`.
2. Revert if `state.chargesCount >= maxPeriods`.
3. Revert if `now < state.lastChargedAt + period`.
4. Set `state.lastChargedAt = now` and `state.chargesCount += 1`.
5. Call `Permit2.transferFrom(owner, payee, amount, asset)` for `subscription.amount`.

**Cancellation:**

The client cancels by either:

- Calling `x402SubscriptionProxy.cancel(subscriptionId)` directly from the `owner` address. The proxy MUST set `state.cancelledAt = now`.
- Calling `Permit2.lockdown` or `Permit2.approve(token, spender, 0, 0)` to revoke the underlying allowance. The proxy MUST fail closed on subsequent `charge` calls because the `transferFrom` will revert.

Resource servers using period-scoped access tokens SHOULD treat `cancelledAt != 0` as terminating access at the end of the currently paid period, not immediately, unless the resource server explicitly states otherwise in its terms.

**Access token issuance (recommended):**

After a successful settlement, the resource server SHOULD issue a JWT with:

- `sub`: client address
- `iss`: resource server identity
- `aud`: resource URL
- `iat`: settlement timestamp
- `exp`: `iat + period` (or `iat + tokenTtlSeconds` if explicitly set)
- `subscriptionId`: the on-chain subscription identifier
- `period`: the period index just settled

The token MUST be HMAC- or asymmetrically-signed with a server-controlled key. See [`scheme_timed.md`](../timed/scheme_timed.md) for the canonical token format.

**Example SettlementResponse:**

```json
{
  "success": true,
  "transaction": "0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef",
  "network": "eip155:8453",
  "payer": "0x857b06519E91e3A54538791bDbb0E22373e36b66",
  "amount": "9990000",
  "subscriptionId": "0xb5c4...e9a1",
  "periodIndex": 1,
  "nextChargeableAfter": "1743264089"
}
```

---

## 2. PaymentRequirements Schema

The `recurring` scheme uses the following `PaymentRequirements` schema:

| Field Name          | Type     | Required | Description                                                                            |
| ------------------- | -------- | -------- | -------------------------------------------------------------------------------------- |
| `scheme`            | `string` | Required | MUST be `"recurring"`                                                                  |
| `network`           | `string` | Required | Blockchain network identifier in CAIP-2 format (e.g., `"eip155:8453"`)                 |
| `amount`            | `string` | Required | Per-period amount in atomic token units                                                |
| `asset`             | `string` | Required | Token contract address                                                                 |
| `payTo`             | `string` | Required | Recipient wallet address                                                               |
| `maxTimeoutSeconds` | `number` | Required | Maximum time allowed for any single settlement to complete                             |
| `extra`             | `object` | Required | MUST include `name`, `version`, `period`, `maxPeriods`, `deadline`. MAY include `tokenTtlSeconds`. |

### `extra` fields specific to `recurring`

| Field Name        | Type     | Required | Description                                                                                  |
| ----------------- | -------- | -------- | -------------------------------------------------------------------------------------------- |
| `name`            | `string` | Required | Token name (for Permit2 domain separator)                                                    |
| `version`         | `string` | Required | Token version (for Permit2 domain separator)                                                 |
| `period`          | `number` | Required | Period length in seconds (e.g., `2592000` for 30 days)                                       |
| `maxPeriods`      | `number` | Required | Maximum number of periods the authorization covers                                           |
| `deadline`        | `string` | Required | Unix timestamp after which the authorization MUST be treated as expired                       |
| `tokenTtlSeconds` | `number` | Optional | Lifetime of the issued access token. If omitted, defaults to `period`. MUST NOT exceed `period`. |

> **Note**: Unlike `upto`, the `amount` field in `recurring` is **not** phase-dependent. It is always the per-period charge. The total exposure is `amount × maxPeriods` and is recorded on-chain in the Permit2 allowance, not in `PaymentRequirements`.

---

## 3. SettlementResponse Schema Extension

The `recurring` scheme extends the base [`SettlementResponse`](../../x402-specification-v2.md#53-settlementresponse-schema) with subscription-specific fields:

| Field Name             | Type      | Required | Description                                                          |
| ---------------------- | --------- | -------- | -------------------------------------------------------------------- |
| `success`              | `boolean` | Required | Indicates whether the periodic settlement succeeded                  |
| `errorReason`          | `string`  | Optional | Error reason if settlement failed (omitted if successful)            |
| `payer`                | `string`  | Optional | Address of the payer's wallet                                        |
| `transaction`          | `string`  | Required | Blockchain transaction hash for this period's settlement              |
| `network`              | `string`  | Required | Blockchain network identifier in CAIP-2 format                       |
| `amount`               | `string`  | Required | Amount charged for this period in atomic token units                 |
| `subscriptionId`       | `string`  | Required | The on-chain subscription identifier (32-byte hex string)            |
| `periodIndex`          | `number`  | Required | 1-indexed period number just settled                                 |
| `nextChargeableAfter`  | `string`  | Required | Unix timestamp at which the next period MAY be settled                |

---

## 4. Error Codes

The `recurring` scheme uses the standard x402 error codes defined in the [x402 specification](../../x402-specification-v2.md#9-error-handling).

### Scheme-Specific Error Codes

- **`invalid_recurring_evm_payload_cadence_violation`**: Attempted to settle before `lastChargedAt + period`.
- **`invalid_recurring_evm_payload_max_periods_exceeded`**: Attempted to settle after `maxPeriods` settlements have already occurred.
- **`invalid_recurring_evm_payload_subscription_cancelled`**: Attempted to settle a subscription whose `cancelledAt != 0`.
- **`invalid_recurring_evm_payload_authorization_expired`**: Attempted to settle after the Permit2 `expiration` / `deadline` has passed.
- **`invalid_recurring_evm_payload_subscription_mismatch`**: The `subscriptionId` derived from the payload does not match the on-chain state, or the payload fields do not match the original signed authorization.

---

## Annex

### Canonical Permit2

The Canonical Permit2 contract address is published at [https://docs.uniswap.org/contracts/v4/deployments](https://docs.uniswap.org/contracts/v4/deployments). `recurring` uses the **AllowanceTransfer** entrypoints (`permit`, `transferFrom`, `lockdown`), not the SignatureTransfer entrypoints used by `exact` and `upto`.

### Reference Implementation: `x402SubscriptionProxy`

`recurring` requires a new on-chain contract, `x402SubscriptionProxy`, deployed to the same address across all supported EVM chains via `CREATE2`. The contract MUST expose at least the following surface:

```solidity
struct Subscription {
    address payee;
    address asset;
    uint160 amount;       // per period
    uint48  period;       // seconds
    uint48  maxPeriods;
    uint48  expiration;   // matches Permit2 allowance expiration
}

struct SubscriptionState {
    uint48 lastChargedAt;
    uint48 chargesCount;
    uint48 cancelledAt;
}

mapping(bytes32 => SubscriptionState) public subscriptions;

function chargeFirst(
    IPermit2.PermitSingle calldata permitSingle,
    bytes calldata signature,
    Subscription calldata sub
) external returns (bytes32 subscriptionId);

function charge(bytes32 subscriptionId) external;

function cancel(bytes32 subscriptionId) external; // only owner

function subscriptionIdOf(address owner, Subscription calldata sub)
    external pure returns (bytes32);
```

The proxy MUST enforce cadence (`now >= lastChargedAt + period`), period count (`chargesCount < maxPeriods`), expiration, and cancellation checks atomically with each `charge` call.

The proxy MUST NOT hold custody of tokens beyond the duration of a single `charge` transaction. All transfers MUST go `owner → payee` directly via `Permit2.transferFrom`.

---

## Security Considerations

1. **Bounded exposure is on-chain.** The client's maximum loss is the Permit2 allowance (`amount × maxPeriods`), enforced by Permit2 itself. The `x402SubscriptionProxy` cannot exceed this cap regardless of how `charge` is invoked.

2. **Cadence is on-chain.** Unlike a naive allowance-based scheme where a malicious facilitator could drain the entire allowance in one transaction, `x402SubscriptionProxy.charge` reverts on cadence violations. The strongest trust assumption is therefore against the proxy's code, not the facilitator's policy.

3. **Cancellation is trustless.** The client can cancel by calling `cancel(subscriptionId)` directly, by lowering the underlying Permit2 allowance to zero, or by invoking `Permit2.lockdown`. Any of these MUST cause subsequent `charge` calls to revert.

4. **Long-lived authorizations widen the wallet-compromise window.** A 2-year `recurring` authorization gives an attacker who compromises the client wallet up to `amount × maxPeriods` of attack surface. Clients SHOULD consider this when choosing `maxPeriods` and `deadline`.

5. **Period boundary is by block timestamp.** EVM `block.timestamp` has miner/validator tolerance of seconds. Resource servers MUST NOT assume settlement and token issuance are aligned to the millisecond. Period boundaries should be treated as approximate within a few seconds.

6. **Subscription ID collisions.** `subscriptionId` is derived from `(owner, payee, asset, amount, period, maxPeriods, expiration)`. Two subscriptions with identical parameters from the same owner to the same payee MUST be disambiguated by varying `expiration` or by including a nonce in the hash. Implementations SHOULD include a `salt` field in the subscription struct to make identical-parameter subscriptions cheap to spawn.

7. **Access token reuse across periods.** Period-scoped JWTs MUST set `exp` no later than `lastChargedAt + period`. Servers MUST NOT issue tokens with `exp` derived from `now`, as that would allow a token issued late in a period to leak into the next unpaid period.

8. **Facilitator liveness.** Unlike `exact` and `upto`, `recurring` requires the facilitator (or some other actor) to remember to invoke `charge` at each period boundary. The scheme makes no on-chain liveness guarantee. Resource servers SHOULD document how missed renewals are handled (grace period, immediate access revocation, etc.) in their terms.
