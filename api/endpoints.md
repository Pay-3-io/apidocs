# Endpoints

Every data-plane endpoint of the Pay3 External API.

All requests require `Authorization: Bearer <accessToken>`. Successful responses of `/users/register`, `/kyc/*` and `/card/*` have the shape `{ message, data, code }` with `code: 0` (`GET /card/catalog`, `/users/list`, `/users/deposits`, `/users/{userId}`, `/pool/*` and `/referral-codes*` return their own shapes, documented with each endpoint); errors return `{ message, code }` with the matching HTTP status.

Every endpoint can also return `429 { "message": "Rate limit exceeded", "code": 429 }` when your client exceeds its request rate; that response carries `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Window` and `Retry-After` headers. `403 { "message": "Client is not active", "code": 403 }` means the client has been suspended.

| Environment | Base URL |
|---|---|
| Sandbox | `https://api-staging.pay-3.io/functions/v1/external-service` |
| Production | `https://api.pay-3.io/functions/v1/external-service` |

The base URL includes the trailing `/external-service`. Every path below sits directly under it.

## Users

### POST /users/register

Creates a user and attributes it to your client.

| Field | Required | Notes |
|---|---|---|
| `signup_type` | yes | `"EMAIL"` \| `"PHONE"` \| `"TELEGRAM"` |
| `signup_type_id` | yes | The identifier matching `signup_type`: an email address, a phone number, or a Telegram id |
| `first_name` | yes | |
| `last_name` | no | |
| `email`, `phone_number`, `telegram_id` | no | |
| `referral_code` | no | See [Referral Codes](referral-codes.md) |

```json
{ "signup_type": "EMAIL", "signup_type_id": "taro@example.com", "email": "taro@example.com", "first_name": "Taro" }
```

- 200: `{ data: { userId, first_name, last_name, card_issued, referralCode }, code: 0 }` — `referralCode` is the code the user is attributed to, or `null`.
- **Idempotent, no `Idempotency-Key` needed.** Re-sending the same `(signup_type, signup_type_id)` returns `200` with the **same `userId`**; no duplicate person is created. This holds for `EMAIL`, `PHONE` and `TELEGRAM` alike, and users who signed up through a `?ref=` link resolve into the same set ([Users](users.md)).
- Identity matching is a **byte-for-byte** comparison of `signup_type_id`. No normalisation is applied, so send EMAIL in lower case and PHONE in E.164.
- 400: the request is malformed and **no user is created**. Input errors are never reported as `500`.

  | Cause | Body |
  |---|---|
  | Body is not parseable JSON (empty body, trailing comma, missing brace) | `{ "message": "Invalid JSON body", "code": 400 }` |
  | `signup_type` is not `EMAIL` / `PHONE` / `TELEGRAM` | `{ "message": "Unsupported signup_type", "code": 400 }` |
  | `signup_type_id` missing or empty | `{ "message": "User data missing", "code": 400 }` |
  | `referral_code` not issued by your client, or disabled | `{ "message": "referral_code is unknown or disabled", "code": 400 }` |
  | `referral_code` malformed (not 3–64 letters, digits, hyphen or underscore) | `{ "message": "Invalid referral_code", "code": 400 }` |

- 502: Pay3's user service could not be reached (`{ "message": "auth-service request failed: …", "code": 502 }`). No user is created; retry as-is.
- 409: the `signup_type_id` already belongs to a user **outside your client** (`{ "message": "This signup_type_id is already registered outside your account", "code": 409 }`). The body carries `message` and `code` only — no `userId`, no name. Retrying does not change the outcome.

### GET /users?id=&lt;userId&gt;

Returns user information, scoped to your own tenant.

- 200: `{ data: { id, first_name, last_name, email, phone_number, telegram_id, client_id, created_at, updated_at, signup_type_id, signup_type, card_issued, kyc_verified }, code: 0 }` — exactly these 13 fields; no internal identifiers are included.

For partner user status use `GET /users/{userId}` instead ([Users](users.md)).

## KYC

### POST /kyc/access-token

Issues a Sumsub access token so you can run the identity verification flow in your own UI.

- body: `{ userId }`
- 200: `{ data: { accessToken, userId }, code: 0 }`

### POST /kyc/submit

Call this after identity verification completes to start account and card-platform setup. **Idempotent** — an [Idempotency-Key](idempotency.md) is recommended.

