# Webhooks

Events that occur in Pay3, such as card issuance, are pushed to your endpoint, so you can stay in sync without polling.

## Configuration

The receiving endpoint and the signing key are managed under **Developer → Webhooks** in the partner console.

- The receiving endpoint (HTTPS) and an optional description.
- The events you subscribe to, chosen from [Event types](#event-types). All are selected by default, and `ping` is delivered regardless. Unsubscribed events are not delivered and do not appear in the delivery log.
- The signing key, issued with the endpoint. It can be revealed at any time in the console, and reissuing it invalidates the previous key immediately.

## Delivery format

Events are delivered as a `POST` with a JSON body to the registered URL.

| Header | Contents |
|---|---|
| `X-Pay3-Event` | Event type, for example `card.issued` |
| `X-Pay3-Delivery` | Delivery id (unchanged across retries) |
| `X-Pay3-Signature` | Signature (see below) |

```json
{
  "id": "<delivery-uuid>",
  "type": "card.issued",
  "created_at": "2026-09-15T01:50:00.000Z",
  "data": { "userId": "<uuid>", "cardId": "<uuid>", "cardType": "virtual", "issuedAt": "2026-09-15T01:50:00.000Z" }
}
```

`data` contains only the fields defined for that event type. Raw responses from the card platform or the identity verification provider are never relayed.

## Signature verification

`X-Pay3-Signature` is an HMAC-SHA256 (hex) over the raw body as received, keyed with the webhook secret. Verification is required; discard any request that fails it.

```js
import crypto from "node:crypto";

function verify(rawBody, signature, secret) {
  const expected = crypto.createHmac("sha256", secret).update(rawBody).digest("hex");
  return crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(signature));
}
```

## Retries

- A `2xx` response counts as a successful delivery.
- `5xx`, a 10-second timeout, and connection failures are retried with exponential backoff, up to 6 times. Retries run on a 5-minute cycle, so arrival can be up to 5 minutes later than the table below.
- `4xx` responses are not retried, because resending the same payload would not change the outcome; the delivery is marked `failed` immediately. `408`, `425`, and `429` are the exceptions and are retried.

| Retry | 1st | 2nd | 3rd | 4th | 5th | 6th (last) |
|---|---|---|---|---|---|---|
| Wait since the previous failure | 30 s | 60 s | 2 min | 4 min | 8 min | 16 min |

The wait is 30 seconds × 2^(retry − 1), capped at 1 hour. After 6 failed retries the delivery is marked `failed` — at most 7 attempts including the first. Recover anything you missed from the API (`GET /pool/ledger`, `GET /pool/transfers`, `GET /users/list`; and, once `card.closed` is available, `POST /card/fetch_cards` with `cardId`).

Process deliveries idempotently, de-duplicating on the body's `id` (equal to `X-Pay3-Delivery`). A retry arrives with the same `id` and the same bytes. `created_at` is the time the underlying state changed, fixed at first dispatch, so it does not change on retry.

## Delivery status

| State | Meaning |
|---|---|
| `pending` | Waiting to be delivered (first attempt, or waiting for a retry) |
| `delivered` | A `2xx` was received |
| `failed` | Delivery was attempted and failed, and the retry limit (6) was reached |
| `skipped_no_endpoint` | No endpoint was registered, so delivery was never attempted |

`skipped_no_endpoint` is not a delivery failure. Only events that occur after an endpoint is registered are delivered; earlier events are recorded this way and are never re-sent, so read them back from the API.

## Event types

| Event | Emitted when | `data` fields |
|---|---|---|
| `user.registered` | A new user signs up through your referral link, or through the invite code of one of your users | `userId, email, name, partnerRefCode, registeredAt, inviteCode, invitedByUserId, invitedByInviteCode, inviteEnabled` |
| `user.kyc.updated` | The result of either verification stage changes | `userId, kycStatus, stage, stageStatus, stageReason, name, updatedAt` |
| `card.issued` | A card is issued (`cardType` is `virtual` or `physical`) | `userId, cardId, cardType, issuedAt` |
| `card.activated` | A physical card is activated | `userId, cardId, cardType, activatedAt` |
| `card.closed` | *SANDBOX only for now.* A card can no longer be used (cancelled or expired) | `userId, cardId, cardType, status, closedAt` |
| `transaction.created` | A card payment by one of your users is authorised or declined | `userId, transaction` — `transaction` is `{ id, kind, status, amount, currency, cardId, occurredAt, merchant: { name, city, country, mcc } }`. `kind` is `"spend"`; `status` is `"completed"` or `"declined"`; `amount` is the amount in the merchant's `currency` (a number); `occurredAt` is the time of the payment in epoch milliseconds, as a string (`"1795941460052"`) |
| `pool.deposit.credited` | A pool credit is applied | `referenceId, grossAmount, feeAmount, netAmount, available, currency, transactionHash, chain, sourceAddress, creditedAt` |
| `pool.deposit.held` | A deposit to your pool arrived but was not credited | `transactionHash, chain, reason` |
| `pool.transfer.completed` | A charge is applied | `transferId, userId, amount, settledAt, settlementMode` |
| `pool.transfer.failed` | A charge fails and the amount is returned | `transferId, userId, amount, reason, compensatedAt` |

**`user.registered`** fires only for browser sign-ups carrying `?ref=`; `POST /users/register` does not emit it, because its response already returns `userId`. `partnerRefCode` is the same value that `GET /users/list` returns as `referralCode` for that user, so the two can be compared directly.

A user who signs up with the invite code of one of your users (the code in that user's Friends screen) also becomes your user and fires `user.registered`, provided you have enabled that user's invite link. With the link disabled, the sign-up is registered without a referral and no `user.registered` is sent. In that case `partnerRefCode` is still the **top-level referral code** — the one the inviter signed up with, inherited unchanged however many levels deep the chain goes — and the direct inviter is reported separately:

- `inviteCode` — this user's own invite code, issued by Pay3 at sign-up. It is the code their invite link carries.
- `invitedByUserId` / `invitedByInviteCode` — the user who invited them, and that user's invite code. Both are `null` for users who signed up with a referral code directly.
- `inviteEnabled` — whether you have enabled this user's invite link (`PUT /users/{userId}/invite`, see [Users](users.md)). Always `false` at sign-up.

```json
{ "userId": "<B>", "email": "b@example.com", "name": null, "partnerRefCode": "J01", "registeredAt": "...",
  "inviteCode": "K7M2Q9XA", "invitedByUserId": "<A>", "invitedByInviteCode": "P4HZ8N2C", "inviteEnabled": false }
```

**`user.kyc.updated`** covers two stages — first-line identity verification (`identity`) and the card issuer's own review (`card_issuer`) — and is sent whenever either changes. `stage` is the stage that changed and `stageStatus` its new status (`approved`, `rejected`, `pending`). `stageReason` says why, using the same values as `kyc.identity.reason` / `kyc.cardIssuer.reason` in [Users](users.md), or `null`. `kycStatus` is the overall status, where `approved` means charge instructions and card issuance will pass (same rules as [Users](users.md)). When only the first stage is approved, `kycStatus` is still `pending`, so wait for the event where `kycStatus` becomes `approved`. `name` is the verified legal name (first and last name) and is set only when `kycStatus` is `approved`; otherwise it is `null`. For users who sign up by email, `user.registered` carries `name: null` because the name is only known after identity verification.

```json
{ "userId": "<uuid>", "kycStatus": "pending",  "stage": "identity",    "stageStatus": "approved", "name": null,         "updatedAt": "..." }
{ "userId": "<uuid>", "kycStatus": "approved", "stage": "card_issuer", "stageStatus": "approved", "name": "Taro Yamada", "updatedAt": "..." }
```

**`card.activated`** applies to physical cards only, so `cardType` is always `physical`. It fires on successful activation and not on re-activation. Virtual cards are usable as soon as they are issued and emit `card.issued` only.

### card.closed — SANDBOX only for now

**Available in SANDBOX. Production release to follow (date will be announced).** The event is not sent in production yet.

**`card.closed`** is sent once per card when it can no longer be used. `status` is the same value that `cards[].status` returns for that card in `GET /users/{userId}` and `POST /card/fetch_cards`:

| `status` | Meaning |
|---|---|
| `cancelled` | The card stopped working before its expiry date — cancelled by the user, by support, or by the card issuer |
| `expired` | The card reached its expiry date |

A card deleted through Pay3 is reported immediately. A change made on the card platform's side is reported as soon as Pay3 is notified, and in any case within 24 hours through the daily sync. `closedAt` is when Pay3 first learned the card was unusable. The card's expiry date itself is never returned. If you miss the event, `POST /card/fetch_cards` with `cardId` returns the card's final state even after it has left the default list. If you subscribe to selected events only, add `card.closed` under Developer → Webhooks in the console; it is included automatically when all events are selected.

```json
{ "userId": "<uuid>", "cardId": "<uuid>", "cardType": "physical", "status": "expired", "closedAt": "2031-10-31T18:30:12.000Z" }
```

**`pool.deposit.credited`** is not tied to a user, so there is no `data.userId`. `referenceId` is `<chain>:<transactionHash>`, the same value as `referenceId` on the `deposit` row in `GET /pool/ledger` ([Partner Pool](pool.md)). `available` is the pool balance immediately after the credit.

**`pool.deposit.held`** is sent when a deposit to your pool deposit address arrives but is not credited. The funds are not lost: the deposit is recorded on Pay3's side and followed up by Pay3. Like `pool.deposit.credited`, it has no `data.userId`. `reason` is one of:

| `reason` | Meaning |
|---|---|
| `deposit_under_review` | The deposit is under the provider's compliance review. If the review clears it, it is credited and `pool.deposit.credited` follows for the same `transactionHash`. If it does not, no further event is sent and Pay3 contacts you about the return of the funds. Sent once per deposit |
| `deposit_below_minimum` | The amount is below the minimum deposit of 50.00 |
| `deposit_unsupported_currency` | The currency is not the one returned by `GET /pool/deposit_address` |
| `deposit_pool_not_provisioned` | The pool is not open yet |
| `deposit_sweep_failed` | The deposit could not be moved into the pool balance |
| `deposit_credit_failed` | The deposit could not be recorded on the pool ledger |

```json
{ "transactionHash": "<txHash>", "chain": "TRX", "reason": "deposit_under_review" }
```

## Test delivery and redelivery

- **Send test** under Developer → Webhooks delivers a single `ping` event. Its arrival is visible in the delivery log on the same screen.
- Failed deliveries are retried automatically every 5 minutes, up to the retry limit above. For a manual redelivery, contact Pay3 with the delivery `id` from the log.

The machine-readable API reference is `openapi.yaml`.
