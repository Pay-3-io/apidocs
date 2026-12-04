# Users

Read the KYC completion state, card issuance status and on-chain deposits of the users attributed to your client.

All requests require `Authorization: Bearer <accessToken>`.

| Environment | Base URL |
|---|---|
| Sandbox | `https://api-staging.pay-3.io/functions/v1/external-service` |
| Production | `https://api.pay-3.io/functions/v1/external-service` |

The base URL includes the trailing `/external-service`; the paths below sit directly under it (for example `GET {BASE_URL}/users/{userId}`).

## Scope

| Scope | Covers |
|---|---|
| `users:status` | `GET /users/list` and `GET /users/{userId}` (`users:read` satisfies it automatically) |
| `users:deposits` | `GET /users/deposits` (returns email and name, so the status-only scope is not enough; `users:read` and `users:write` satisfy it automatically; clients with no scopes configured do not) |
| `users:invite` | `PUT /users/{userId}/invite` (`users:write` satisfies it automatically) |

## Visibility

You see only the users attributed to your client. A user is attributed when either of the following holds:

1. They signed up through a link carrying one of your referral codes (the same users the `user.registered` webhook reports). Attribution is fixed at sign-up and does not change if the code is later disabled or deleted.
2. They signed up through the invite link of a user in (1), at any depth. They inherit that user's referral code unchanged, and are part of the same set with no extra step.
3. You created them with `POST /users/register`.

This set is **identical** across `GET /users/list`, `GET /users/deposits`, `GET /users/{userId}` and `POST /pool/transfer` ([Partner Pool](pool.md)): a user that appears in the list can always be looked up and can always be sent a top-up instruction (other conditions, such as KYC, still apply).

User ids that are not attributed to you, belong to another partner, or do not exist all return **`404`**. `403` is never used here, so the response does not disclose whether a user id exists.

## GET /users/list

Lists the users attributed to your client.