- headers: `Idempotency-Key: <unique>`
- body: `{ userId, applicantId }`
- 200: `{ data: { applicantId }, code: 0 }`

Setup runs asynchronously; this call only starts it.

## Card

### POST /card/application/start

Starts the card application.

- body: `{ userId }`

### POST /card/application

Returns the state of the card application.

- body: `{ userId }`

### POST /card/quote

Prices an issuance before you commit to it. **No funds move** — the call is purely informational.

- body: `{ userId, type?, bin?, country? }`
  - `type` (default `"physical"`): `"virtual"` \| `"physical"`. Always pass it explicitly to quote a virtual card.
  - `bin` (optional): see [Card BINs](#card-bins). Omitted, the first BIN that supports the requested form factor is used.
  - `country` (optional): destination. **Required for `physical`** to get a shipping fee — without it `shipping` and `total` come back `null` and issuance is refused.
- 200: `{ data: { bin, form_factor, country, currency, price, shipping, total }, code: 0 }`
  - `price` is the issuance fee. `shipping` is the delivery fee, charged **on top of** `price` and paid in full by the cardholder.
  - `total` (= `price` + `shipping`) is the amount actually charged at issuance. **Fund the user's balance for `total`, not `price`.**
  - `price`, `shipping` and `total` are **fixed 2-decimal strings** (`"5.00"`), like every other money field.
  - `shipping` is `null` for virtual cards, when `country` is omitted, and when the carrier fee cannot be retrieved. **`null` means "not available", not "free"** — `total` is then `null` too, and `issue_card` returns 400 (`Shipping quote unavailable, please retry`).
  - The quote is held for **48 hours**; issuing within that window charges exactly the quoted `total`. After that the fee is re-quoted at issuance.

```json
{ "bin": "45492418", "form_factor": "virtual", "country": null, "currency": "USD", "price": "5.00", "shipping": null, "total": "5.00" }
```

```json
{ "bin": "45492418", "form_factor": "physical", "country": "JP", "currency": "USD", "price": "100.00", "shipping": "12.00", "total": "112.00" }
```

> Changed 2026-09-22: `estimated_shipping` (a non-charged indication) was replaced by `shipping` (the fee actually charged). Physical shipping is now billed separately from the issuance fee.

- 400: unsupported `bin` / `type` combination (`{ "message": "Unsupported card bin/form factor: <bin>/<form factor>", "code": 400 }`).

### GET /card/catalog

Lists the cards your users can be issued, with the price that applies when no other price is set. Scope: `card:read`.

- query: none (any parameter returns 400)
- 200: `{ data: [{ bin, type, name, defaultPrice }] }`
  - One entry per BIN and `type` (`"virtual"` \| `"physical"`) that is enabled in the [card BIN catalog](#card-bins) and available to your client.
  - `defaultPrice` is the issuance price for a user without a price of their own — for example a user whose [referral code](referral-codes.md) has no `cardPrices` for that card. It is a **fixed 2-decimal string**, like `price` in `/card/quote`.
  - Costs are never returned.

```json
{ "data": [
  { "bin": "45492418", "type": "virtual", "name": "Pay3 Card", "defaultPrice": "5.00" }
] }
```

Per-user restrictions set by Pay3 can still narrow what an individual user can be issued; `/card/quote` returns the exact amount for a given user.

### POST /card/issue_card

Issues a card. **Idempotent** — an [Idempotency-Key](idempotency.md) is strongly recommended. KYC must be complete.

- headers: `Idempotency-Key: <unique>`
- body: `{ userId, type, amount?, bin? }`
  - `type`: `"virtual"` \| `"physical"`
  - `amount` (default 0): top-up loaded onto the user balance at issuance. **This is not the issuance price** — pricing is managed by Pay3.
  - `bin` (optional): omitted, the first BIN that supports the form factor is used (`537100` for virtual in sandbox).
- 200: `{ data: { id, cardType, status, last4 }, code: 0 }`
  - `id`: card ID, the same value as `cardId` in the `card.issued` webhook ([Webhooks](webhooks.md)).
  - `cardType`: `"virtual"` \| `"physical"`; `status`: `"active"` \| `"issued"` \| `"shipped"` \| `"activated"` \| `"frozen"`.
  - `last4`: last four digits of the card number. **PAN, CVV, expiry, billing address and email are never returned.**
  - These four fields are the entire response; the card platform's raw payload is not passed through.
- 400: `bin` unknown, disabled, or not allowed for that form factor. **A user balance below the issuance price also returns this 400** — see below.
- 402: the balance ran out mid-issuance — see below.
- 403: **two distinct cases; branch on `message`** (both carry `code: 403`).

  | message | Meaning | What to do |
  |---|---|---|
  | `This card is not available for your account` | The `bin` is not permitted for this account | Retry with a permitted `bin` |
  | `Card limit reached for your account` / `Card limit reached for this card type` | The **card count limit** has been reached | Review the user's existing cards; contact Pay3 if the limit needs raising |

  The default limit is 1 virtual and 1 physical card per user, but it is a configurable safety limit that may differ per client. **Do not hard-code the count — branch on the 403 `message`.** Changing the `bin` does not clear a limit error.
- 409: issuance finished without producing a card (`{ "message": "Card issuance did not complete: no card was created. ...", "code": 409 }`). Almost always this means the account and card-platform setup has not finished yet: `kyc/submit` starts that setup asynchronously, so calling issuance too early lands in this window. **No card is created and no `card.issued` webhook is sent.** Confirm setup has completed (`GET /users/{userId}` → `kycStatus` / `cards`, or the `user.kyc.updated` webhook) and retry with a **new `Idempotency-Key`**.

#### Insufficient balance: 400 and 402 are two different cases

Neither leaves a card behind, but they stop at different points. Branch on `status` (and `code`).

| Status | Meaning | What happened | Body |
|---|---|---|---|
| **400** | Balance below the issuance price (pre-flight rejection) | Refused **before** issuance started. **No card was created** | `{ "message": "Not enough balance to issue card", "code": 400 }` |
| **402** | Collection failed mid-issuance | The card was created, the price could not be collected, and Pay3 voided that card. `card_issued` stays false | `{ "message": "Not enough balance to issue card. The issuance was rolled back and no card was created.", "code": 402 }` |

- The remedy is the same in both cases: top up, then retry with a **new `Idempotency-Key`**. Re-sending the same key replays the first response ([Idempotency](idempotency.md)).
- **Do not hard-code the required amount — branch on `status` / `code`.** The amount deducted at issuance is Pay3-side configuration and differs between sandbox and production. Checking only `if (status === 402)` misses the most common insufficient-balance case, which is **400**.

### Card BINs

Accepted `bin` values come from the Pay3 card BIN catalog, which is fail-closed: a value outside the catalog is rejected for both issuance and quoting. Sandbox values:

| BIN | Brand / name | Form factor |
|---|---|---|
| `537100` | Mastercard / Virtual Card | virtual (default when `bin` is omitted) |
| `45492418` | Visa / Pay3 Card | virtual, physical |
| `49387519` | Visa / White Card | physical |

Which of these a given client can issue is set per client; `GET /card/catalog` returns exactly the BIN / type pairs available to you, and a BIN outside that set returns 403 `This card is not available for your account`. Each BIN supports specific form factors, so a `bin` / `type` combination the catalog does not allow returns 400 (never 500). Production values are provided separately.

### POST /card/issuance_events

Returns issuance progress events, for driving a loading or status UI.

- body: `{ userId, applicationId?, since? }` (`since` is an ISO timestamp)
- 200: `{ data: { events: [{ phase, meta, created_at, application_id }] }, code: 0 }`
- `phase`: `validating → provider_call → db_committed → card_fetched → funds_settled → shipping_requested → done`, or `failed`.

### POST /card/fetch_cards

Lists a user's cards.

- body: `{ userId }`
- 200: `{ data: [{ id, cardType, status, last4, currency, balance }], code: 0 }`
  - `balance` is a **fixed 2-decimal string** (`"2.60"`). When it cannot be retrieved it is `null` — never rounded to `"0.00"`, so a zero balance stays distinguishable from a missing one.
  - `currency` is an ISO currency code (for example `"USD"`); `last4` is the last four digits of the card number.
  - These six fields are the entire response. Card-platform internal identifiers, billing address, email, price lists and feature flags are not included.
  - Card type, status and last four digits are also available per user from `cards` in `GET /users/{userId}` ([Users](users.md)).

#### Cancelled and expired cards — SANDBOX only for now

**Available in SANDBOX. Production release to follow (date will be announced).** Until then, in production the request body is `{ userId }`, the fields below are not accepted, and the response is as described above.

Two optional body fields will let you read cards that can no longer be used: `{ userId, includeClosed?, cardId? }`.

- `includeClosed` (optional boolean): `true` appends the user's cards that can no longer be used (cancelled or expired) after the usable ones.
- `cardId` (optional string): returns only that card, **including a card that can no longer be used** (no `includeClosed` needed). An unknown `cardId` returns `200` with `data: []`. Use it to confirm a card's final state after a missed [`card.closed`](webhooks.md) webhook.
- A value of the wrong type (for example `"includeClosed": "yes"`, `"cardId": 123` or `"cardId": ""`) returns `400`.
- **Without `includeClosed: true` or `cardId` the response is unchanged**: only usable cards are listed, with the six fields above.
- With either of them, every card also carries `closedAt`: `null` for a usable card, otherwise when Pay3 first learned the card was unusable (ISO 8601, or `null` if that is not known). A card that can no longer be used has `status` `cancelled` (stopped working before its expiry date — cancelled by the user, by support or by the card issuer) or `expired` (reached its expiry date) and `last4` / `currency` / `balance` set to `null`. The card's expiry date itself is never returned.

```json
{ "message": "Cards fetched successfully", "data": [
  { "id": "cee34fdd-51cc-49bd-b71a-d6bc0653bb34", "cardType": "virtual", "status": "active", "last4": "9924", "currency": "USD", "balance": "2.60", "closedAt": null },
  { "id": "5b1e0c7a-8d2f-4f61-9a3e-7c4d2b9e1f08", "cardType": "physical", "status": "cancelled", "last4": null, "currency": null, "balance": null, "closedAt": "2026-11-20T03:14:15.000Z" }
], "code": 0 }
```

### POST /card/fetch_card_details

- body: `{ userId, cardId }`
- **Card number, CVV and expiry never cross the partner boundary.** This surface requires a two-factor step-up credential, which tokens issued through the partner OAuth flow do not carry, so partner integrations receive **`401`** here. On `200`, `data` is empty.
- For card type, status and last four digits use `POST /card/fetch_cards` or `GET /users/{userId}`.

### POST /card/fetch_deposit_address

Returns a crypto deposit address.

- body: `{ userId, token, network }`
- Accepted token and network combinations are listed in [openapi.yaml](openapi.yaml).

### POST /card/set_card_pin

Sets the ATM PIN.

- body: `{ userId, cardId, pin }`

### POST /card/lock_card and POST /card/unlock_card

Locks or unlocks a card.

- body: `{ userId, cardId }`

### POST /card/fetch_transactions

Returns the user's card transaction history, newest first.

- body: `{ userId, page, limit }`
- 200: `{ message, transactions: [Transaction], code: 0 }`

Transaction:

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `kind` | `"deposit"` \| `"spend"` \| `"fee"` \| `"reward"` \| `"issuance"` | |
| `status` | `"completed"` \| `"pending"` \| `"declined"` | |
| `title_key` | string | `deposit`, `reward_deposit`, `card_issuance_fee`, `card_shipping_fee`, `card_issuance_points`, `fee` or `merchant` |
| `title_fallback` | string | Present for `merchant`, `fee` and `card_issuance_points` rows: the merchant name or a label |
| `subtitle` | string | Present when the row has a card: `"** <last 4 digits>"` |
| `amount` | number | Signed from the user's point of view: deposits positive, refunds and reversals positive, purchases and fees negative. Includes the fees charged on the transaction |
| `currency` | string | For example `"USD"` |
| `occurredAt` | string | ISO 8601 timestamp |
| `merchant` | object \| null | For card payments: `{ name, city?, country?, mcc?, mccCategory?, state?, zipcode?, mid? }`; `null` otherwise |
| `cardId` | string \| null | |
| `feeBreakdown` | object | Present when a fee is attached: `{ base, fee }` (numbers; `amount` is their sum with the sign applied) |
| `rawType` | string | The card platform's transaction type, for example `Consumption`, `Refund`, `Reversal`, `TransferIn` |
| `countedInSpending` | boolean | Whether the row counts as a card purchase or a card fee in the user's spending figures |
| `category` / `categorySource` | string | Present on card purchases: the spending category |

## Partner Pool

Tops up user balances from a pool deposit: balance, transfer instructions and ledger. Optional, enabled per client by Pay3. → **[Partner Pool](pool.md)**

- `GET /pool/balance` / `GET /pool/deposit_address`
- `POST /pool/transfer` (`Idempotency-Key` required)
- `GET /pool/transfer/{transferId}` / `GET /pool/transfers` (`status` / `userId` / `from` / `to` / `limit` / `offset`)
- `GET /pool/ledger` (`type` / `from` / `to` / `limit` / `offset`)

The list endpoints (`/pool/transfers`, `/pool/ledger`, `/users/list`, `/users/deposits`, `GET /referral-codes`, `GET /referral-codes/stats`) accept **a fixed set of parameter names and reject anything else with 400**, so a misspelling never comes back as an unfiltered `200` (see [Query parameters](pool.md#query-parameters)).

`from` and `to` filter on `createdAt`. **A date-only value is interpreted in UTC and `to` covers the whole day**, so a single day is `?from=2026-09-15&to=2026-09-15` (see [Date boundaries](pool.md#date-boundaries)).

## Referral Codes

Register, enable, disable and delete referral codes, set their card prices and deposit fee rates, and attribute users to them. → **[Referral Codes](referral-codes.md)**

- `GET /referral-codes` / `POST /referral-codes`
- `PATCH /referral-codes/{code}` / `DELETE /referral-codes/{code}`
- `GET /referral-codes/stats` (`from` / `to`, same date boundaries as the pool endpoints) — sign-ups, KYC approvals and card issuances per code

`POST /users/register` accepts a `referral_code`.

## User Status

List your users, their on-chain deposits, and their KYC and card issuance status. → **[Users](users.md)**

- `GET /users/list` (scope `users:status`; accepts only `limit` 1–200, `offset`, `referralCode` and `kycStatus`)
- `GET /users/deposits` (scope `users:deposits`; on-chain deposits by your users, newest first; accepts only `limit` 1–200, `offset`, `from`, `to`, `referralCode` and `userId`. Returns `{ items, total, limit, offset }`. Fees collected by Pay3 are not included — `amount` / `fee` are the on-chain values as recorded)
- `GET /users/{userId}` (scope `users:status`; unattributed and non-existent ids both return 404)
- `PUT /users/{userId}/invite` (scope `users:invite`, satisfied by `users:write`; enables or disables the user's invite link)

The set of users returned by the list, accepted by the lookup, and accepted by `POST /pool/transfer` is **identical**.

`referralCode` from `GET /users/list` and `partnerRefCode` from the `user.registered` webhook are **the same value** — the referral code fixed at that user's sign-up. The two spellings are per-channel; the values match directly.

## Credentials, webhooks and source IPs

API key issuance and revocation, the webhook endpoint and signing key, and the source-IP allowlist are all managed in the **Developer menu of the partner console**.

Secrets — API keys and signing keys — are shown in clear text only once, at the moment of issuance; if you lose a copy, re-issue it in the console.

## Unknown paths and error bodies

Unrecognised paths and unsupported HTTP methods return a **JSON 404**. This holds for `/pool/*`, `/referral-codes*`, `/users/*` and `/oauth/*`.

`/kyc/*` and `/card/*` resolve the `userId` in the body before routing on the path, so what an unknown sub-path or unsupported method returns there depends on the body you sent:

| Body sent | Response from `/card/<unknown>` or `/kyc/<unknown>` |
|---|---|
| Valid JSON with a `userId` attributed to you | `404 {"message":"Unknown endpoint. …","code":404}` |
| Valid JSON with an unknown `userId` | `404 {"message":"User not found","code":-1}` (`code` does not match the HTTP status) |
| Valid JSON with no `userId` | `400 {"message":"User ID is required","code":400}` |
| Not parseable as JSON, or no body | `400 {"message":"Invalid JSON body","code":400}` |

On these two subtrees a misspelled path is therefore not always reported as a path error, so use the paths exactly as documented.

The unparseable-body outcome is uniform across every subtree: broken JSON, an empty body, or a body that is not a JSON object (`null`, a string, a number, an array) returns **`400 {"message":"Invalid JSON body","code":400}`**. There is no `text/plain` `500` — input errors are never reported as `500` ([Authentication](authentication.md)).

→ [Unknown paths and error bodies](pool.md#unknown-paths-and-error-bodies) covers the same format for the pool endpoints.

---
The machine-readable specification is [openapi.yaml](openapi.yaml). Per-environment endpoints are in [Environments](environments.md), and a copy-paste path to a first successful call is in [Quickstart](quickstart.md).
