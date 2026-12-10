# Module 07 — Advanced API Automation Testing

> **Previous:** [Module 06](06-project-architecture.md) · **Next:** [Module 08 — Node.js, npm & Configuration](08-nodejs-and-npm.md)
>
> Legend: **✅ Implemented** · **🟡 Partial** · **💡 Recommended (not in the repo)**

| # | Technique | Status |
|---|---|---|
| 7.1 | Test design (positive / negative / e2e split) | ✅ |
| 7.2 | Reusable request methods | ✅ |
| 7.3 | Dynamic test data | ✅ |
| 7.4 | Data-driven & parameterized tests | ✅ |
| 7.5 | API chaining | ✅ |
| 7.6 | Token management & account pooling | ✅ |
| 7.7 | Schema validation | 🟡 manual |
| 7.8 | Contract testing | 💡 |
| 7.9 | Negative strategy, BVA, equivalence partitioning | ✅ |
| 7.10 | Side-effect validation (balance, limits, history, notifications) | ✅ |
| 7.11 | Database validation | 💡 not supported (API-level only) |
| 7.12 | Dependency management, cleanup, isolation | ✅ |
| 7.13 | Flaky-test prevention | ✅ |
| 7.14 | Optimization | 🟡 |
| 7.15 | Performance testing | 💡 |
| 7.16 | Security testing | 🟡 |
| 7.17 | Encryption-protocol testing | ✅ |

---

## 7.1 Test design ✅
Each feature has three tiers:
1. **Mechanics tests**: one path through the contract (`invoice → confirm → verify`), tagged `@sanity/@smoke`.
2. **End-to-end tests** (`@e2e`): the same action plus every **side effect** (balance, history, invoice detail, limits, notifications, refund reversal).
3. **Negative tests** (`*Negative.spec.ts`), grouped by step: `1. Find Member`, `2. Create Invoice`, `3. Confirm PIN`, `4. Verify OTP`, `5. Biometric`, `6. Resend OTP`.

## 7.2 Reusable request methods ✅
- All HTTP goes through [BaseApiClient.ts](../../src/core/BaseApiClient.ts) (`get/getAs/post/patch/put/delete`).
- Services override **only what differs**: `headers()` for admin/merchant auth, `requestTimeoutMs` for slow bank calls.
- `postEncrypted<TReq,TRes>()` hides encryption from callers (AutoPaymentService).

## 7.3 Dynamic test data ✅
| Generator | File | Why |
|---|---|---|
| `generateDeviceId()` (32 random hex chars) | dataGenerator.ts | each login looks like a new device → 2FA is triggered |
| `getOtp(mobile)` | dataGenerator.ts | staging OTP rule |
| `randomAmount(min,max)`, `randomPaymentAmount()`, `randomFundAmount()` | dataGenerator.ts / specs | avoid the backend's "same amount within 5 min" duplicate check |
| `randomBeneficiaryName()`, `randomDigits(n)`, `randomElement(list)` | dataGenerator.ts | withdraw beneficiaries / fabricated account numbers |
| `randomUUID()` | Node crypto | `merchant_order_id`, `unique_request_id`, `REF-<uuid>` |
| runtime discovery | bank.spec.ts | BEFTN `routing_no` found via bank → district → branch lookups |

## 7.4 Data-driven & parameterized tests ✅
- **Outer loops generate tests:** SDK `v1/v2 × with/without service code`, preauth `v1/v2`.
- **Inner loops = one test, many inputs:** invalid types `['1000', true, 1000.5]`, boundaries `['Test', 'A'.repeat(26)]`.
- **External data:** [test-data/limitAndFee.json](../../test-data/limitAndFee.json) maps services to backend limit-profile codes. [withdrawMoney.json](../../test-data/withdrawMoney.json) holds bank and MFS fixtures.

💡 For larger tables, keep cases in an array of `{ title, input, expected }` and generate `test(title, ...)` per row, so each case is reported separately.

