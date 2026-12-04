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
  | Body is not parseable JSON (empty body, trailing comma, missing brace) or not a JSON object (`null`, an array) | `{ "message": "Invalid JSON body", "code": 400 }` |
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

Every `/kyc/*` and `/card/*` call (except `GET /card/catalog`) takes a `userId` in the JSON body. Common outcomes for it:

| Case | Status | Body |
|---|---|---|
| `userId` missing | 400 | `{ "message": "User ID is required", "code": 400 }` |
| `userId` unknown, not a UUID, or belongs to another client | 404 | `{ "message": "User not found", "code": -1 }` (`code` does not match the HTTP status) |
| Body is not a JSON object | 400 | `{ "message": "Invalid JSON body", "code": 400 }` |
| The user has been banned by Pay3 | 403 | `{ "message": "user_banned", "code": 403 }` |

Failures reported by Pay3's card or identity platform keep their HTTP status: a `4xx` there is returned to you with the same status and a plain-text `message`; only Pay3-side faults are `500`, which you may retry as-is.

### POST /kyc/access-token

Issues a Sumsub access token so you can run the identity verification flow in your own UI. See [Quickstart §3](quickstart.md#3-run-kyc) for the WebSDK recipe.

- body: `{ userId }`
- 200: `{ message, data: { accessToken, userId }, code: 0 }`

### POST /kyc/submit

Call this after identity verification completes (`reviewStatus: completed`, `reviewAnswer: GREEN` in the WebSDK) to start account and card-platform setup. **Idempotent** — an [Idempotency-Key](idempotency.md) is recommended.

- headers: `Idempotency-Key: <unique>`
- body: `{ userId, applicantId }`
- 200: `{ message, data: { applicantId }, code: 0 }`

| Status | Body `message` | Meaning |
|---|---|---|
| 400 | `Applicant ID is required` | `applicantId` missing |
| 400 | `Applicant ID does not belong to this user` | The applicant was created for a different user |
| 404 | `applicant_not_found` | The applicant could not be resolved at setup time |
| 409 | `Identity verification is not approved yet. …` | Called before the identity review finished with an approval. **Nothing was started**; call again after `user.kyc.updated` reports `stage: identity`, `stageStatus: approved` |
| 409 | `Identity verification is under manual review by Pay3. …` | Pay3 is reviewing this user by hand (`kyc.identity.reason: manual_review`). No action is needed on your side |
| 409 | `Idempotency-Key was already used with a different request body` | Same key, different body |

Setup runs asynchronously; this call only starts it. Wait for `GET /users/{userId}` → `kycStatus: "approved"` (or the `user.kyc.updated` webhook) before funding the user or issuing a card.

### Users already verified elsewhere

If you already verify your users with [Sumsub](https://sumsub.com), you do not have to send them through identity verification a second time. Share the user's Sumsub applicant with Pay3 and Pay3 imports it with Sumsub [Reusable KYC](https://docs.sumsub.com/docs/reusable-kyc-share). The user then opens the widget with identity already approved and goes straight to the card step.

What Pay3 requires: **an identity document, a selfie (liveness) and a proof of address**. Sumsub copies every step your applicant has in common with that list and re-checks it against Pay3's requirements (document type, issuing country, expiry, age). It does not trust your verdict as-is.

| Your Sumsub applicant has | Result of `POST /kyc/import` | What the user sees |
|---|---|---|
| All three steps, and they pass Pay3's checks | `200`, `identity: "approved"`; Pay3 starts account setup | The card step |
| Some of the steps (for example no proof of address) | `202`, `identity: "pending_additional_steps"`, `missing: ["proof_of_address"]` | The KYC step, asking **only** for the missing steps. What they already passed is kept |
| All three steps, and Sumsub is still checking them (screening) | `202`, `identity: "pending"` | The "verifying" screen until the result arrives |
| None of the three steps | `422` (nothing is imported) | Full verification in the widget |

Steps:

1. Get Pay3's Sumsub client ID, `sumsubClientId`, from the **Developer menu of the partner console** (the console reads it from its settings summary, `GET /developer`; that path is console-only and not callable with an API key). It is **different in sandbox and production**.
2. In **your** Sumsub account, create a share token for the user's applicant with `forClientId` set to that value: `POST https://api.sumsub.com/resources/accessTokens/shareToken` with `{ "applicantId": "<your applicant id>", "forClientId": "<sumsubClientId>", "ttlInSecs": 600 }` ([Sumsub reference](https://docs.sumsub.com/reference/generate-share-token)). Your app token needs the **Share applicants data** permission, and your Sumsub account and Pay3's must be connected as sharing partners (Sumsub enables this; ask Pay3 to start it).
3. Register the user with `POST /users/register` if you have not already, then call `POST /kyc/import` with the share token.

A share token can be used **once**. Generate a new one for each call, and send an `Idempotency-Key` so that a network retry replays the first result instead of spending the token a second time.

### POST /kyc/import

Imports a Sumsub applicant that you verified in your own Sumsub account. Scope `kyc:submit`. **Idempotent** — send an [Idempotency-Key](idempotency.md).

- headers: `Idempotency-Key: <unique>`
- body: `{ userId, shareToken }` — `shareToken` is the `token` from Sumsub's share-token response, passed as-is (up to 1 KB). Pay3 never stores or logs it.
- 200: `{ message, data: { applicantId, identity: "approved", missing: [], accountSetup: "started" | "not_started" }, code: 0 }`
  - `applicantId` is the user's applicant **in Pay3's Sumsub account** (not yours).
  - `accountSetup: "started"`: as with `kyc/submit`, account and card-platform setup now runs asynchronously; wait for `kycStatus: "approved"` before funding or issuing.
  - `accountSetup: "not_started"`: the import succeeded but setup could not be started. Call `POST /kyc/submit` with `{ userId, applicantId }` to start it.
- 200: `{ data: { applicantId, identity: "rejected", missing: [] } }` — imported, and Pay3's re-check rejected it.
- 202: `{ message, data: { applicantId, identity: "pending_additional_steps" | "pending", missing: [...] }, code: 0 }`
  - `missing` lists the steps the user still has to complete, from `identity_document`, `selfie`, `proof_of_address`.
  - The widget's KYC step (or your own WebSDK with a token from `POST /kyc/access-token`) shows only those steps. When the result is `GREEN`, call `POST /kyc/submit` with this `applicantId`, as in the normal flow — the widget does this for you.
  - For `pending`, the result arrives as `user.kyc.updated` (`stage: "identity"`). When it is `approved`, call `POST /kyc/submit` with this `applicantId`.

| Status | Body `message` | Meaning |
|---|---|---|
| 400 | `shareToken is required` | `shareToken` missing or empty |
| 400 | `shareToken is invalid or expired` | Malformed, expired, already used, or not issued for Pay3's `sumsubClientId`. `reason` carries Sumsub's error name when there is one. Generate a new token |
| 400 | `Applicant sharing is not enabled between your Sumsub account and Pay3` | Your Sumsub account is not a sharing partner of Pay3's yet (`reason`: `not-in-partners-list` or `reusable-kyc-disabled`) |
| 409 | `This user already has a Pay3 KYC applicant` | The user already started or finished verification at Pay3. Nothing was imported and the token was not spent |
| 409 | `The shared applicant belongs to another Pay3 user` | The applicant is already linked to a different user |
| 409 | `Idempotency-Key was already used with a different request body` | Same key, different body |
| 422 | `The shared applicant cannot be reused for Pay3 verification` | Sumsub refused the reuse; nothing was imported. `reason` is Sumsub's error name (for example `reusable-kyc-not-approved-applicant`, `reusable-kyc-not-actual-poi-date`, `reusable-kyc-not-req-doc-overlap`). Verify the user in the widget instead |
| 502 | `Identity provider is unavailable, retry later` | Sumsub failed. The token may not have been spent; retry with the same token, or a new one if that returns `400` |

`user.kyc.updated` with `stage: "identity"` is sent when the import reaches `approved` or `rejected`. Sumsub can report the same result again shortly afterwards, so treat the event as the current state, not as a one-time transition.

## Card

### Card programs

Pay3 runs two kinds of card. Every card, catalog entry, quote, balance and transaction says which one it belongs to in a `program` field:

| `program` | What it is |
|---|---|
| `"standard"` | A prepaid balance card. The user's balance is funded first (for example with [`POST /pool/transfer`](pool.md)), and spending draws it down. This is the default and is what every client has today |
| `"collateral"` | A card backed by a crypto collateral contract. Spending power is the collateral minus what is in use, not a prepaid balance. Pay3 enables it per user, and only in sandbox for now. The application, consent and contract setup happen in the Pay3 app, not through this API |

Pay3 decides which program handles each call. The rules are the same as in the Pay3 app, and you never pass a program to card operations:

| Call | Which program handles it |
|---|---|
| `quote`, `issue_card` | The program of the `bin` (as listed by `GET /card/catalog`). Without `bin`, `standard` |
| `lock_card`, `unlock_card`, `set_card_pin` | The program the card was issued under, looked up from Pay3's own issuance records for that user. A `cardId` that is not one of the user's cards returns 404, as before |
| `fetch_cards` | Every program enabled for the user, merged into one list (`standard` cards first) |
| `balance` | `standard` unless you ask for `program: "collateral"` |
| `fetch_deposit_address`, `fetch_transactions`, `issuance_events` | `standard` |

A user without `collateral` enabled sees exactly what they saw before: `standard` only, with the same behaviour.

Some operations exist on only one program. Calling them for the other returns **400 without doing anything**:

| Operation | `standard` | `collateral` |
|---|---|---|
| `quote` | yes | no (issuance is free) |
| `issue_card` | yes | yes (virtual only, `amount` must be `0`) |
| `fetch_cards`, `balance`, `lock_card`, `unlock_card` | yes | yes |
| `set_card_pin` | yes | no (there are no physical cards) |

```json
{ "message": "set_card_pin is not supported for program collateral", "code": 400 }
```

### POST /card/application/start

Starts the card application, or returns the one already in progress.

- body: `{ userId }`
- 200: `{ message, data: { application: { id, created_at, user_id, whitelisted, code_redeemed, phone_verified, email_verified, kyc_verified, personal_data, billing_data, order_data, card_issued, card_issued_on, card_id, kyc_status } }, code: 0 }`
- 404: `{ "message": "No ongoing card application present", "code": 404 }` when no application could be started.

`issue_card` starts an application on its own, so you do not need to call this before issuing.

### POST /card/application

Returns the card application in progress.

- body: `{ userId }`
- 200: same shape as `application/start`.
- 404: `{ "message": "No ongoing card application present", "code": 404 }` — the user has no application in progress (none was started, or the last one ended with an issued card).

### POST /card/application/update

Saves the cardholder name and the shipping address of the application in progress. **This is how you set or correct the address a physical card is shipped to** — call it before `POST /card/quote` / `POST /card/issue_card` for a physical card, and again whenever `quote` reports a problem in `address_check` or `issue_card` returns `shipping_address_mismatch`.

- scope: `card:issue`
- body: `{ userId, personal_data, billing_data }` — both objects are required.
  - `personal_data`: `{ first_name, last_name }` — the recipient name printed on the shipment. English letters only.
  - `billing_data`: `{ country, addressLine1, addressLine2, city, state, postalCode }` — `country` is ISO 3166-1 alpha-2. ASCII only; full-width letters, digits and spaces are converted to half-width before saving. Unknown keys are dropped.
- 200: `{ message, data, code: 0 }` where `data` is the application itself (the same fields as `data.application` of `application/start`; note there is no `application` wrapper here).
- 400: `{ "message": "Invalid data", "code": 400 }` when `personal_data` / `billing_data` is missing, or `Invalid shipping address: …` with [error details](#error-details) (`errorCode: "shipping_address_mismatch"`, `fields`) when a field contains characters the card platform cannot accept or is too long. Nothing is saved.
- 404: `{ "message": "No ongoing card application present", "code": 404 }` — start one with `application/start` first.

### Error details

Some `4xx` responses of `/card/*` carry machine-readable fields **in addition to** `message` and `code` (which are unchanged). Branch on `errorCode` rather than on the text of `message`.

| `errorCode` | Status | Meaning | Extra fields |
|---|---|---|---|
| `shipping_address_mismatch` | 400 | The saved shipping address cannot be accepted. Fix it with `application/update` and retry | `reason`, and `fields`: `[{ field, code }]` naming each offending field |
| `user_restricted` | 403 | The user is restricted by Pay3 and cannot be issued a card | — |
| `in_progress` | 409 | An issuance for this application is already running. Wait and read `fetch_cards` | — |
| `already_issued` | 409 | This application already produced a card | — |
| `collect_unknown` | 409 / 500 | A previous issuance is awaiting confirmation of its charge. **Do not retry**; Pay3 resolves it | — |
| `order_mismatch` | 409 | A previous issuance for this application is pending completion | — |
| `create_unknown` | 409 / 500 | The charge was collected and Pay3 is confirming whether the card was created. **Do not retry**; read `fetch_cards` later | — |
| `finalize_failed` | 500 | The card was created but recording it did not complete. **Do not retry**; Pay3 resolves it | — |

Responses without one of these codes keep the two-key shape `{ message, code }`.

### POST /card/quote

Prices an issuance before you commit to it. **No funds move** — the call is purely informational.

- body: `{ userId, type?, bin?, country? }`
  - `type` (default `"physical"`): `"virtual"` \| `"physical"`. **Always pass it explicitly**: `POST /card/issue_card` defaults to `"virtual"`, so a quote and an issuance that both omit `type` price different cards.
  - `bin` (optional): see [Card BINs](#card-bins). Omitted, the first BIN **available to the user** (as listed by `GET /card/catalog`) that supports the requested form factor is used.
  - `country` (optional): destination. **Required for `physical`** to get a shipping fee — without it `shipping` and `total` come back `null` and issuance is refused.
- 200: `{ data: { bin, form_factor, country, currency, price, shipping, total, program }, code: 0 }` (a `physical` quote with `country` also carries `address_check`, the result of checking the saved shipping address; see `openapi.yaml`)
  - `price` is the issuance fee. `shipping` is the delivery fee, charged **on top of** `price` and paid in full by the cardholder.
  - `total` (= `price` + `shipping`) is the amount actually charged at issuance. **Fund the user's balance for `total`, not `price`.**
  - `price`, `shipping` and `total` are **fixed 2-decimal strings** (`"5.00"`), like every other money field.
  - `shipping` is `null` for virtual cards, when `country` is omitted, and when the carrier fee cannot be retrieved. **`null` means "not available", not "free"** — `total` is then `null` too, and `issue_card` returns 400 (`Shipping quote unavailable, please retry`).
  - The quote is held for **48 hours**; issuing within that window charges exactly the quoted `total`. After that the fee is re-quoted at issuance.
  - `program`: the [card program](#card-programs) that would issue this card.
  - For a user who can apply Pay3 points (P3P) to the issuance fee, the quote also carries the breakdown:
    `issuance_fee` (= `price`), `points_applied` (integer points), `points_applied_usd`, `charge` (cash still due: `issuance_fee` − `points_applied_usd` + `shipping`) and `required_balance` (balance needed before issuing).
    The USD values are fixed 2-decimal strings. `charge` and `required_balance` are `null` when `shipping` is unknown.
    These keys are absent for users that cannot use points (most partner users), so do not rely on them being present.

```json
{ "bin": "45492418", "form_factor": "virtual", "country": null, "currency": "USD", "price": "5.00", "shipping": null, "total": "5.00", "program": "standard" }
```

```json
{ "bin": "45492418", "form_factor": "physical", "country": "JP", "currency": "USD", "price": "100.00", "shipping": "12.00", "total": "112.00", "program": "standard" }
```

> Changed 2026-09-22: `estimated_shipping` (a non-charged indication) was replaced by `shipping` (the fee actually charged). Physical shipping is now billed separately from the issuance fee.

- 400: unsupported `bin` / `type` combination (`{ "message": "Unsupported card bin/form factor: <bin>/<form factor>", "code": 400 }`), or a `bin` of the `collateral` program (`card_quote is not supported for program collateral`).

### GET /card/catalog

Lists the cards your users can be issued, with the price that applies when no other price is set. Scope: `card:read`.

- query: none (any parameter returns 400)
- 200: `{ data: [{ bin, type, name, defaultPrice, program }] }`
  - One entry per BIN and `type` (`"virtual"` \| `"physical"`) that is enabled in the [card BIN catalog](#card-bins) and available to your client.
  - `defaultPrice` is the issuance price for a user without a price of their own — for example a user whose [referral code](referral-codes.md) has no `cardPrices` for that card. It is a **fixed 2-decimal string**, like `price` in `/card/quote`.
  - `program`: the [card program](#card-programs) of that BIN. The catalog is per client, so it lists `standard` cards. `collateral` cards are enabled per user and are not listed here.
  - Costs are never returned.

```json
{ "data": [
  { "bin": "45492418", "type": "virtual", "name": "Pay3 Card", "defaultPrice": "5.00", "program": "standard" }
] }
```

Per-user restrictions set by Pay3 can still narrow what an individual user can be issued; `/card/quote` returns the exact amount for a given user.

### POST /card/issue_card

Issues a card. **Idempotent** — an [Idempotency-Key](idempotency.md) is strongly recommended. KYC must be complete.

- headers: `Idempotency-Key: <unique>`
- body: `{ userId, type, amount?, bin? }`
  - `type`: `"virtual"` \| `"physical"`
  - `amount`: omit it, or send `0`. **Any other value returns 400** (`amount is not supported on this endpoint; fund the user with POST /pool/transfer`; a value that is not a non-negative number returns `amount must be a non-negative number`). Fund the user's balance with [`POST /pool/transfer`](pool.md) before issuing; the issuance price is managed by Pay3.
  - `bin` (optional): omitted, the first BIN available to the user that supports the form factor is used — the same BIN `POST /card/quote` picks when `bin` is omitted. Pass the `bin` from `GET /card/catalog` to be explicit.
- 200: `{ data: { id, cardType, status, last4, program }, code: 0 }`
  - `id`: card ID, the same value as `cardId` in the `card.issued` webhook ([Webhooks](webhooks.md)).
  - `cardType`: `"virtual"` \| `"physical"`; `status`: `"active"` \| `"issued"` \| `"shipped"` \| `"activated"` \| `"frozen"`.
  - `last4`: last four digits of the card number. **PAN, CVV, expiry, billing address and email are never returned.**
  - `program`: the [card program](#card-programs) that issued the card (the program of `bin`).
  - `shippingPending` (physical only, present only when `true`): the card was issued and charged, but registering the shipment did not go through. Pay3 retries the shipment; **do not re-issue**.
  - These fields are the entire response; the card platform's raw payload is not passed through.
- 400: `bin` unknown, disabled, or not allowed for that form factor; `amount` other than `0`; for `physical`, a saved shipping address the card platform cannot accept (`Invalid physical card data: …`). **A user balance below the issuance price also returns this 400** — see below.
- 402: the balance ran out mid-issuance — see below.
- 403: **two distinct cases; branch on `message`** (both carry `code: 403`).

  | message | Meaning | What to do |
  |---|---|---|
  | `This card is not available for your account` | The `bin` is not permitted for this account | Retry with a permitted `bin` |
  | `Card limit reached for your account` / `Card limit reached for this card type` | The **card count limit** has been reached | Review the user's existing cards; contact Pay3 if the limit needs raising |

  The default limit is 1 virtual and 1 physical card per user, but it is a configurable safety limit that may differ per client. **Do not hard-code the count — branch on the 403 `message`.** Changing the `bin` does not clear a limit error.
- 409: **three distinct cases; branch on `message`** (all carry `code: 409`). No card is created and no `card.issued` webhook is sent in any of them.

  | message | Meaning | What to do |
  |---|---|---|
  | `Account setup is not complete yet` | The user's account on the card platform does not exist yet — `kyc/submit` starts that setup asynchronously. Checked **before** the balance, so this comes first even when the balance is also short | Wait for `GET /users/{userId}` → `kycStatus: "approved"` (or the `user.kyc.updated` webhook), then retry. This response does **not** consume the `Idempotency-Key`, so the same key can be reused |
  | `Card issuance did not complete: no card was created. ...` | Setup looked complete but issuance still produced no card | Confirm setup, then retry with a **new `Idempotency-Key`**. Contact Pay3 if it repeats |
  | `Idempotency-Key was already used with a different request body` / `A request with this Idempotency-Key is already in progress` | Key reuse ([Idempotency](idempotency.md)) | Use a new key for a new request |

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
| `537100` | Mastercard / Virtual Card | virtual |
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
- 200: `{ data: [{ id, cardType, status, last4, currency, balance, program }], failedPrograms?, code: 0 }`
  - `balance` is a **fixed 2-decimal string** (`"2.60"`). When it cannot be retrieved it is `null` — never rounded to `"0.00"`, so a zero balance stays distinguishable from a missing one.
  - `currency` is an ISO currency code (for example `"USD"`); `last4` is the last four digits of the card number.
  - `program`: the [card program](#card-programs) of the card. Later operations on the card go to that program automatically.
  - When the user has more than one program enabled, the list merges all of them. If one program cannot be read, the cards of the others are still returned and `failedPrograms` lists the one that failed (for example `["collateral"]`). Retry later for the missing cards. `failedPrograms` is absent when nothing failed. If every program fails, the error of the `standard` program is returned as before.
  - These seven fields are the entire card object. Card-platform internal identifiers, billing address, email, price lists and feature flags are not included.
  - Card type, status and last four digits are also available per user from `cards` in `GET /users/{userId}` ([Users](users.md)).
  - **Card details (card number, CVV, expiry) never cross the partner boundary**; there is no endpoint that returns them.

```json
{ "message": "Cards fetched successfully", "data": [
  { "id": "cee34fdd-51cc-49bd-b71a-d6bc0653bb34", "cardType": "virtual", "status": "active", "last4": "9924", "currency": "USD", "balance": "2.60", "program": "standard" }
], "code": 0 }
```

#### Cancelled and expired cards — SANDBOX only for now

**Available in SANDBOX. Production release to follow (date will be announced).** Until then, in production the request body is `{ userId }`, the fields below are not accepted, and the response is as described above.

Two optional body fields will let you read cards that can no longer be used: `{ userId, includeClosed?, cardId? }`.

- `includeClosed` (optional boolean): `true` appends the user's cards that can no longer be used (cancelled or expired) after the usable ones.
- `cardId` (optional string): returns only that card, **including a card that can no longer be used** (no `includeClosed` needed). An unknown `cardId` returns `200` with `data: []`. Use it to confirm a card's final state after a missed [`card.closed`](webhooks.md) webhook.
- A value of the wrong type (for example `"includeClosed": "yes"`, `"cardId": 123` or `"cardId": ""`) returns `400`.
- **Without `includeClosed: true` or `cardId` the response is unchanged**: only usable cards are listed, with the seven fields above.
- With either of them, every card also carries `closedAt`: `null` for a usable card, otherwise when Pay3 first learned the card was unusable (ISO 8601, or `null` if that is not known). A card that can no longer be used has `status` `cancelled` (stopped working before its expiry date — cancelled by the user, by support or by the card issuer) or `expired` (reached its expiry date) and `last4` / `currency` / `balance` set to `null`. The card's expiry date itself is never returned.

```json
{ "message": "Cards fetched successfully", "data": [
  { "id": "cee34fdd-51cc-49bd-b71a-d6bc0653bb34", "cardType": "virtual", "status": "active", "last4": "9924", "currency": "USD", "balance": "2.60", "program": "standard", "closedAt": null },
  { "id": "5b1e0c7a-8d2f-4f61-9a3e-7c4d2b9e1f08", "cardType": "physical", "status": "cancelled", "last4": null, "currency": null, "balance": null, "program": "standard", "closedAt": "2026-11-20T03:14:15.000Z" }
], "code": 0 }
```


### POST /card/balance

Returns the user's card balance. Scope: `card:read`.

- body: `{ userId, program? }`
  - `program` (optional, default `"standard"`): `"standard"` \| `"collateral"`. `"collateral"` is accepted only for users who have it enabled.
- 200: `{ message, data: { program, currency, available, frozen?, pending?, accountReady }, code: 0 }`
  - `available`, `frozen` and `pending` are **fixed 2-decimal strings**. `frozen` and `pending` are present only when the program reports them.
  - For `collateral`, `available` is the current spending power (collateral minus what is in use).
  - A user whose account has not been set up yet gets **`200` with `accountReady: false`** and `currency` / `available` set to `null` — not an error. `available: null` never means zero.
  - Reading the balance does not move funds between the user's wallet and card balance. No sweep is requested.

```json
{ "message": "Balance fetched successfully", "data": { "program": "standard", "currency": "USD", "available": "42.50", "frozen": "0.00", "accountReady": true }, "code": 0 }
```

| Status | Body `message` | Meaning |
|---|---|---|
| 400 | `program must be one of: standard, collateral` | |
| 400 | `program collateral is not enabled for this user` | |
| 500 | `Balance unavailable, please retry` | The platform answered without a readable balance |

### POST /card/fetch_deposit_address

Returns the user's crypto deposit address for one token and network. Funds sent to it are credited to the user's balance (less the deposit fee).

- body: `{ userId, token, network }`

  The accepted combinations are the ones Pay3 currently offers for card deposits (the same set the Pay3 app shows). At the time of writing:

  | token | Accepted `network` values |
  |---|---|
  | `USDT` | `ETH`, `TRX`, `SOL`, `BNB`, `TON`, `AVAX`, `ARB`, `MATIC`, `OP` |
  | `USDC` | `ETH`, `SOL`, `BNB`, `AVAX`, `ARB`, `MATIC`, `OP` |

  Values are case-sensitive. Pay3 can enable or disable a combination; a combination that is not offered returns the `400` below, whose `message` lists the values accepted right now.
- 200: `{ message, data: { address, token, network }, code: 0 }` — `token` and `network` echo the request.

| Status | Body `message` | Meaning |
|---|---|---|
| 400 | `token must be one of: …` / `network for <token> must be one of: …` | Combination not offered. Nothing is created |
| 409 | `Account setup is not complete yet` | The user's account does not exist yet. Wait for `kycStatus: "approved"` |
| 4xx | (platform message) | Refused by the card platform for this user's state |

### POST /card/set_card_pin

Sets the ATM PIN of a physical card (and activates the card if it is not active yet).

- body: `{ userId, cardId, pin }` — `pin` is a string of **exactly 6 digits** (`"482915"`). Easily guessed PINs are rejected: three identical digits in a row (`111`) and three ascending or descending digits in a row (`123`, `321`).
- 200: `{ "message": "Card pin set successfully", "code": 0 }`

| Status | Body `message` | Meaning |
|---|---|---|
| 400 | `pin must be exactly 6 digits` / `pin must not contain three identical digits in a row` / `pin must not contain three sequential digits in a row` / `cardId is required` | Rejected before reaching the card platform |
| 400 | `set_card_pin is not supported for program collateral` | The card is a `collateral` card, which has no PIN |
| 404 | `Card not found` | `cardId` is not one of this user's cards |
| 500 | `Failed to set ATM pin` / `Failed to get card` | The card platform did not confirm the change. Retry |

### POST /card/lock_card and POST /card/unlock_card

Locks (freezes) or unlocks a card.

- body: `{ userId, cardId }`
- 200: `{ message, data: { id, status }, code: 0 }`
  - `status` uses the same vocabulary as `fetch_cards`: after `lock_card` it is `"frozen"`; after `unlock_card` it is `"active"` (virtual) or `"activated"` (physical).

| Status | Body `message` | Meaning |
|---|---|---|
| 400 | `cardId is required` | |
| 403 | `Card unlock is restricted for this account. …` (unlock only) | Pay3 has restricted unlocking for this user. Contact Pay3 |
| 404 | `Card not found` | `cardId` is not one of this user's cards |
| 500 | `Card status could not be confirmed. …` | The platform did not return the card. Check with `fetch_cards` before retrying |

### POST /card/fetch_transactions

Returns the user's card transaction history, newest first.

- body: `{ userId, page?, limit? }`
  - `page`: integer `0` or greater, **0-based** (default `0`).
  - `limit`: integer from `1` to `100` (default `20`).
  - Integers may be sent as JSON numbers or as digit-only strings. Anything else returns `400`.
- 200: `{ message, data: [Transaction], paging: { page, limit, hasMore }, transactions: [Transaction], code: 0 }`
  - `hasMore: true` means the next `page` may have more rows.
  - **`transactions` is deprecated**: it carries the same array as `data` and will be removed in a later release. Read `data`.
  - A user whose account has not been set up yet gets `200` with an empty `data` (there are no transactions), not an error.

Transaction:

| Field | Type | Notes |
|---|---|---|
| `id` | string | |
| `kind` | `"deposit"` \| `"spend"` \| `"fee"` \| `"reward"` \| `"issuance"` | |
| `status` | `"completed"` \| `"pending"` \| `"declined"` | |
| `title` | string | Display label: the merchant name for card payments, otherwise a short English label (`Deposit`, `Card issuance fee`, …) |
| `amount` | string \| null | **Signed fixed 2-decimal string** from the user's point of view: deposits positive, refunds and reversals positive (money credited back), purchases and fees negative (`"-12.50"`). `null` if it could not be read — never `"0.00"` in that case |
| `currency` | string | ISO code, for example `"USD"` |
| `occurredAt` | string | ISO 8601 timestamp |
| `merchant` | object \| null | `{ name, city?, country?, mcc? }` for card payments; `null` otherwise |
| `cardId` | string \| null | The card the transaction belongs to, if any |
| `program` | `"standard"` \| `"collateral"` | The [card program](#card-programs) the transaction comes from. This endpoint reads the `standard` program, so it is `"standard"` today |

```json
{ "id": "tx_01", "kind": "spend", "status": "completed", "title": "AMAZON", "amount": "-12.50", "currency": "USD",
  "occurredAt": "2026-10-01T09:12:00Z", "merchant": { "name": "AMAZON", "city": "Seattle", "country": "US", "mcc": "5999" }, "cardId": "<card id>", "program": "standard" }
```

| Status | Body `message` | Meaning |
|---|---|---|
| 400 | `page must be an integer of 0 or greater` / `limit must be an integer between 1 and 100` | |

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
- `GET /users/deposits` (scope `users:deposits`; on-chain deposits by your users, newest first; accepts only `limit` 1–200, `offset`, `from`, `to`, `referralCode` and `userId`. Returns `{ items, total, limit, offset }`. `amount` / `fee` are the on-chain values as recorded; the conversion and partner deposit fee per deposit (`depositFeeRate`, `depositFee`, …) are described in [Users](users.md))
- `GET /users/{userId}` (scope `users:status`; unattributed and non-existent ids both return 404)
- `PUT /users/{userId}/invite` (scope `users:invite`, satisfied by `users:write`; enables or disables the user's invite link)

The set of users returned by the list, accepted by the lookup, and accepted by `POST /pool/transfer` is **identical**.

`referralCode` from `GET /users/list` and `partnerRefCode` from the `user.registered` webhook are **the same value** — the referral code fixed at that user's sign-up. The two spellings are per-channel; the values match directly.

## Credentials, webhooks and source IPs

API key issuance and revocation, the webhook endpoint and signing key, and the source-IP allowlist are all managed in the **Developer menu of the partner console**. The same menu shows `sumsubClientId`, Pay3's Sumsub client ID, which you need only for [users already verified elsewhere](#users-already-verified-elsewhere).

Secrets — API keys and signing keys — are shown in clear text only once, at the moment of issuance; if you lose a copy, re-issue it in the console.

## Unknown paths and error bodies

Unrecognised paths and unsupported HTTP methods return a **JSON 404** on every subtree (`/pool/*`, `/referral-codes*`, `/users/*`, `/oauth/*`, `/kyc/*`, `/card/*`):

```json
{ "message": "Unknown endpoint. Check the HTTP method and path against docs/api.", "code": 404 }
```

The path and method are checked **before** the body is read, so a misspelled path or a wrong method (for example `GET /card/fetch_cards`) returns this 404 whatever body you sent.

The unparseable-body outcome is uniform across every subtree: broken JSON, an empty body, or a body that is not a JSON object (`null`, a string, a number, an array) returns **`400 {"message":"Invalid JSON body","code":400}`**. There is no `text/plain` `500` — input errors are never reported as `500` ([Authentication](authentication.md)).

→ [Unknown paths and error bodies](pool.md#unknown-paths-and-error-bodies) covers the same format for the pool endpoints.

Every response, success or error, carries an `X-Request-Id` header. Include its value when you contact Pay3 about a specific response.

---
The machine-readable specification is [openapi.yaml](openapi.yaml). Per-environment endpoints are in [Environments](environments.md), and a copy-paste path to a first successful call is in [Quickstart](quickstart.md).
