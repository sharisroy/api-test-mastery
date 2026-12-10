# Module 04 — API Testing Fundamentals

> **Previous:** [Module 03](03-typescript.md) · **Next:** [Module 05 — Playwright Test Framework](05-testing-framework.md)

---

## Lesson 4.1 — REST and how this backend follows it

### 📖 What is REST?
**REST** (REpresentational State Transfer) is a style for designing web APIs:
- Everything is a **resource** with a URL (`/transactions/{invoiceId}`).
- You act on it with **HTTP methods** (GET reads, POST creates, …).
- Each request is **stateless**: it carries everything the server needs (for example the token in a header).
- Data is usually **JSON**.

### 🏗️ This backend's pattern: the "money-movement contract"
Almost every money feature uses the same **three-step** REST conversation:

```mermaid
sequenceDiagram
    participant T as Test (acting as app)
    participant API as Backend
    T->>API: POST .../invoice {amount, receiver...}
    API-->>T: 200 {invoice_id, amount, fee, total_amount, balance}
    T->>API: POST .../confirm {invoice_id, pin}
    alt 2FA on
      API-->>T: 401 code W2FAR401 + header X-Challenge-Token
      T->>API: POST .../verify {invoice_id, otp} + header X-Challenge-Token
      API-->>T: 200 {invoice_id, success: true}
    else 2FA off / self top-up / biometric
      API-->>T: 200 {status: "success"}
    end
```
It is implemented by Send Money, Top Up, Make Payment, Withdraw (bank and MFS) and Request Payment SDK. One validator class checks every step: [TransactionFlowValidator.ts](../../src/validators/TransactionFlowValidator.ts).

---

## Lesson 4.2 — HTTP methods

| Method | Meaning | Safe? | Idempotent? | Used in this project for |
|---|---|---|---|---|
| **GET** | read | yes | yes | balance, notifications, history, find receiver, bank lists |
| **POST** | create / perform an action | no | no | login, create invoice, confirm, verify, direct debit |
| **PUT** | replace a whole resource | no | yes | ⚪ *available* in `BaseApiClient.put()` but **not called** by any service |
| **PATCH** | partly update | no | usually not | validate OTP, update 2FA, biometric status, change customer status, fund-source nickname, refund |
| **DELETE** | remove | no | yes | delete fund source, delete wallet token, unauthorise trusted merchant, delete limit mapping |

*Safe* = does not change data. *Idempotent* = doing it twice has the same effect as doing it once.

### 🏗️ All five methods live in one place
```ts
// src/core/BaseApiClient.ts
async get<T>(path, params?, extraHeaders?)
async post<T>(path, data?, extraHeaders?)
async patch<T>(path, data?, extraHeaders?)
async put<T>(path, data?, extraHeaders?)
async delete<T>(path, extraHeaders?)
```
Note that `get` takes **params** (the query string), the others take **data** (the JSON body), and `delete` takes neither.

> ℹ️ The backend sometimes uses POST where REST purists would use GET. For example, `preauthStatus` is a POST (*"a plain GET 404s, this is a POST"*, AutoPaymentService). Tests follow the **real** API, not the textbook.

---

## Lesson 4.3 — Status codes

Defined once in [statusCodes.ts](../../src/constants/statusCodes.ts) as `HTTP`:

| Code | Name | Meaning in this backend |
|---|---|---|
| 200 | OK | success |
| 201 | Created | bank withdrawal invoice (stricter REST) |
| 400 | Bad Request | e.g. top-up failure + auto refund (`STFUR400`) |
| 401 | Unauthorized **or 2FA required** | ⚠️ the same code means two things; you must read `body.code` |
| 403 | Forbidden | account blocked / PIN locked |
| 404 | Not Found | unknown receiver, unknown invoice |
| 409 | Conflict | already tokenized (`WDTR409`), duplicate key |
| 410 | Gone | OTP / challenge token expired |
| 418 | "Update required" | the app version is too old |
| 422 | Unprocessable | validation errors, limits, insufficient balance |
| 429 | Too Many Requests | rate limits (`WTMR429`, `EOAS429`) |
| 500 / 503 | Server errors | backend crashed / unavailable |

```ts
export const HTTP = {
  UNAUTHORIZED: 401,
  TWO_FA_REQUIRED: 401,   // same number, different name, for readable tests
  ...
} as const;
```