## 7.5 API chaining ✅
See Module 04.10. Values pass through `test.step` return values or Flow return objects (`{ invoiceId, invoice, otpRequired, receiver }`).

## 7.6 Token management & the account pool ✅ ⭐
**Problem:** logging in many times trips the backend rate limit (`WTMR429`), and two workers using the same account corrupt each other's balance and limit assertions.

**Solution:** [AccountPool.ts](../../src/utils/AccountPool.ts) + [AuthFlow.ts](../../src/services/auth/AuthFlow.ts) + the `auth` worker fixture.

```mermaid
flowchart TD
    A[Worker starts, needs auth] --> B["claimAccount(pool, workerIndex + attempt)"]
    B --> C{"tryAcquire: create test-data/.lock-&lt;mobile&gt;<br/>with flag 'wx' (fails if it exists)"}
    C -- created --> D[fullLogin]
    C -- exists --> E{"lock owner alive?<br/>rate-limited?"}
    E -- dead owner --> F[reclaim stale lock] --> D
    E -- alive / rateLimited --> G["jump to index + random(1..10)"] --> C
    D -- 429 WTMR429 --> H["lockAccountForCooldown<br/>(write {rateLimited:true})"] --> B
    D -- OK --> I[use token for all tests in the worker]
    I --> J["teardown: releaseAccount (delete lock file)"]
    K["next run: global-setup sweepExpiredLocks()"] -.-> C
```
Key ideas:
- **Atomic file creation** (`fs.writeFileSync(lp, ..., { flag: 'wx' })`) means two processes can never both own an account.
- **Stale-lock recovery** with `process.kill(pid, 0)` (signal 0 only *checks* whether a process exists).
- **Random jumps** spread claims across the pool.
- **Dedicated pools** for special states: `insufficient_balance_user`, `status_change_numbers`, `blocked_user`, etc. ([users.json](../../test-data/users.json)).

## 7.7 Schema validation 🟡
**Today:** hand-written checks, e.g. `TransactionValidator.assertCommonItem` checks types and formats of every history row. TypeScript interfaces give **compile-time** shape only.

**💡 Recommended:** a schema library for runtime validation. Example with **zod** (it would need `npm i -D zod`):
```ts
import { z } from 'zod';
export const FindMemberSchema = z.object({
  name: z.string(),
  mobile: z.string().regex(/^01\d{9}$/),
  account_status: z.enum(['active', 'inactive', 'blocked']),
  user_slug: z.string().min(1),
  is_nid_verified: z.boolean(),
}).strict();                       // fail on unexpected extra fields
export type FindMember = z.infer<typeof FindMemberSchema>;   // one source for type + runtime check

// in a validator:
const parsed = FindMemberSchema.safeParse(res.body.data);
expect(parsed.success, JSON.stringify(parsed.error?.issues)).toBe(true);
```
Benefit: catches removed/renamed fields and type changes everywhere, not just the fields a test happens to read.

## 7.8 Contract testing 💡
**Contract testing** verifies that the provider (backend) still honours the agreement consumers rely on. The project already *behaves* like a consumer contract suite: `TransactionFlowValidator` encodes the money-movement contract, and the comments record "Confirmed live" behaviour. To formalise it:
- keep an **OpenAPI spec** and validate responses against it, or
- use consumer-driven contracts (e.g. Pact) with the backend team.

