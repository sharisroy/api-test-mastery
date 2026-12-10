# Module 11 — Real Project: Complete Code Walkthrough ⭐

> **Previous:** [Module 10](10-cicd-and-github-actions.md) · **Next:** [Module 12 — Professional Skills](12-professional-testing-skills.md)
>
> Every file is covered with the same template: **Purpose → Concepts → Line by line (key lines) → Interactions → Run → Debug → Extend → Exercise**. Open the file next to this page while you read.

## Contents
- [11.1 src/core/BaseApiClient.ts](#111-srccorebaseapiclientts)
- [11.2 src/core/Logger.ts](#112-srccoreloggerts)
- [11.3 src/fixtures/apiFixtures.ts](#113-srcfixturesapifixturests)
- [11.4 src/fixtures/userFixtures.ts and test-data/](#114-srcfixturesuserfixturests-and-test-data)
- [11.5 src/config/endpoints.ts](#115-srcconfigendpointsts)
- [11.6 src/utils/AccountPool.ts](#116-srcutilsaccountpoolts)
- [11.7 Auth: AuthService.ts and AuthFlow.ts](#117-auth-authservicets-and-authflowts)
- [11.8 MemberService.ts and member.type.ts](#118-memberservicets-and-membertypets)
- [11.9 Send Money](#119-send-money)
- [11.10 Top Up](#1110-top-up)
- [11.11 Make Payment and Request Payment (SDK/WEB)](#1111-make-payment-and-request-payment-sdkweb)
- [11.12 Add Money (cards + 3-D Secure in a browser)](#1112-add-money-cards--3-d-secure-in-a-browser)
- [11.13 Auto Payment (tokenization, direct debit, preauth)](#1113-auto-payment-tokenization-direct-debit-preauth)
- [11.14 Withdraw Money (bank + MFS)](#1114-withdraw-money-bank--mfs)
- [11.15 Transactions](#1115-transactions)
- [11.16 Payweb admin services](#1116-payweb-admin-services)
- [11.17 Validators and apiAssertions](#1117-validators-and-apiassertions)
- [11.18 Small utilities](#1118-small-utilities)
- [11.19 Constants](#1119-constants)
- [11.20 Reporting scripts and allurerc.mjs](#1120-reporting-scripts-and-allurercmjs)
- [11.21 Tour of the spec files](#1121-tour-of-the-spec-files)
- [11.22 Capstone: add a brand-new endpoint end to end](#1122-capstone-add-a-brand-new-endpoint-end-to-end)

---

## 11.1 `src/core/BaseApiClient.ts`

**Purpose.** The single HTTP gateway. Every service extends it, so headers, timeouts, throttling, logging, Allure steps and connection-error handling are written **once**.

**Concepts.** Classes, protected members, parameter properties, generics, async/await, try/catch, Sets, regex, spread, closures.

**Line by line (key parts)** of [BaseApiClient.ts](../../src/core/BaseApiClient.ts):
```ts
const CONNECTION_ERROR_CODES = new Set(['ECONNREFUSED','ETIMEDOUT','ECONNRESET','ENOTFOUND','EHOSTUNREACH','ECONNABORTED']);
const CONNECTION_ERROR_PATTERN = /ECONNREFUSED|...|Timeout \d+ms exceeded/;
```
These are Node's network error codes. A `Set` gives a fast `.has()` lookup. The regex is a fallback that matches by message text.

```ts
function isConnectionError(err: unknown): boolean {
    const code = (err as { code?: unknown })?.code;            // peek at .code safely
    if (typeof code === 'string' && CONNECTION_ERROR_CODES.has(code)) return true;
    if (err instanceof Error && err.name === 'TimeoutError') return true;   // Playwright's own timeout
    const message = err instanceof Error ? err.message : String(err);
    return CONNECTION_ERROR_PATTERN.test(message);
}
```
```ts
export class BaseApiClient {
    protected requestTimeoutMs = 3000;               // per-request cut-off (subclasses may override)
    constructor(protected request: APIRequestContext, protected token?: string,
                protected deviceId?: string, protected appAgent?: string) { }
    setToken(token: string) { this.token = token; }  // switch identity (e.g. refresh token for logout)
    setDeviceId(deviceId: string) { this.deviceId = deviceId; }
    protected async beforeRequest() { await new Promise(r => setTimeout(r, ENV.apiCallDelayMs)); } // throttle
    protected headers(extra = {}) { /* Content-Type + optional Bearer, X-Device-Id, App-Agent + extra */ }
```
`perform()` is the core method. It is `private`, and all verbs go through it:
1. `await this.beforeRequest()` waits the throttle delay.
2. `Logger.request(...)` records the request.
3. `return step(\`${method} ${path}\`, async () => { ... })` wraps the call in an **Allure step** (from `allure-js-commons`).
4. `res = await exec()` runs the actual Playwright call (the `exec` callback). On a **connection error** it logs and calls `test.skip(true, reason)`. Any other error is re-thrown.
5. `const body = await res.json().catch(() => null)` means a non-JSON body becomes `null` instead of crashing.
6. `Logger.response(...)` records the response. A status `>= 500` is always printed to the console.
7. The latest log entry is attached to the running test (`test.info().attach`) and marked `attached = true`, so it isn't attached twice later.
8. Returns `{ status, body, raw }`.

The public verbs (`get/getAs/post/patch/put/delete`) just build the headers and call `perform` with the right Playwright method. `getAs<T>` returns `body: T` (for endpoints **without** the `data` envelope, e.g. balance and history).

**Interactions.** Imports `ENV`, `Logger`, the `ApiResponse` model, `test` (for skip/info) and `step`. It is extended by 13 services.

**Run.** It is used by every test. Watch its logs with `VERBOSE=true`.

**Debug.**
- A test is skipped with "Connection timeout" → network problem, or the request took longer than 3 s. For slow endpoints, override the timeout like `WithdrawMoneyService` does (`protected override requestTimeoutMs = 60_000`).
- `res.body` is `null` → the server returned non-JSON (HTML error page, empty body). Look at `res.raw.text()`.

**Extend.** Add cross-cutting behaviour here, for example a header for all calls, or response-time measurement:
```ts
const t0 = Date.now(); res = await exec(); const ms = Date.now() - t0;
Logger.info(`${method} ${path} took ${ms}ms`);
```

**✍️ Exercise.** Why is `perform` `private` and not `protected`?
<details><summary>Answer</summary>Subclasses should customise behaviour only through the intended extension points (`headers`, `beforeRequest`, `requestTimeoutMs`). Logging, skipping and attaching must stay uniform.</details>

---

## 11.2 `src/core/Logger.ts`

**Purpose.** It buffers every request/response as **entries** for the report and optionally prints them to the console.

**Concepts.** Static class members, interfaces, rest parameters (`...args`), `flatMap`, JSON pretty-printing.

**Line by line.**
- `private static _entries: LogEntry[] = []` holds one entry per request→response cycle (`label`, `lines`, `attached?`).
- `record(lines, level)` appends the lines to the **latest** entry. It prints to the console **only if** `ENV.verbose`. Storage happens regardless, so the report never loses data.
- `testStart(title)` clears the buffer and opens a "TEST:" entry. `testEnd` adds "TEST DONE [STATUS]".
- `request(method, url, headers, payload?)` opens a new entry labelled `METHOD url`. For GET the payload is shown as "Params", otherwise as "Payload".
- `response(status, ...)` appends `→ status` to the entry label, so the collapsed attachment shows the status code.
- `info(...args)` / `error(...args)` work like console.log/console.error: each creates its own entry.

**Interactions.** Called by BaseApiClient, flows, AccountPool and validators. It is read by `attachApiLogs` in apiFixtures.

**Debug/extend.** ⚠️ Headers are logged **in full**, including `Authorization` tokens and `auth_secret`. 💡 Mask sensitive headers in `request()` before storing them, for example by replacing them with `***`.

---

## 11.3 `src/fixtures/apiFixtures.ts`

**Purpose.** It defines the project's `test` object: worker login, all services/flows as injectable fixtures, recipient login, and automatic Allure labelling and logging.

**Concepts.** `test.extend`, generics, worker vs test scope, auto fixtures, closures, Map caching, try/finally, path manipulation, regex.

**Line by line (key parts).**
```ts
export { expect } from '@playwright/test';          // re-export so specs import both from one place
export async function attachApiLogs(testInfo) {     // flush entries not attached inline (e.g. from hooks)
```
```ts
const CATEGORY_BY_DIR = { payment: 'Make Payment' };                          // name overrides
const FEATURE_BY_DIR  = { requestPaymentSdk: 'Request Payment SDK', requestPaymentWeb: 'Request Payment WEB' };
function titleCaseFromDirName(d) { return d.replace(/([a-z0-9])([A-Z])/g, '$1 $2').replace(/^[a-z]/, c => c.toUpperCase()); }
// 'sendMoney' → 'Send Money'
```
```ts
const recipientSlugCache = new Map<string, Promise<string>>();   // per-worker cache of findReceiver
async function resolveRecipientSlug(memberService, mobile) {
  const cached = recipientSlugCache.get(mobile); if (cached) return cached;
  const lookup = (async () => { ...findReceiver...; throw on failure })();   // an IIFE that returns a Promise
  lookup.catch(() => recipientSlugCache.delete(mobile));          // don't cache failures
  recipientSlugCache.set(mobile, lookup);
  return lookup;
}
```
**The `auth` worker fixture**:
```ts
auth: [async ({ playwright }, use, workerInfo) => {
  for (let attempt = 0; attempt < allAccounts.length; attempt++) {
    const account = claimAccount(allAccounts, workerInfo.workerIndex + attempt);   // lock an account
    const request = await playwright.request.newContext({ baseURL: ENV.baseURL, ... });  // own context
    try {
      const result = await new AuthFlow(new AuthService(request)).fullLogin({ mobile, pin });
      ...; break;                                   // success: stop trying
    } catch (e) {
      if (e instanceof LoginRateLimitedError) lockAccountForCooldown(account.mobile);   // skip this one
      else { releaseAccount(...); throw e; }        // a real failure: stop
    } finally { await request.dispose(); }          // the token outlives the context
  }
  ...
  try { await use(authResult); }                    // ← all tests of this worker run here
  finally { activeWorkerAccount = null; releaseAccount(claimedMobile, claimedIndex); }
}, { scope: 'worker' }],
```
**Test fixtures:**
- `testUser` is the pooled account matching `auth.mobile` (it provides the PIN).
- `recipientUser` claims **another** pool account (excluding the sender) for the duration of the test.
- `recipientSlug` resolves it through the cache.
- `merchant` = `{ mobile: MERCHANT.active_brick_terminal_number }`.
- `authToken` / `deviceId` are derived from `auth`.
- Every `xxxService` = `new XxxService(request, authToken, deviceId)`. `autoPaymentService` and `customerCX` get only `request`, because they use different authentication.
- Every `xxxFlow` = `new XxxFlow(service[, memberService])`.
- `recipientAuth` performs a second full login as the receiver in its own context (via `loginWithPooledAccount`), plus `recipientMemberService` / `recipientTransactionService` / `recipientTransactionFlow`.

**`_testLogger` (auto):** it starts the Logger, derives Allure labels from the file path (`tests/<category>/[<feature>/]<file>`; a file name ending in `Negative` gives suite "Negative"; describe titles give the subSuite), then after the test attaches "00 Logged-in account", calls `Logger.testEnd` and flushes the remaining logs.

**Interactions.** It imports almost every service and flow, plus AccountPool, userFixtures and Logger. It is imported by every spec and validator.

**Debug.**
- "AccountPool: every account is either in use or rate-limited" → too many workers, or stale locks (delete `test-data/.lock-*` or keep `DELETE_LOCK_USERS=true`).
- A test hangs at start → the worker login is slow or rate-limited. Check the "Worker N claimed/skipped account" info logs.

**Extend: add a fixture for a new service.**
```ts
// 1) type
type TestFixtures = { ...; billPaymentService: BillPaymentService; };
// 2) implementation
billPaymentService: async ({ request, authToken, deviceId }, use) => {
  await use(new BillPaymentService(request, authToken, deviceId));
},
```
**✍️ Exercise.** Why does the `auth` fixture dispose its request context but keep using the token?
<details><summary>Answer</summary>A token is just a string, valid server-side. Each test's services use their own per-test `request` and send that token in the header, so the login context is no longer needed.</details>

---

## 11.4 `src/fixtures/userFixtures.ts` and `test-data/`

**Purpose.** It imports JSON test data and gives it TypeScript types.

```ts
import users from '../../test-data/users.json';     // resolveJsonModule
export interface TestUser { mobile: string; pin: string; }
export interface TestRecipient extends TestUser { user_slug: string; auto_pay_token: string; }
export const TEST_USERS = users as { primary_account: TestUser[]; recipient: TestRecipient; ... };
export const MERCHANT = merchant as { ...; auto_payment: Record<string, AutoPaymentMerchantKeys>; };
```
| File | Contents (structure only) | Used by |
|---|---|---|
| [users.json](../../test-data/users.json) | `primary_account[60]`, `status_change_numbers[13]`, `insufficient_balance_user[4]`, single special users (blocked, suspended, permanently_blocked, nid_unverified, transaction_not_ready, max_holding_balance), `recipient` (pre-tokenized) | fixtures, many specs |
| [merchant.json](../../test-data/merchant.json) | terminal numbers, SDK/WEB/refund/blocked merchant keys, `auto_payment.merchant_0..2` RSA/AES keys | payments specs, auto-payment |
| [cardInfo.json](../../test-data/cardInfo.json) | sandbox Visa/Mastercard | AddMoneyFlow |
| [limitAndFee.json](../../test-data/limitAndFee.json) | limit-profile **codes** per service (daily/monthly × amount/count) | limit negatives |
| [withdrawMoney.json](../../test-data/withdrawMoney.json) | MFS numbers, banks (SBT/NPSB/BEFTN) | withdraw specs |

⚠️ `as {...}` is an unchecked cast. If the JSON lacks a field, TS won't notice. Keep the JSON and the types in sync.

**Extend.** Add a new pool: put `"high_balance_user": [{...}]` in users.json, then add `high_balance_user: TestAccount[]` to the cast.

---

## 11.5 `src/config/endpoints.ts`

Covered in Modules 02.21 and 06.4. Remember these access patterns:
```ts
ENDPOINTS.sendMoney.invoice                       // static
ENDPOINTS.requestPayment.v2.confirm               // versioned
ENDPOINTS.autoPayment.preauth[version].capture    // versioned with a variable
ENDPOINTS.transactions.detail(invoiceId)          // path param
ENDPOINTS.withdrawMoney.mfs.verify('nagad')       // path param
ENDPOINTS.payweb.consumedLimit(slug, code, for, type)   // absolute admin URL + query
```
`as const` on the export makes the whole object readonly.

---

## 11.6 `src/utils/AccountPool.ts`

**Purpose.** It makes sure that no account is used by two processes at once, and it excludes rate-limited accounts.

**Functions:**
| Function | What it does |
|---|---|
| `lockPath(mobile)` | `test-data/.lock-<mobile>` |
| `isProcessAlive(pid)` | `process.kill(pid, 0)`; throws if the process doesn't exist |
| `readLock(lp)` | parse JSON or `null` |
| `tryAcquire(mobile)` | `writeFileSync(..., {flag:'wx'})`. If the file exists: rate-limited → no; live owner → no; dead owner → reclaim |
| `claimAccount(accounts, workerIndex)` | start at `workerIndex % n`, try, else jump by `random(1..10)`, visiting each index at most once (`visited` Set) |
| `releaseAccount(mobile, idx)` | delete the lock, **unless** it is marked rateLimited |
| `lockAccountForCooldown(mobile)` | overwrite with `{rateLimited:true}` (excluded until the next run) |
| `sweepExpiredLocks()` | at startup: delete rateLimited locks and locks of dead processes |

Note `((workerIndex % n) + n) % n`: it keeps the index non-negative even for a negative input.

**✍️ Exercise.** A run crashed (Ctrl+C). What happens to the lock files on the next run?
<details><summary>Answer</summary>`globalSetup` → `sweepExpiredLocks()` finds locks whose PID is no longer alive and deletes them. `tryAcquire` would also reclaim them individually.</details>

---

## 11.7 Auth: `AuthService.ts` and `AuthFlow.ts`

**AuthService** ([file](../../src/services/auth/AuthService.ts)) has one method per endpoint:
| Method | HTTP | Notes |
|---|---|---|
| `login(data)` | POST | `mobile` **or** `user_slug` + pin + device_id |
| `loginAndEnableBiometric` | POST | adds `purpose: 'bio_token'` → response has a `Biometric-Token` header |
| `validateOTP(data, challengeToken?, biometricToken?)` | PATCH | headers added only if given |
| `logout()` | POST | the bearer is the **refresh** token (`setToken(refresh)` first) |
| `biometricLogin` | POST | `biometric` = a signed JWT |
| `updateBiometricStatus(data, biometricToken?)` | PATCH | `auth_type: 'bio_token'` (header) or `'pin'` (PIN in the body) |
| `biometricSettings()` | GET | |
| `resendOtp(challengeToken)` | PATCH | reused by money flows too |

**AuthFlow** ([file](../../src/services/auth/AuthFlow.ts)):
```ts
async fullLogin(credentials) {
  const deviceId = generateDeviceId();                          // new device → 2FA guaranteed
  const login = await this.authService.login({ ...credentials, device_id: deviceId });
  if (login.status === 429 && code === WTMR429) throw new LoginRateLimitedError(mobile);
  if (login.status !== 401 || code !== 'W2FAR401') throw new Error('Unexpected login response ...');
  const challengeToken = login.raw.headers()['x-challenge-token'] || ...;
  const otpValidate = await this.authService.validateOTP({ challenge_code: getOtp(mobile), trust_this_device: true }, challengeToken);
  ... checks ...
  return { accessToken, refreshToken, userSlug, mobile, name, deviceId };
}
```
`loginWithPooledAccount(request, accounts, preferredIndex)` = claim → 200 ms stagger → fullLogin. On a rate limit it applies the cooldown and tries the next account. It returns `{ session, account, release }`, and **the caller must call `release()` in `finally`**.

**Spec:** [auth.spec.ts](../../tests/auth/auth.spec.ts) has 4 tests (OTP login, trusted device skips 2FA, user_slug login, the biometric round trip). [authNegative.spec.ts](../../tests/auth/authNegative.spec.ts) has 18 (field validation, wrong credentials, blocked/suspended accounts, OTP errors, retries).

**✍️ Exercise.** Write the order of calls in "Skips 2FA when logging in again from a trusted device".
<details><summary>Answer</summary>login (new device) → 401 challenge → validateOTP(trust_this_device: true) → setToken(refresh) → logout → login again with the **same deviceId** → 200 session directly.</details>

---

## 11.8 `MemberService.ts` and `member.type.ts`

Customer profile/lookup endpoints: `findReceiver`, `findMerchant`, `getWalletBalance` (**getAs**, bare body), `get2Fa`, `getNotifications`, `getNotificationCount`, `getNotificationPopups`, `getThemes`, `getLimit`, `getTrustedMerchantList`, `unauthorizeTrustedMerchant` (DELETE with a path param).

`change2Fa(status, mobile?)`, line by line:
```ts
const current = await this.get2Fa();                       // { send_money: true, top_up: true, ... }
const updated = Object.keys(services).reduce((acc, key) => {
    acc[key as keyof TwoFaResponse] = status; return acc;  // set EVERY service to `status`
}, {} as TwoFaResponse);
const patch = await this.patch(ENDPOINTS.member.twoFa, { service_map: updated });   // asks for a challenge
const challengeToken = patch.raw.headers()['x-challenge-token'];
return this.post(ENDPOINTS.member.twoFaConfirm, { challenge_code: getOtp(mobile) }, { 'X-Challenge-Token': challengeToken });
```
Changing a security setting itself needs an OTP. That is why it takes two calls.

`member.type.ts` highlights: `LimitV2Response = Partial<Record<LimitService, ServiceLimit>>`, and `LimitBucket.amount: number | null` (null means "no ceiling").

---

## 11.9 Send Money

Files: [SendMoneyService.ts](../../src/services/sendMoney/SendMoneyService.ts), [SendMoneyFlow.ts](../../src/services/sendMoney/SendMoneyFlow.ts), specs [sendMoney.spec.ts](../../tests/sendMoney/sendMoney/sendMoney.spec.ts) (10) and [sendMoneyNegative.spec.ts](../../tests/sendMoney/sendMoney/sendMoneyNegative.spec.ts) (106). `groupSendMoney/*.spec.ts` are **placeholders** (`test.skip`, the feature is not implemented).

- Service: `createInvoice`, `confirm` (pin **or** biometric), `verifyOtp` (moves `challenge_token` from the body to a header with rest destructuring), `createConfirmedInvoice` (a convenience helper for negative OTP tests).
- Flow: `executeWithPinAndOtp(params)` (find receiver if no slug → invoice → confirm → if `401 W2FAR401` verify OTP, else if `200` done, else throw) and `successTheInvoice(invoiceId, mobile, pin)` (finish an existing invoice).
- Positive tests show: the mechanics, 2FA off (with `finally` re-enable), resend OTP, a full e2e (balances on both sides, history on both sides, details on both sides, limits, notifications), refund e2e (reversal on both sides), themes and popups.
- Negative tests: a helper `withStatusChangeReceiver` suspends a receiver mid-test and always restores it. Limits are applied through `LimitService`. Biometric negatives use `loginWithPooledBiometricAccount`.

**Run:** `npx playwright test tests/sendMoney -g "OTP is required"`.
**✍️ Exercise:** Use `sendMoneyFlow` to send 1500 to `recipientUser` and assert `otpRequired === true`.
<details><summary>Solution</summary>

```ts
test('send 1500', async ({ sendMoneyFlow, recipientUser, testUser, auth }) => {
  const r = await sendMoneyFlow.executeWithPinAndOtp({ receiverPhone: recipientUser.mobile, amount: 1500, pin: testUser.pin, senderMobile: auth.mobile });
  expect(r.otpRequired, 'OTP was required').toBe(true);
});
```
</details>

---

## 11.10 Top Up

Files: [TopUpService.ts](../../src/services/topUp/TopUpService.ts) (`getOperatorStatus`, `getRecent`, `createInvoice` with `operator`/`operator_type` and an optional package `id`, `confirm`, `verifyOtp`), [TopUpFlow.ts](../../src/services/topUp/TopUpFlow.ts), [TopUpPackageService.ts](../../src/services/topUp/TopUpPackageService.ts) (a **different host**, the wave API, with `auth_key/auth_secret` headers set by overriding `headers()`).

Domain rules captured by the tests: recharging **your own** number settles without OTP; another number needs PIN + OTP; prepaid range 2000–100000 poysha, postpaid 1000–100000; no cents; Teletalk is inactive. Package purchase uses the package's `amount_to_pay` and `id`. Specs: [topUp.spec.ts](../../tests/topUp/topUp.spec.ts) (18) and [topUpNegative.spec.ts](../../tests/topUp/topUpNegative.spec.ts) (100). There is an e2e for a failed top-up that auto-refunds (`STFUR400`).

---

## 11.11 Make Payment and Request Payment (SDK/WEB)

- [MakePaymentService.ts](../../src/services/makePayment/MakePaymentService.ts): `createInvoice({amount, merchant_id, terminal_id})`, `confirm`, `verifyOtp`, and **`sdkPost(url, headers, data)`**: a raw call that sends only the given headers (merchant keys + flow tokens), logs through the Logger, and returns response headers. It is **not** wrapped in an Allure step and has no 3 s timeout.
- [MakePaymentFlow.ts](../../src/services/makePayment/MakePaymentFlow.ts): findMerchant → invoice → confirm → (OTP).
- [makePayment.spec.ts](../../tests/payment/makePayment/makePayment.spec.ts): `randomPaymentAmount()` avoids duplicate rules. Biometric payment walks the pool until `bio_data.is_bio_possible`, then confirms with a JWT carrying `invoice_reference`. There are two refund paths (merchant portal session + confirm, and backoffice).
- Request Payment SDK ([spec](../../tests/payment/requestPaymentSdk/requestPaymentSdk.spec.ts)): merchant create (gets a `Payment-Reference-Token` header) → customer confirm (phone + PIN in the body) → verify OTP → merchant capture. Both v1 and v2. Refund uses dedicated merchant credentials.
- Request Payment WEB ([spec](../../tests/payment/requestPaymentWeb/requestPaymentWeb.spec.ts)): create returns `redirect_url` → **a browser** completes checkout via `completeWebCheckoutFlow(page, url, mobile, pin, options)` → capture.

---

## 11.12 Add Money (cards + 3-D Secure in a browser)

- [CardEncryption.ts](../../src/utils/CardEncryption.ts): `encryptCardInfo(obj)` uses `crypto.publicEncrypt` with RSA-OAEP-SHA256 and a fixed sandbox public key → base64.
- [AddMoneyService.ts](../../src/services/addMoney/AddMoneyService.ts): validateCard, createInvoice, addFundAndTokenize, createInvoiceForSavedCard, verifySavedCard, listFundSources (**v2**), deleteFundSource (**v1**).
- [AddMoneyFlow.ts](../../src/services/addMoney/AddMoneyFlow.ts): constants per brand (`Record<CardBrand, ...>`), `last4Digits` (strips non-digits), `validateCardWithRetry` (on `SSFSAE422` "already exists" it deletes the old fund source and retries once), `addNewCard`, `createAndVerifySavedCardInvoice`, `hasWalletBalanceIncreasedSince`.
- [PartnerWebPage.ts](../../src/utils/PartnerWebPage.ts): browser automation of the bank's 3DS page.
  - `completeMastercardFlow`: goto → wait for the ACS host **or** a `status` param → select `AUTHENTICATED` → submit → wait for the final redirect → read `status=ACCEPTED`.
  - `completeVisaFlow`: DDC page → Cardinal step-up → OTP `1234` inside an **iframe** (`page.frameLocator('iframe')`), with a list of fallback selectors (`findFirstVisible`).
  - On failure: `logStepFailure` attaches the error text plus a screenshot, then **re-throws**. A timeout while waiting only warns.
- Spec [addMoney.spec.ts](../../tests/addMoney/addMoney.spec.ts): since the redirect status isn't always reliable, `resolveChallengeResult` falls back to "did the balance increase?".

---

## 11.13 Auto Payment (tokenization, direct debit, preauth)

**The protocol** (merchant-side, encrypted):
```mermaid
sequenceDiagram
    participant M as Test as merchant
    participant I as webhook.site inbox
    participant P as PayBE
    M->>I: CallbackInbox.create() → callbackUrl
    M->>P: initToken {call_back_url, unique_request_id}  (encrypted)
    P-->>M: {session_id}
    M->>P: customerInitToken {mobile, pin: RSA-encrypted} + X-Session-Id/Device-Id
    P-->>M: 401 W2FAR401 + X-Challenge-Token
    M->>P: validateOtp {challenge_code}
    P-->>I: async POST encrypted {temporary_token}
    M->>I: poll waitForRequest()
    M->>P: getWalletToken {temporary_token, deauth_call_back_url}
    P-->>M: {token, customer_slug}
    M->>P: preauthEligibility / directDebitC2B / preauth create→capture|release / status
    M->>P: deleteWalletToken (cleanup)
```
Files:
- [TokenizationCrypto.ts](../../src/utils/TokenizationCrypto.ts): DER keys (`createPrivateKey({format:'der', type:'pkcs1'})`), RSA PKCS#1 v1.5 sign/verify/encrypt/decrypt, AES-256-CBC.
- [TokenizationFlow.ts](../../src/services/autoPayment/TokenizationFlow.ts): `prepareKeySharingRequest`, `processKeySharingResponse`, `encryptPin`, `prepareRequestData` (encrypt + sign), `processResponseData` (decrypt + verify + parse).
- [AutoPaymentService.ts](../../src/services/autoPayment/AutoPaymentService.ts): overrides `headers()` (no bearer), `appHeaders`, `appAesHeaders`, `postEncrypted` (decrypts only on 200, because errors are plain JSON).
- [AutoPaymentFlow.ts](../../src/services/autoPayment/AutoPaymentFlow.ts): `TOKENIZATION_PIN_CIPHERTEXT` (a pre-computed encrypted PIN), `tokenizeWithPooledAccount` (skips accounts already tokenized, `WDTR409`), `tokenizeAccount(mobile)`, `checkEligibility`, `directDebit`, `createPreauth` (returns `merchantOrderId`, because the API doesn't echo it), `capturePreauth`/`releasePreauth` (v2 **requires** `merchant_order_id`), `checkStatus`, `cleanup`.
- [CallbackInbox.ts](../../src/utils/CallbackInbox.ts): uses a third-party service (webhook.site). If it's down, these tests fail. 💡 A self-hosted inbox would remove the dependency.
- Specs: directDebit (3) and its negatives (7), preauthPayment (12, v1 + v2), negatives (8), tokenizationHandshake (1, skips on `WDKF409`).

---

## 11.14 Withdraw Money (bank + MFS)

[WithdrawMoneyService.ts](../../src/services/withdrawMoney/WithdrawMoneyService.ts) has a 60 s timeout override. Bank: `createBankInvoice` (returns **201**), `createBankInvoiceFromSavedSource`, `confirmBank`, `verifyBankOtp`. Fund-source CRUD. Bank discovery: `getBanksList` → `getBankDistricts` → `getBankBranches` (gives `routing_no` for BEFTN). MFS: `getMfsList` → `createMfsInvoice(mfsCode, {..., save_number})` → `confirmMfs` → `verifyMfsOtp`.
Responses differ per channel, so the validators get options: `assertCreateInvoiceSuccess(res, amt, { expectedStatus: HTTP.CREATED, checkNetworkCode: false })`.
Specs: [bank.spec.ts](../../tests/withdrawMoney/bank/bank.spec.ts) (13: SBT/NPSB/BEFTN, beneficiary CRUD) and [mfs.spec.ts](../../tests/withdrawMoney/mfs/mfs.spec.ts) (6: Nagad, mCash, Upay). There are no negative withdraw specs yet (💡).

---

## 11.15 Transactions

[TransactionService.ts](../../src/services/transaction/TransactionService.ts): `transactionHistory(params)` drops undefined filters with `Object.fromEntries(Object.entries(filters).filter(([, v]) => v !== undefined))` and defaults `page=1, per_page=10`. `getInvoice(invoiceId)`.
[TransactionFlow.ts](../../src/services/transaction/TransactionFlow.ts): `getHistory`, `getInvoiceDetail`, `findByInvoiceId(id, chargeType?)`.
Model: [Transactions.ts](../../src/models/Transactions.ts), with optional per-type sub-objects (`send_money?`, `top_up?`, …).
⚠️ History searches only the **first 10 rows**. In a busy account a row could fall off page 1. 💡 Filter by `trx_id`/`txn_type`, or page through results.

---

## 11.16 Payweb admin services

All three override `headers()` to drop customer auth and send `auth_key`/`auth_secret` per call:
- [CustomerCXService.ts](../../src/services/payweb/CustomerCXService.ts): `getCustomerDetails(phone)`, `changeCustomerStatus(slug, status, reason)`, `restoreActive(slug)` (logs on failure instead of swallowing it).
- [BackofficeService.ts](../../src/services/payweb/BackofficeService.ts): `refundTransaction(invoiceId)`, merchant refund (`searchMerchantTransactions` → `createMerchantRefundSession` → read the `session-token` header → `confirmMerchantRefund`), `fundTransferToCustomer` / `ToMerchant` (top up balances for tests).
- [LimitService.ts](../../src/services/payweb/LimitService.ts): `applyLimit`, **`withLimit`** (try/finally), `removeLimit`, `createLimitProfileMapping`, getters for rules and consumption.

They are not fixtures (except customerCX). Specs construct them: `new BackofficeService(request)`.

---

## 11.17 Validators and apiAssertions

| File | Methods | Use when |
|---|---|---|
| [apiAssertions.ts](../../src/utils/apiAssertions.ts) | `expectApiError(res, {status, code, title?, field?, message?})` | **every** negative check |
| [TransactionFlowValidator.ts](../../src/validators/TransactionFlowValidator.ts) | `assertCreateInvoiceSuccess`, `assertTwoFaRequired` (returns the token), `assertConfirmSuccess`, `assertConfirmResponse` (branches itself), `assertVerifyOtpSuccess`, `assertResendOtpSuccess`, `assertBalanceDebitedAtLeast/Exactly`, `assertBiometricEligible`, `assertCaptureSuccess` | each step of the money contract |
| [TransactionValidator.ts](../../src/validators/TransactionValidator.ts) | `assertInvoiceDetail`, `assertTransactionDetail(service, id, options)`, `assertTransactionType(...)`, `assertCommonItem`, `assertServiceBased` + per-type helpers | after a transaction |
| [LimitValidator.ts](../../src/validators/LimitValidator.ts) | `hasIncreasedConsumption`, `assertConsumedDelta(before, after, delta, {exact, label})` | limits |
| [NotificationValidator.ts](../../src/validators/NotificationValidator.ts) | `beforeCheckNotifications`, `checkNotifications(member, checks, {timeout, intervals})`, template→regex | notifications |
| [CommonValidator.ts](../../src/validators/CommonValidator.ts) | `assertFindMerchantSuccess`, `assertFindReceiverSuccess` (both **return** IDs) | lookups |

**`expectApiError`, line by line:**
```ts
expect(res.status, `HTTP status is ${expected.status}`).toBe(expected.status);
expect(res.body.code, `Error code is ${expected.code}`).toBe(expected.code);
const expectedTitle = expected.title ?? ERROR_TITLES[expected.code];      // auto title lookup
if (expectedTitle !== undefined) expect(res.body.title, ...).toBe(expectedTitle);
if (expected.field) { /* exact message if given, else just present */ }
else if (expected.code === ERROR_CODES.INVALID_DATA) { /* at least one field in errors */ }
```
`Pick<ApiResponse<T>, 'status' | 'body'>` lets the `sdkPost` result (which has no `raw`) be passed in too.

**Notification template matching:** `'Successfully sent BDT $amount to $receiver_number.'` → escape regex characters → replace `$word` with `.+?` (or a named group `(?<amount>[\d,]+\.\d{2})`) → `^...$`. The code is derived from the `i=` parameter in `icon_url`, because `type` is unreliable.

---

## 11.18 Small utilities

| File | Key content |
|---|---|
| [dataGenerator.ts](../../src/utils/dataGenerator.ts) | `generateDeviceId` (randomBytes(16) hex), `getOtp`, `randomAmount`, `randomBeneficiaryName`, `randomElement<T>`, `randomDigits` |
| [JwtGeneratorService.ts](../../src/utils/JwtGeneratorService.ts) | `generateToken(mobile, deviceId, privateKey, ttl=240s, extraClaims)` → RS256 JWT with no library |
| [AllureReport.ts](../../src/utils/AllureReport.ts) | `attachText`, `attachScreenshot`, wrapped in try/catch for "no running test" |
| [CallbackInbox.ts](../../src/utils/CallbackInbox.ts) | `create` (a private constructor + static factory pattern), `waitForRequest`, `dispose` |

---

## 11.19 Constants

| File | Contains |
|---|---|
| [statusCodes.ts](../../src/constants/statusCodes.ts) | `HTTP` |
| [errorCodes.ts](../../src/constants/errorCodes.ts) | `RESPONSE_CODES`, `ERROR_CODES` (~130), `ERROR_TITLES`, `PER_TXN_LIMIT_TITLES`, `RECEIVER_PER_TXN_LIMIT_TITLES`, `VALIDATION_MESSAGES` |
| [transactionTypes.ts](../../src/constants/transactionTypes.ts) | `TRANSACTION_TYPES`, `CHARGE_TYPES`, `CUSTOMER_TRANSACTION_DISPLAY_NAMES` (debit/credit labels) |
| [transactionStatus.ts](../../src/constants/transactionStatus.ts) | `TX_STATUS`, `ACCOUNT_STATUS` + types |
| [notificationTemplates.ts](../../src/constants/notificationTemplates.ts) | `NOTIFICATION_TITLE_TEMPLATES` (empty string = unknown template → only non-empty is checked) |
| [otp.ts](../../src/constants/otp.ts) | `EXPIRY_SECONDS: 60`, `RESEND_TIMEOUT_SECONDS: 10` |
| [tags.ts](../../src/constants/tags.ts) | `TAGS` (unused) |

Rule: **never** write `422` or `'SID422'` in a test. Use `HTTP.UNPROCESSABLE` / `ERROR_CODES.INVALID_DATA`.

---

## 11.20 Reporting scripts and `allurerc.mjs`

- [allurerc.mjs](../../allurerc.mjs) (ES module, `export default defineConfig`): report name, `output: ./reports/allure-report`, plugin `awesome` with `groupBy: parentSuite, suite, feature, subSuite`. The comment explains why the `classic` plugin is avoided.
- [archive-report.js](../../scripts/archive-report.js): copies the report to `reports/archive/<YYYYMMDD-HHMMSS>/`, injects a "← Previous Reports" link before `</body>`, writes `runs.html` (newest first) and `index.html` (a meta-refresh redirect to the latest).
- [open-archived-report.js](../../scripts/open-archived-report.js): with no argument it lists reports. `npm run allure:archive:open -- 2` opens the 2nd newest via `execFileSync(allureBin, ['open', dir])`.

---

## 11.21 Tour of the spec files

| Spec | Tests | Highlights |
|---|---|---|
| auth/auth | 4 | beforeAll login, trusted device, biometric JWT |
| auth/authNegative | 18 | field validation, account states, OTP errors |
| sendMoney/sendMoney | 10 | full e2e + refund on both sides, themes |
| sendMoney/sendMoneyNegative | 106 | find member, invoice, PIN, OTP, biometric, resend |
| sendMoney/groupSendMoney (×2) | 1+1 | placeholders (skipped) |
| topUp/topUp | 18 | self vs other number, packages, recent list, refunds |
| topUp/topUpNegative | 100 | ranges, cents, operator, types |
| payment/makePayment | 8 | biometric, cashback, 2 refund paths |
| payment/makePaymentNegative | 79 | concurrent confirm, PIN lock |
| payment/requestPaymentSdk | 14 | v1/v2 × service code, refund |
| payment/requestPaymentSdkNegative | 41 | |
| payment/requestPaymentWeb | 5 | browser checkout |
| payment/requestPaymentWebNegative | 18 | `toBeDisabled`/`toBeVisible` on the checkout page |
| payment/autoPayment/* | 31 | tokenization, direct debit, preauth v1/v2 |
| addMoney/addMoney | 6 | Visa/Master new + saved, 3DS |
| addMoney/addMoneyNegative | 48 | card validation boundaries |
| withdrawMoney/bank | 13 | SBT/NPSB/BEFTN, beneficiary CRUD |
| withdrawMoney/mfs | 6 | Nagad/mCash/Upay |
| **Total** | **527** | |

---

## 11.22 Capstone: add a brand-new endpoint end to end

Scenario: the backend adds `GET /api/v1/member/notification/settings` that returns `{ data: { push: boolean, sms: boolean } }`.

1. **Config:** add `"notificationSettings": "api/v1/member/notification/settings"` under `endpoints.member` in `staging.json`. (Match the format of the existing paths, which you can see in the file.) `ENDPOINTS.member` spreads all member keys, so it is exposed automatically.
2. **Types:** in `member.type.ts`:
   ```ts
   export interface NotificationSettings { push: boolean; sms: boolean; }
   ```
3. **Service:** in `MemberService`:
   ```ts
   getNotificationSettings() { return this.get<NotificationSettings>(ENDPOINTS.member.notificationSettings); }
   ```
4. **Test** (new describe in a member/notification spec, or a new folder `tests/member/`, which becomes the Allure parent "Member" automatically):
   ```ts
   import { expect, test } from '@fixtures/apiFixtures';
   import { HTTP } from '@constants/statusCodes';
   test('Returns notification settings', { tag: ['@regression', '@smoke'] }, async ({ memberService }) => {
     const res = await test.step('Get settings', () => memberService.getNotificationSettings());
     expect(res.status, 'Returns 200 OK').toBe(HTTP.OK);
     expect(typeof res.body.data.push, 'push is boolean').toBe('boolean');
     expect(typeof res.body.data.sms, 'sms is boolean').toBe('boolean');
   });
   ```
5. **Negative:** call it with no token (`new MemberService(request)`) → `expectApiError(res, { status: HTTP.UNAUTHORIZED, code: ERROR_CODES.ACCESS_TOKEN_REQUIRED })`. Verify the real code first.
6. **Run:** `npx playwright test tests/member --retries=0`. Then check the HTML report attachments.
7. **Commit** on a branch, open a Merge Request (Module 09).

➡️ **Next:** [Module 12 — Professional Skills](12-professional-testing-skills.md)
