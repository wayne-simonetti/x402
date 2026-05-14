# Scheme: `recurring`

## Summary

`recurring` is a scheme that authorizes a series of fixed-amount, periodic transfers from a client to a resource server based on a single signing ceremony. After one authorization, the resource server (via the facilitator) MAY pull the next period's payment without further client interaction, until either the maximum number of periods is reached, the authorization expires, or the client cancels.

This scheme is intended for subscription-style relationships where the per-period amount and cadence are known in advance and the client wants an "auto-renew" experience comparable to traditional card-on-file billing.

The on-chain payment mechanics use a **time-bounded, capped allowance** rather than a single-use authorization: the client signs once for `amount × maxPeriods` of total exposure, and each periodic settlement consumes one period's worth of that allowance. Cadence between settlements is enforced by the facilitator (and, for the EVM reference implementation, by an on-chain subscription proxy). Cancellation is performed by the client on-chain by revoking the underlying allowance or invoking the cancellation entrypoint on the proxy.

## Example Use Cases

- A streaming service offering monthly auto-renewing subscriptions ($X / 30 days)
- A SaaS API selling tiered monthly access plans
- A periodic data feed (weekly market reports, daily training-data deltas)
- A recurring donation or sponsorship to a creator or open-source maintainer
- A periodic compute lease (e.g., a managed inference endpoint billed monthly)

## Core Properties (MUST)

The `recurring` scheme MUST enforce the following properties across ALL network implementations:

### 1. Single Signing Ceremony

The client MUST be able to authorize the entire subscription with a single signature. Subsequent periodic settlements MUST NOT require any additional client interaction.

- Rationale: This is the defining UX property of "auto-renew." A scheme that required a fresh signature each period would be indistinguishable from repeated `exact` payments and would not satisfy the subscription use case.

### 2. Bounded Total Exposure

The authorization MUST cap the client's total exposure at `amount × maxPeriods`. The facilitator MUST NOT be able to extract more than this bound regardless of cadence violations, signature mishandling, or compromise.

- Rationale: A worst-case ceiling is the client's only protection against a malicious or compromised facilitator. The cap MUST be enforceable on-chain (e.g., via an allowance), not solely by off-chain policy.

### 3. Periodic Cadence Enforcement

Each settlement after the first MUST be rejected unless `now >= lastSettledAt + period`. Implementations MUST enforce cadence at the strongest layer available on the target network: on-chain when feasible, in the facilitator otherwise.

- Rationale: Without cadence enforcement, the allowance degenerates into a single bucket that a malicious facilitator could drain in one transaction. Cadence is what makes `recurring` distinct from "a large `exact` payment paid in arrears."

### 4. Period-Count Bound

The number of settlements against a single authorization MUST NOT exceed `maxPeriods`. After `maxPeriods` settlements, the authorization MUST be treated as exhausted regardless of remaining allowance or unexpired `deadline`.

- Rationale: `maxPeriods` is the second leg of the bounded-exposure guarantee and gives the client a calendar-time ceiling on how long the relationship can run.

### 5. Recipient Binding

The authorization MUST cryptographically bind the recipient address. The facilitator MUST NOT be able to redirect any periodic settlement to an address other than the one the client signed.

- Rationale: Identical to `upto` and `exact` — prevents a malicious or compromised facilitator from stealing funds. For long-lived `recurring` authorizations this property is more important than for single-shot schemes, because the window of exposure is longer.

### 6. Client-Initiated Cancellation

The client MUST be able to cancel the subscription at any time without the cooperation of the resource server or facilitator. After cancellation, all subsequent settlement attempts MUST fail closed.

- Rationale: Subscriptions that cannot be cancelled trustlessly invert the usual consumer-protection assumption and would not be acceptable for general use.

- Implementation: Cancellation MAY be effected by revoking the underlying on-chain allowance, by invoking a cancellation entrypoint on a subscription proxy, or both. The mechanism MUST be permissionless from the client's perspective.

### 7. Period-Scoped Access (Recommended)