## 7.9 Negative strategy, BVA, equivalence partitioning ✅
- **Equivalence partitioning:** split inputs into classes that should behave the same: valid amount / zero / negative / over max / wrong type / null / missing. Test **one value per class**.
- **Boundary value analysis (BVA):** test at, just below and just above every limit (top-up `2000`/`100000`, postpaid min `1000`, `account_name` 5–25, `beneficiary_name` 3–20, card number length, CVV length `'12'`/`'12345'`).
- **State-based negatives:** blocked / suspended / permanently-blocked / NID-unverified users; PIN locked after repeated wrong PINs (`do…while` until `WUTL403`); OTP max retries; expired challenge tokens.
- **Limit negatives:** apply a tiny limit profile to the account through the admin API, then expect `CSDTLAE422` and the like:
  ```ts
  await limitService.withLimit(auth.userSlug, limitAndFee.limit.send_money.dailyAmount, async () => {
      const res = await sendMoneyService.createInvoice({ amount: 10000, receiver_slug: recipientSlug });
      expectApiError(res, { status: HTTP.UNPROCESSABLE, code: ERROR_CODES.DAILY_AMOUNT_LIMIT });
  });   // limit always removed afterwards (finally inside withLimit)
  ```
- **Pinning real behaviour:** some tests assert the *current* buggy behaviour (raw 500s) and say so in their title.

## 7.10 Side-effect validation ✅
An e2e test checks **everything a transaction changes**:

| Effect | How |
|---|---|
| Wallet balance | `getWalletBalance()` before/after; `assertBalanceDebitedExactly` (send money) or `…AtLeast` (make payment, because cashback may arrive) |
| Transaction history | `TransactionValidator.assertTransactionType(...)` finds the row by invoice ID **and** charge type, then checks type, display name and common fields |
| Invoice detail | `TransactionValidator.assertTransactionDetail(...)` checks amount, fee, status, refund state and per-type sub-object |
| Limits consumed | `getLimit()` before/after → `LimitValidator.assertConsumedDelta` |
| Notifications | `NotificationValidator.beforeCheckNotifications` (baseline) → `checkNotifications` polls the unread count, then matches the title against templates |
| Refund reversal | admin `BackofficeService.refundTransaction` → `expect.poll` until balance and limits equal the "before" snapshot |

## 7.11 Database validation 💡
There is **no database access** in this repo. All verification goes through APIs (customer APIs + payweb admin APIs such as `CustomerCXService.getCustomerDetails`). That is a sound choice for a black-box suite. Add DB checks only if the team needs to verify data the APIs don't expose, and then only with read-only credentials.

## 7.12 Dependencies, cleanup and isolation ✅
| Pattern | Example |
|---|---|
| `try { } finally { cleanup }` | restore 2FA, `releaseAccount`, `inbox.dispose()` |
| "with" helper that guarantees cleanup | `LimitService.withLimit(user, code, fn)` |
| logged (not swallowed) cleanup failure | `CustomerCXService.restoreActive(slug)` |
| start from a clean slate | e2e auto-payment tests un-authorise leftover trusted merchants first; AddMoneyFlow deletes an existing card fund source on `SSFSAE422` |
| exclude poisoned accounts | after a PIN-lock test: `lockAccountForCooldown(mobile)` |
| test-local logins | `loginWithPooledAccount(...)` when a test changes account state, so the shared worker account stays clean |

## 7.13 Flaky-test prevention ✅
| Cause of flakiness | Defence in repo |
|---|---|
| async backend updates | `expect.poll` with timeouts |
| parallel tests touching the same receiver | tolerant assertions (`toBeGreaterThan`, `exact: false`) |
| duplicate-transaction rules | random amounts |
| rate limits | pooling, caching, throttle |
| network blips | 3 s request timeout → **skip**; `retries: 1` |
| browser timing | `waitForURL` / `locator.waitFor` instead of sleeps; a selector fallback list (PartnerWebPage) |
| genuinely racy backend | assert only the invariant (concurrent confirm: "at least one succeeds") |
| stale notifications | baseline read + `read === false` check |

⚠️ Watch-outs: the fixed sleeps that remain (`OTP.RESEND_TIMEOUT_SECONDS`, the 1 s in NotificationValidator) are intentional. Don't add new ones.