```bash
curl -s "$BASE_URL/users/list?limit=50&offset=0" \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

- 200:
  ```json
  {
    "data": [
      {
        "userId": "5c3ff529-0000-4000-8000-000000000000",
        "registeredAt": "2026-09-14T10:11:12.000Z",
        "referralCode": "PARTNER-A",
        "kycStatus": "approved",
        "kyc": { "identity": { "status": "approved" }, "cardIssuer": { "status": "approved" } },
        "cardStatus": "issued",
        "inviteCode": "K7M2Q9XA",
        "invitedByUserId": null,
        "invitedByInviteCode": null,
        "inviteEnabled": false
      }
    ],
    "paging": { "limit": 50, "offset": 0, "total": 1 }
  }
  ```
- With no matching users the response is `{"data": [], "paging": {"limit":50,"offset":0,"total":0}}`. An empty result is not a `404`.
- 400: invalid `limit` / `offset` / `referralCode` / `kycStatus`, or an unaccepted parameter name.
- 403: missing scope.

| Field | Meaning |
|---|---|
| `userId` | Pay3 user id (currently a UUID) |
| `registeredAt` | Registration timestamp (ISO 8601, UTC) |
| `referralCode` | The referral code fixed at sign-up. `null` for users created through `POST /users/register` without one |
| `kycStatus` | Overall status. Same vocabulary and same evaluation as `GET /users/{userId}` (see [kycStatus and kyc](#kycstatus-and-kyc)) |
| `kyc` | Per-stage status `{ identity: { status }, cardIssuer: { status } }` (same as above) |
| `cardStatus` | Summary of card issuance: `issued` (at least one card that has not been cancelled or expired), `closed` (cards were issued, but none of them can be used any more — *SANDBOX only for now; in production such users are reported as `not_issued` or `issued`*) or `not_issued` |
| `inviteCode` | The user's own invite code, issued by Pay3 at sign-up (the code their invite link carries) |
| `invitedByUserId` | The user who invited them. `null` for users who signed up with a referral code directly, or were created through `POST /users/register` |
| `invitedByInviteCode` | The invite code of the user who invited them (the code they signed up with). Same value as in the [`user.registered`](webhooks.md) webhook. `null` whenever `invitedByUserId` is `null` |
| `inviteEnabled` | Whether you have enabled this user's invite link (see [PUT /users/{userId}/invite](#put-usersuseridinvite)). `false` for users created through `POST /users/register` |

`cardStatus` is a summary flag taken from Pay3's own records. The list performs no per-user card lookup, so a slow or unavailable card platform never blocks it. Card count, form factor and states such as `frozen` come from `cards` in `GET /users/{userId}`.

### Paging

| Parameter | Default | Range | On an invalid value |
|---|---|---|---|
| `limit` | `50` | decimal integer, 1–200 | `400` — values are never silently clamped |
| `offset` | `0` | decimal integer, 0 or greater | `400`. An `offset` past the total returns a `200` empty page (`"data": []`, `total` unchanged) |

- Ordering is fixed: newest `registeredAt` first, ties broken by `userId`. Because the order is fixed, advancing `offset` neither skips nor repeats rows.
- `paging.total` is the number of users attributed to you that match the filters below, before `limit` is applied.
- `limit`, `offset`, `referralCode` and `kycStatus` are **the only accepted parameters**, and names are case-sensitive. Any other name (including a misspelling such as `?userid=`) returns `400`, with the accepted names listed in the body; an unrecognised filter is never silently dropped and returned as an unfiltered `200` (see [Query parameters](pool.md#query-parameters)).
- Sort options and CSV export are not currently offered.

### Filters

Both filters are optional and can be combined (a user must match both). An empty value (`?kycStatus=`) means no filter.

| Parameter | Matches | On an invalid value |
|---|---|---|
| `referralCode` | Users who signed up with this code. Case-insensitive exact match; wildcards carry no meaning. A deleted code still matches the users attributed to it | `400` when the value is not 3–64 characters of `A-Z`, `a-z`, `0-9`, `-` and `_`. A well-formed code that is not one of yours returns a `200` empty page |
| `kycStatus` | Users whose `kycStatus` field has this value: `not_submitted`, `pending`, `approved` or `rejected` | `400`, with the accepted values listed in the body |

```bash
curl -s "$BASE_URL/users/list?referralCode=PARTNER-A&kycStatus=approved" \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Users created through `POST /users/register` without a referral code never match a `referralCode` filter. Per-code totals are available from [`GET /referral-codes/stats`](referral-codes.md#get-referral-codesstats).

### Reading every page

Advance `offset` by `limit` until you reach `paging.total`. `/pool/ledger` and `/pool/transfers` use the same `paging` shape, so the same loop works there.

```bash
LIMIT=200
OFFSET=0
while : ; do
  PAGE=$(curl -s "$BASE_URL/users/list?limit=$LIMIT&offset=$OFFSET" \
    -H "Authorization: Bearer $ACCESS_TOKEN")
  echo "$PAGE" | jq -c '.data[]'
  TOTAL=$(echo "$PAGE" | jq '.paging.total')
  OFFSET=$((OFFSET + LIMIT))
  [ "$OFFSET" -ge "$TOTAL" ] && break
done
```

- The termination condition is **`offset >= paging.total`**. Looping until `data` comes back empty also works, since an `offset` past the total returns a `200` empty page rather than a `404`.
- If new users register while you are paging, the newest-first order shifts later pages by one row each. When an exact single pass matters, use incremental sync instead: read from the first page until you reach the last user you already have.

## GET /users/deposits

Lists the on-chain deposits made by the users attributed to your client (the same set as [`GET /users/list`](#get-userslist)), newest first.

```bash
curl -s "$BASE_URL/users/deposits?limit=50&offset=0" \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

- 200:
  ```json
  {
    "items": [
      {
        "id": "8a1f0c52-0000-4000-8000-000000000000",
        "userId": "5c3ff529-0000-4000-8000-000000000000",
        "email": "user@example.com",
        "name": "TARO YAMADA",
        "referralCode": "PARTNER-A",
        "amount": "60.000000",
        "fee": "0",
        "currency": "USDT",
        "chain": "TRON",
        "transactionHash": "0x3b6f...",
        "status": "Success",
        "depositedAt": "2026-11-08T03:50:36.236Z",
        "exchangeRate": "0.998573",
        "usdAmount": "59.91",
        "depositFeeRate": "0.01",
        "depositFee": "0.59",
        "creditedAmount": "59.32",
        "creditedAt": "2026-11-08T03:50:41.000Z"
      }
    ],
    "total": 1,
    "limit": 50,
    "offset": 0
  }
  ```
  Unlike `GET /users/list`, the page is returned as `items` with `total` / `limit` / `offset` at the top level (no `paging` object).
- With no matching deposits the response is `{"items": [], "total": 0, "limit": 50, "offset": 0}`. An empty result is not a `404`.
- 400: invalid `limit` / `offset` / `from` / `to` / `referralCode` / `userId`, `from` later than `to`, or an unaccepted parameter name. Body: `{ "message": ..., "code": 400 }`.
- 403: `Insufficient scope: users:deposits required`. Clients holding `users:read` or `users:write` satisfy it automatically; `users:status` alone is not enough because this endpoint returns email and name, and clients with no scopes configured do not pass.

| Field | Meaning |
|---|---|
| `id` | Pay3's id for the deposit record |
| `userId` | The user the deposit belongs to (same value as in `GET /users/list`) |
| `email` | The user's email address, or `null` |
| `name` | First name and last name joined with a space, or `null` when neither is set |
| `referralCode` | The user's referral code, same value as `referralCode` in `GET /users/list`. `null` for users created through `POST /users/register` without one |
| `amount` | On-chain amount received, before any fee, as a string (not rounded or reformatted) |
| `fee` | The network-side fee reported by the card platform (normally `0`), as a string (not rounded or reformatted), or `null`. The partner deposit fee is `depositFee` |
| `currency` | Token, e.g. `USDT`, `USDC` |
| `chain` | Network, e.g. `TRON`, `ETH` |
| `transactionHash` | On-chain transaction hash, or `null` when not recorded |
| `status` | Deposit status as recorded by the card platform (e.g. `Success` once credited). Deposits still in progress are included with their current status |
| `depositedAt` | When the deposit was recorded (ISO 8601, UTC). `null` if the record carries no readable time |
| `exchangeRate` | Rate used to convert the token into USD, as a string (not rounded, e.g. `"0.998573"`) |
| `usdAmount` | USD value of the deposit after conversion, as a string with 2 decimals (e.g. `"1000.57"`) |
| `depositFeeRate` | Partner deposit fee rate that applied, as a decimal fraction string (`"0.01"` is 1%; `"0"` when no fee applied) |
| `depositFee` | Partner deposit fee taken from this deposit in USD, as a string with 2 decimals (`"0.00"` when no fee applied) |
| `creditedAmount` | Amount added to the user's card balance in USD, as a string with 2 decimals: `usdAmount − depositFee` |
| `creditedAt` | When the amount was credited to the user's card balance (ISO 8601, UTC) |

- **Conversion and partner deposit fee.** `amount` and `fee` are the on-chain values as recorded for the transaction; the partner deposit fee (the rate set on your referral codes) is in `depositFee`, and `creditedAmount = usdAmount − depositFee` is what reached the user's card balance. `exchangeRate`, `usdAmount`, `depositFeeRate`, `depositFee`, `creditedAmount` and `creditedAt` are all `null` until crediting to the card balance is confirmed (deposits still in progress, or credited but not yet confirmed). When several deposits are credited in one go, `usdAmount` and `depositFee` are split across them in proportion to `amount`, and each sum matches the total that was converted and charged.
- The sender address, the deposit address and internal account identifiers are not returned.
- A deposit is listed only when it can be tied to exactly one user. Deposits to an account that is shared by more than one user record are left out rather than attributed to a possibly wrong user.

### Parameters

All parameters are optional and can be combined. An empty value (`?from=`) means no filter.

| Parameter | Matches | On an invalid value |
|---|---|---|
| `limit` | Page size, default `50`, decimal integer 1–200 | `400` — never silently clamped |
| `offset` | Rows to skip, default `0` | `400` for a negative or non-integer value. An `offset` past the total returns a `200` empty page |
| `from` / `to` | `depositedAt` within the range, **both ends inclusive**. ISO 8601 date (`2026-11-08`, UTC) or datetime (`2026-11-08T00:00:00Z`, `2026-11-08T09:00:00+09:00`). A date-only `to` covers the whole day, so a single day is `?from=2026-11-08&to=2026-11-08`. Deposits without a readable `depositedAt` are excluded whenever `from` or `to` is set | `400` for a malformed or non-existent date, or when `from` is later than `to` |
| `referralCode` | Deposits by users attributed to this code (same matching as `GET /users/list?referralCode=`: case-insensitive exact match) | `400` when not 3–64 characters of `A-Z`, `a-z`, `0-9`, `-`, `_`. A well-formed code that is not yours returns a `200` empty page |
| `userId` | Deposits by one user | `400` when not a uuid. A uuid that is not attributed to you returns a `200` empty page |

- Ordering is fixed: newest `depositedAt` first, ties broken by `id`; records without a `depositedAt` come last.
- `total` is the number of deposits matching the filters, before `limit` is applied. Read every page the same way as [`GET /users/list`](#reading-every-page), advancing `offset` until it reaches `total`.
- `limit`, `offset`, `from`, `to`, `referralCode` and `userId` are **the only accepted parameters** (case-sensitive); any other name returns `400`.

## GET /users/{userId}

`userId` is the Pay3 user id delivered by the `user.registered` webhook ([Webhooks](webhooks.md)); it is currently a UUID.

```bash
curl -s "$BASE_URL/users/$USER_ID" \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

- `includeClosed` (optional query parameter; *SANDBOX only for now*): `true` also lists cards that can no longer be used (see [cards](#cards)). `false` or omitted returns the default response. Any other value returns `400`.

- 200:
  ```json
  {
    "userId": "5c3ff529-0000-4000-8000-000000000000",
    "kycStatus": "approved",
    "kyc": { "identity": { "status": "approved" }, "cardIssuer": { "status": "approved" } },
    "cards": [
      { "cardType": "virtual", "status": "active", "program": "standard" },
      { "cardType": "physical", "status": "shipped", "program": "standard" }
    ],
    "inviteCode": "K7M2Q9XA",
    "invitedByUserId": null,
    "invitedByInviteCode": null,
    "inviteEnabled": false
  }
  ```
  - A user with no cards returns `"cards": []`, never `null`.
  - Card number, CVV, BIN, billing address, name and email are not included.
  - `inviteCode`, `invitedByUserId`, `invitedByInviteCode` and `inviteEnabled` mean the same as in [`GET /users/list`](#get-userslist).
- 400: `includeClosed` is not `true` or `false` (*SANDBOX only for now, with `includeClosed`*).
- 403: missing scope.
- 404: the user id is not attributed to you, or does not exist.
- 502: card issuance status could not be retrieved. This is distinct from "no cards" — retry rather than treating it as an empty list.

### kycStatus and kyc

Verification runs in **two stages**: a first-line identity check through Sumsub (`identity`), followed by the card issuer's own review (`cardIssuer`). Even after the first stage is approved, cards cannot be issued and top-up instructions cannot be accepted until the issuer's review completes.

- `kycStatus` — the overall status. `approved` means top-up instructions and card issuance will go through.
- `kyc.identity.status` — first-line identity check (Sumsub).
- `kyc.cardIssuer.status` — the card issuer's review.
- `kyc.identity.reason` / `kyc.cardIssuer.reason` — why the stage is in that status, or `null`. Returned by `GET /users/{userId}` only (not by `GET /users/list`). The statuses themselves are unchanged; the reason only adds detail.

  | `kyc.identity.reason` | Meaning |
  |---|---|
  | `resubmission_requested` | Documents were not accepted and the user was asked to submit them again. The status returns to `pending` when they do |
  | `rejected_final` | The identity check was rejected and resubmitting will not change it |
  | `manual_review` | Pay3 is reviewing this user by hand. Nothing to do on your side |
  | `review_reopened` | An approved user is being re-reviewed. The status stays `approved` and the user can keep using the service |

  | `kyc.cardIssuer.reason` | Meaning |
  |---|---|
  | `additional_information_required` | The card issuer asked for more information. Pay3 handles it; the status stays `pending` meanwhile |
  | `canceled` | The issuer's review was cancelled and Pay3 will submit it again |
  | `rejected` | The issuer rejected the user |

  The `user.kyc.updated` webhook carries the same value as `stageReason` for the stage it reports.

```json
{
  "kycStatus": "pending",
  "kyc": {
    "identity":   { "status": "approved" },
    "cardIssuer": { "status": "pending" }
  }
}
```

| `kyc.identity.status` | Meaning |
|---|---|
| `not_submitted` | The identity check has not been attempted (the state right after registration) |
| `pending` | Documents submitted, review in progress |
| `approved` | The identity check passed. **Cards still cannot be issued**; the issuer's review starts automatically |
| `rejected` | Rejected. Re-submitting returns the stage to `pending` |

| `kyc.cardIssuer.status` | Meaning |
|---|---|
| `not_started` | The identity check has not finished, so the issuer's review has not begun |
| `pending` | The issuer's review is in progress. Its duration varies from minutes to considerably longer |
| `approved` | The issuer's review passed; cards can be issued and balances topped up |
| `rejected` | The issuer rejected the user |

The overall `kycStatus` is derived as follows.

| `identity` | `cardIssuer` | `kycStatus` |
|---|---|---|
| anything but `approved` | (any) | same value as `identity` |
| `approved` | `approved` | `approved` |
| `approved` | `rejected` | `rejected` |
| `approved` | anything else | `pending` |

`approved` is equivalent to "a top-up instruction will go through": it is the same condition `POST /pool/transfer` evaluates before returning `412` for incomplete KYC, so an `approved` user never receives a `412`. While only the first stage is approved, `kycStatus` stays `pending` and becomes `approved` when the issuer's review passes. That transition is reported by the [`user.kyc.updated`](webhooks.md) webhook, whose `stage` field names the stage that changed.

### cards

| cardType | status | Meaning |
|---|---|---|
| `virtual` | `active` | Issued and immediately usable |
| `virtual` | `issued` | Issuance in progress; not yet usable |
| `physical` | `issued` | Issuance complete, preparing for shipment |
| `physical` | `shipped` | Shipped; unusable until it reaches the cardholder |
| `physical` | `activated` | Activated and usable |
| either | `frozen` | Temporarily suspended, by the user or by support |
| either | `cancelled` | *SANDBOX only for now.* No longer usable: stopped working before its expiry date — cancelled by the user, by support or by the card issuer. Listed only with `includeClosed=true` |
| either | `expired` | *SANDBOX only for now.* No longer usable: reached its expiry date. Listed only with `includeClosed=true` |

- `frozen` takes precedence over the form-factor state: an activated physical card that is locked also reports `frozen`.
- Cards that can no longer be used (`cancelled`, `expired`) are not listed by default. *SANDBOX only for now:* with `includeClosed=true` they are appended after the usable cards as `{ cardType, status, closedAt }`, and every usable card also carries `closedAt: null`. `closedAt` is when Pay3 first learned the card was unusable (ISO 8601, or `null` if that is not known). The card's expiry date itself is never returned. The change is also sent as the [`card.closed`](webhooks.md) webhook.
- Each card carries `program`, the [card program](endpoints.md#card-programs) it belongs to. This list reads the `standard` program only. For the full list across programs, use `POST /card/fetch_cards`.

## PUT /users/{userId}/invite

Enables or disables a user's invite link. While disabled (the default for every user), the user's Friends screen shows only "The program hasn't started yet. Please ask the person who invited you for details." Once enabled, it shows their invite link and QR code. Pay3 applies no other condition (KYC or otherwise) — whether to enable is your decision.

People who sign up through that link become your users and inherit the inviter's referral code; the direct inviter is recorded as `invitedByUserId` (see [`user.registered`](webhooks.md)). While a user's invite link is disabled, their invite code is treated as invalid: anyone who signs up with it is registered without a referral and does not become your user. Disabling does not change users who have already signed up; they keep their attribution.

```bash
curl -s -X PUT "$BASE_URL/users/$USER_ID/invite" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'
```

- Body: `{"enabled": true}` or `{"enabled": false}`. `enabled` is the only accepted key.
- 200:
  ```json
  { "userId": "5c3ff529-0000-4000-8000-000000000000", "inviteCode": "K7M2Q9XA", "invitedByUserId": null, "invitedByInviteCode": null, "inviteEnabled": true }
  ```
  Repeating the same value also returns `200` (the request is idempotent, so no `Idempotency-Key` is needed).
- 400: `enabled must be a boolean` — `enabled` is missing or not a boolean, or the body has other keys.
- 403: `Insufficient scope: users:invite required`. Clients holding `users:write` satisfy it automatically; clients with no scopes configured do not.
- 404: the user id is not attributed to you, or does not exist.
- 409: `invite_not_available: this user was created without a referral code` — users created through `POST /users/register` without a referral code have no referral code to pass on, so their invite cannot be enabled.

The current state is also returned as `inviteEnabled` by `GET /users/list` and `GET /users/{userId}`. Changing it does not emit a webhook.

## The separate `GET /users?id=`

`GET /users?id=<uuid>` is a different, pre-existing endpoint with a different response shape ([Endpoints](endpoints.md)). For partner integrations, use `GET /users/{userId}`.

---
The machine-readable specification is [openapi.yaml](openapi.yaml).