### Business error codes
The HTTP status is not enough, so the backend adds a **business code** in the body:
```json
{ "network_code": 422, "code": "SBNS422", "title": "Balance not sufficient", "errors": {...} }
```
All codes live in [errorCodes.ts](../../src/constants/errorCodes.ts) (`ERROR_CODES`, `ERROR_TITLES`, `VALIDATION_MESSAGES`, `RESPONSE_CODES`). The naming pattern is `<prefix><ACRONYM><http>`, e.g. `WTMR429` = **W**allet **T**oo **M**any **R**equests, 429.

---

## Lesson 4.4 — Headers

| Header | Direction | Purpose | Set where |
|---|---|---|---|
| `Content-Type: application/json` | request | "my body is JSON" | `BaseApiClient.headers()` |
| `Authorization: Bearer <access_token>` | request | who you are (customer) | `BaseApiClient.headers()` when a token exists |
| `X-Device-Id` | request | which device (trusted-device logic) | `BaseApiClient.headers()` |
| `App-Agent` | request | app version/platform | from `staging.json` → `ENV.appAgent` |
| `X-Challenge-Token` | response → request | links an OTP to the step that asked for it | read from the response, sent on verify |
| `Biometric-Token` | response → request | biometric enablement | AuthService |
| `Payment-Reference-Token` | response → request | links request-payment steps | request payment specs |
| `Application-Key` / `Application-Secret` | request | **merchant** API key | SDK / auto-payment |
| `aes_key` / `aes_iv` | request | encryption session (auto-payment) | AutoPaymentService |
| `auth_key` / `auth_secret` | request | **admin** (payweb/wave) API key | payweb services |
| `Session-Token` | response → request | merchant refund session | BackofficeService |

**Reading a response header** (always lower-case in Playwright):
```ts
const challengeToken = confirm.raw.headers()['x-challenge-token'];
```

---

## Lesson 4.5 — Path parameters, query parameters, request body

```
GET  https://host/api/v1/settlements/transactions/{invoiceId}?page=1&per_page=10
     └─ base URL ─┘└──────── path ──────────────┘└ path param ┘└── query params ──┘
```

| Kind | Project example | How it is built |
|---|---|---|
| **Path param** | invoice ID, MFS code (`nagad`), token ID | functions in [endpoints.ts](../../src/config/endpoints.ts): `detail: (invoiceId) => \`${...}/${invoiceId}\`` |
| **Query param** | `phone_number`, `page`, `status=success` | the `params` object of `get()`: `this.get(url, { phone_number })` |
| **Body** | `{ amount, receiver_slug, note }` | the `data` of `post/patch` |

```ts
// Query param — MemberService.findReceiver
return this.get<FindMemberResponse>(ENDPOINTS.member.findReceiver, { phone_number: phoneNumber });
// Path param — WithdrawMoneyService.createMfsInvoice
return this.post(ENDPOINTS.withdrawMoney.mfs.invoice(mfsCode), data);
```
> ℹ️ `payweb.consumedLimit(...)` builds its query string by hand inside a template literal. That works, but values are not URL-encoded. Passing `params` is safer (💡).

---

## Lesson 4.6 — JSON request and response bodies

Every response from the main API is wrapped in an **envelope**, modelled by `ApiEnvelope<T>` ([ApiResponse.ts](../../src/models/ApiResponse.ts)):
```json
{
  "network_code": 200,
  "code": "…only on errors/2FA…",
  "title": "…human message…",
  "id": "…request id…",
  "errors": { "amount": "can't be blank" },
  "data": { "...the real payload..." }
}
```
**Exception:** `getWalletBalance()` returns a **bare** body (`{ wallet_balance, ... }`), so it uses `getAs<T>()` instead of `get<T>()`, and tests read `res.body.wallet_balance`, not `res.body.data...`.

---

## Lesson 4.7 — Authentication vs authorization

- **Authentication** = *who are you?* (login with PIN + OTP gives tokens)
- **Authorization** = *what may you do?* (a blocked account cannot send money, a missing token gets `401 WATR401`)