## 7.14 Optimization 🟡
- ✅ Worker-scoped login (one per worker, not per test).
- ✅ Promise cache for `findReceiver`.
- ✅ Fixtures are lazy (only built when requested).
- 💡 `API_CALL_DELAY_MS` adds 200 ms per call locally. CI can set it to `0` if the rate limits allow.
- 💡 Many negative tests in one file share setup through `beforeAll`. More could do the same.

## 7.15 Performance testing 💡
Not implemented. Functional suites are the wrong tool for load. Options:
- A simple **latency guard** in functional tests: measure `Date.now()` around a call and `expect(ms).toBeLessThan(1500)`. Keep it generous to avoid flakiness.
- A real **load test** with **k6** or **Artillery** against staging, run separately from this suite.

## 7.16 Security testing 🟡
✅ Present: missing/invalid tokens (`WATR401`, `WTU401`), wrong PIN/OTP, PIN lock, OTP retry and resend limits, expired/invalid challenge tokens, blocked/suspended accounts, merchant credentials for a blocked merchant, unregistered RSA keys.
💡 Ideas: authorisation across users (user A reading user B's invoice detail), token tampering (change one character of the JWT signature), injection strings in `note`, oversize payloads, HTTP instead of HTTPS.

## 7.17 Encryption-protocol testing ✅ (advanced)
Auto-payment payloads are **AES-256-CBC encrypted + RSA-signed**:
```mermaid
sequenceDiagram
    participant T as Test (merchant side)
    participant P as PayBE
    Note over T: prepareRequestData(payload):<br/>AES-encrypt JSON, RSA-sign plaintext
    T->>P: {encrypted_data, signature} + Application-Key/Secret + aes_key/aes_iv
    P-->>T: {data: {encrypted_data, signature}}
    Note over T: processResponseData():<br/>AES-decrypt, verify PayBE signature, JSON.parse
```
Files: [TokenizationCrypto.ts](../../src/utils/TokenizationCrypto.ts) (the crypto primitives), [TokenizationFlow.ts](../../src/services/autoPayment/TokenizationFlow.ts) (the envelope logic), [AutoPaymentService.ts](../../src/services/autoPayment/AutoPaymentService.ts) (`postEncrypted`). Card details are encrypted separately with RSA-OAEP ([CardEncryption.ts](../../src/utils/CardEncryption.ts)). The async callback is captured with a public inbox ([CallbackInbox.ts](../../src/utils/CallbackInbox.ts)). Details in Module 11.

### ✍️ Exercise
Write a negative test: sending money to **yourself** must fail with `SSTNA422`.

<details><summary>Solution</summary>

```ts
test('Rejects sending money to own account', { tag: ['@regression', '@negative'] },
  async ({ memberService, sendMoneyService, auth }) => {
    const self = await memberService.findReceiver(auth.mobile);   // may already be rejected here
    test.skip(self.status !== HTTP.OK, 'findReceiver already blocks self lookups');
    const res = await sendMoneyService.createInvoice({ amount: 1000, receiver_slug: self.body.data.user_slug });
    expectApiError(res, { status: HTTP.UNPROCESSABLE, code: ERROR_CODES.SEND_SELF_TRANSACTION_NOT_ALLOWED });
});
```
Check how the real backend behaves first. sendMoneyNegative.spec.ts already covers this area, so search it for `SELF` before adding a duplicate.
</details>

### ❓ Knowledge check
1. Why does `claimAccount` use the `'wx'` file flag?
2. What is the difference between BVA and equivalence partitioning?
3. Why does make-payment use "debited **at least**" but send-money "debited **exactly**"?

<details><summary>Answers</summary>

1. `wx` = create exclusively, failing if the file exists. It is an atomic lock across processes.
2. EP picks one representative per class of inputs. BVA tests the edges between classes.
3. Make-payment can trigger an async cashback credit, so the exact balance is uncertain. Send-money has no such offset.
</details>

➡️ **Next:** [Module 08 — Node.js, npm & Configuration](08-nodejs-and-npm.md)