Resource servers SHOULD issue a period-scoped access credential after each successful settlement so that subsequent in-period requests do not require a fresh on-chain interaction. This credential SHOULD follow the same shape as the `timed` scheme's access token (a server-signed JWT with `exp` set to `lastSettledAt + period`).

- Rationale: For high-frequency resources (e.g., a streaming endpoint hit many times per minute), gating every request on an on-chain check is prohibitively expensive. A period-scoped token makes per-request access cheap while preserving the on-chain audit trail for the billing events themselves.

- Implementation: See `scheme_timed.md` for the access-token issuance pattern. Resource servers using `recurring` SHOULD reuse the same JWT issuance and verification code; the only difference is that the token's `exp` is derived from the period boundary rather than a one-time validity window.

## Use Cases

### Monthly streaming subscription

1. User clicks "Subscribe — $9.99 / month" on a streaming service.
2. Server returns `402` with a `recurring` requirement: `amount = $9.99`, `period = 30 days`, `maxPeriods = 24`, `deadline = now + 2 years`, `payTo = <service address>`.
3. User signs one authorization in their wallet authorizing up to `$9.99 × 24 = $239.76` of total exposure over 2 years.
4. The facilitator settles period 1 immediately and the server issues a 30-day access token.
5. ~30 days later, the facilitator submits the period-2 settlement; the on-chain (or facilitator-side) cadence check passes; a new 30-day token is issued.
6. After 24 months the authorization is exhausted; the client signs a new one to continue.
7. At any point the user revokes the allowance from their wallet; the next renewal fails closed and access lapses at the end of the currently paid period.

### Recurring API plan

A pricing tier like "1M calls / month for $50" can be encoded as `amount = $50`, `period = 30 days`, `maxPeriods` chosen by the client. The resource server enforces the call quota per period as application-layer policy, decoupled from the on-chain billing.

## Out of Scope

The following patterns are NOT supported by `recurring` and would require different schemes:

- **Variable per-period amounts**: Each period MUST charge `amount` exactly. Usage-metered recurring billing (e.g., "$X base + $Y per call") is out of scope and SHOULD be modelled as `recurring` (for the base) composed with `upto` (for the metered overage), or as a future `recurring-metered` scheme.
- **Continuous money streams**: Per-second flows in the style of Superfluid are a different model and would warrant a separate `stream` scheme.
- **Open-ended unbounded authorizations**: All `recurring` authorizations MUST have explicit `maxPeriods` and `deadline` bounds. Authorizations without a cap are out of scope.
- **Mid-period refunds and proration**: The scheme does not prescribe refund semantics. Resource servers MAY implement refunds out-of-band; the scheme itself only describes the forward billing flow.
- **Single-shot payments**: Use `exact` or `timed`.

## Critical Validation Requirements

While implementation details vary by network, facilitators and resource servers MUST enforce the following for all `recurring` payments:

- **Authorization integrity**: Each periodic settlement MUST be verified against the original client-signed authorization. Forged or modified authorizations MUST be rejected.
- **Cadence**: Settlements before `lastSettledAt + period` MUST be rejected. Implementations MUST document where this check is enforced (on-chain proxy vs. facilitator) and the trust assumption that follows.
- **Period count**: Settlements that would cause the cumulative count to exceed `maxPeriods` MUST be rejected.
- **Deadline**: Settlements after the authorization's `deadline` MUST be rejected even if `maxPeriods` has not been reached.
- **Cancellation observability**: Facilitators MUST observe on-chain cancellation (allowance revocation or proxy-level cancel) before scheduling the next settlement attempt. Settlements MUST fail closed if cancellation has occurred.
- **Token scope (if access tokens are used)**: Period-scoped access tokens MUST be bound to the specific resource URL and MUST expire no later than `lastSettledAt + period`.
- **Replay prevention**: The underlying authorization MUST be replay-resistant such that a settled period cannot be re-settled.

Network-specific rules and implementation details are defined in the per-network scheme documents:

- EVM chains: See [`scheme_recurring_evm.md`](./scheme_recurring_evm.md)