### Mechanisms found in this project
| Mechanism | ✅/⚪ | Where |
|---|---|---|
| **Bearer token (JWT)** | ✅ | customer APIs: `Authorization: Bearer <access_token>` |
| **Refresh token** | ✅ | logout sends the **refresh** token as the bearer (`AuthService.logout`) |
| **2FA / OTP challenge** | ✅ | `X-Challenge-Token` + 6-digit OTP |
| **API key pairs** | ✅ | merchant `Application-Key/Secret`, admin `auth_key/auth_secret` |
| **Signed JWT (RS256)** | ✅ | biometric login: [JwtGeneratorService.ts](../../src/utils/JwtGeneratorService.ts) |
| **Encrypted + signed payloads (RSA + AES)** | ✅ | auto-payment: [TokenizationFlow.ts](../../src/services/autoPayment/TokenizationFlow.ts) |
| **Basic auth** (`Authorization: Basic base64(user:pass)`) | ⚪ not used | supplementary |
| **OAuth 2.0** (authorization server, scopes, client credentials) | ⚪ not used | supplementary. The auto-payment *tokenization* is conceptually similar (a customer grants a merchant a reusable token), but it is a custom protocol |

### 🏗️ The login flow
```mermaid
sequenceDiagram
    participant T as AuthFlow.fullLogin
    participant API
    T->>API: POST auth.login {mobile, pin, device_id}
    API-->>T: 401 W2FAR401 + X-Challenge-Token
    T->>API: PATCH auth.validateChallenge {challenge_code: OTP, trust_this_device: true}<br/>header X-Challenge-Token
    API-->>T: 200 {access_token, refresh_token, user_slug, ...}
```
On staging, the OTP is **the last 6 digits of the phone number** (`getOtp()` in [dataGenerator.ts](../../src/utils/dataGenerator.ts)). That only works on test environments.

### What is a JWT?
A **JSON Web Token** is `header.payload.signature`, each part base64url-encoded. The tests check `access_token` matches `/^eyJ/` (`eyJ` is base64 for `{"`). JwtGeneratorService builds one by hand:
```ts
const signingInput = `${base64url(JSON.stringify(header))}.${base64url(JSON.stringify(payload))}`;
const signature = createSign('RSA-SHA256').update(signingInput).sign(privateKey, 'base64url');
return `${signingInput}.${signature}`;
```

---

## Lesson 4.8 — Positive, negative and boundary testing

| Type | Question | Project example |
|---|---|---|
| **Positive** | Does the happy path work? | "Send money when OTP is required" |
| **Negative** | Is bad input rejected with the *right* error? | "Rejects zero amount on create invoice" → 422 `SID422` |
| **Boundary** | What happens exactly at the edges? | top-up amount `2000` (min) vs `1999`; `account_name` 5–25 chars tested with `'Test'` (4) and `'A'.repeat(26)` |

79% of this suite is negative (416 of 527 tests). Every negative test asserts three things with one helper, [apiAssertions.ts](../../src/utils/apiAssertions.ts):
```ts
expectApiError(res, { status: HTTP.UNPROCESSABLE, code: ERROR_CODES.INVALID_DATA,
                      field: 'receiver_slug', message: VALIDATION_MESSAGES.CANNOT_BE_BLANK });
```
1. HTTP status, 2. business `code` (+ title from `ERROR_TITLES`), 3. optionally the field and its exact message.

**Documenting real behaviour:** some negative tests pin **bugs** on purpose:
> *"a non-string receiver_slug crashes the backend outright with a raw 500 … this test exists so a fix (or a worse regression) gets noticed."*

---

## Lesson 4.9 — Schema, data and response-time validation

| Validation | Meaning | Status in project |
|---|---|---|
| **Schema** | every field exists with the right type | 🟡 **manual**: e.g. `assertCommonItem` checks `typeof tx.name === 'string'`, ISO timestamps via regex, `transaction_id` length 10. No JSON-Schema/zod library |
| **Data** | values are correct | ✅ deep: amount, fee, `total_amount = amount + fee`, balances debited exactly, display names mapped from constants |
| **Format** | regex checks | ✅ UUID `/^[0-9a-f-]{36}$/`, JWT `/^eyJ/`, ISO date `/^\d{4}-\d{2}-\d{2}T/` |
| **Response time** | the API answers within N ms | 🟡 only indirectly: each request times out after 3 s (`requestTimeoutMs`), which turns into a **skip**, not a failure. 💡 No SLA assertions |

💡 Module 07 shows how to add real schema validation.

---

## Lesson 4.10 — API chaining

**Chaining** means using one response's output as the next request's input:
```
findReceiver → user_slug → createInvoice → invoice_id → confirm → X-Challenge-Token → verifyOtp
```
Implemented both **inside flows** ([SendMoneyFlow.ts](../../src/services/sendMoney/SendMoneyFlow.ts)) and **step by step in tests** (with `test.step` returning values):
```ts
const { user_slug } = await test.step('Find Member', async () => { ...; return {...}; });
const { invoice_id } = await test.step('Create Invoice', async () => { ... receiver_slug: user_slug ... });
const challengeToken = await test.step('Confirm PIN', async () => { ... invoice_id ... });
await test.step('Verify OTP', async () => { ... challenge_token: challengeToken ... });
```

---

## Lesson 4.11 — CRUD

**CRUD** = Create, Read, Update, Delete. The clearest example is the **bank fund source** ("saved beneficiary") in [WithdrawMoneyService.ts](../../src/services/withdrawMoney/WithdrawMoneyService.ts) and [bank.spec.ts](../../tests/withdrawMoney/bank/bank.spec.ts):

| CRUD | Call | HTTP |
|---|---|---|
| Create | `addBankBeneficiary(...)` | POST |
| Read | `listFundSources({ service_code: 'withdraw_money' })` | GET |
| Update | `updateFundSourceNickname(id, { beneficiary_name })` | PATCH |
| Delete | `deleteFundSource(id)` | DELETE |

Test: *"Adds a bank beneficiary, updates its nickname, verifies the list reflects it, then deletes it."*

---

## Lesson 4.12 — Idempotency and duplicates

An operation is **idempotent** if repeating it does no extra harm. Payments must not be charged twice. The tests probe this:
- Confirming the same invoice twice → `429 EOAS429` "OTP already sent".
- Two **concurrent** confirms → at least one gets a 2FA challenge (`Promise.all` test).
- The backend rejects the **same amount within ~5 minutes** (`SDK409`), so tests use random amounts (`randomPaymentAmount()`, `randomAmount()`).
- Merchant calls send unique IDs (`merchant_order_id: randomUUID()`, `unique_request_id`, `merchant_reference_id: REF-<uuid>`). These are **idempotency keys**.

---

## Lesson 4.13 — Rate limiting

**Rate limiting** = the server refuses requests that come too often (HTTP 429). It is the biggest operational challenge in this suite:

| Rate limit | Project defence |
|---|---|
| Login `WTMR429` | **Account pool**: 60 accounts, a lock file per account, rate-limited accounts excluded for the rest of the run ([AccountPool.ts](../../src/utils/AccountPool.ts)) |
| `findReceiver` `MTMR429` | per-worker **Promise cache** `recipientSlugCache` |
| Bursts in general | `API_CALL_DELAY_MS` throttle before every call (200 ms locally, configurable) |
| Allure | a report category "Rate limited (429)" so these failures are grouped separately |

### ✍️ Exercise
For `POST /topup/invoice` with rule "amount 2000–100000, whole taka only", list 6 test inputs and the expected outcome.

<details><summary>Solution</summary>

| amount | expected |
|---|---|
| 2000 | ✅ 200 (lower boundary) |
| 1999 or 1900 | ❌ 422 SID422 "must be between 2000 and 100000" |
| 100000 | ✅ 200 (upper boundary) |
| 100100 | ❌ 422 range |
| 2050 | ❌ 422 "can not top up in cent" |
| `"2100"` / `true` | ❌ 422 type |

These match the real `VALIDATION_MESSAGES.TOP_UP_AMOUNT_RANGE` / `TOP_UP_AMOUNT_HAS_CENTS` and the tests in [topUpNegative.spec.ts](../../tests/topUp/topUpNegative.spec.ts).
</details>

### ❓ Knowledge check
1. Why can't you trust HTTP 401 alone in this backend?
2. Which header links the OTP to the confirm step?
3. Name the four CRUD calls for a bank fund source.

<details><summary>Answers</summary>

1. It means either "unauthorized" or "2FA required". You must check `body.code` (`W2FAR401`).
2. `X-Challenge-Token`.
3. addBankBeneficiary, listFundSources, updateFundSourceNickname, deleteFundSource.
</details>

➡️ **Next:** [Module 05 — Playwright Test Framework](05-testing-framework.md)
