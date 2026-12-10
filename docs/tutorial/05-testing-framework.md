# Module 05 — The Testing Framework: Playwright Test (API mode)

> **Previous:** [Module 04](04-api-testing-fundamentals.md) · **Next:** [Module 06 — Project Architecture](06-project-architecture.md)
>
> **Verified:** the framework is **`@playwright/test` ^1.59.1** ([package.json](../../package.json)). It is used mainly as an **HTTP test runner**, plus a real Chrome browser for two flows (card 3-D Secure in Add Money, and hosted checkout in Request Payment WEB).

---

## Lesson 5.1 — What Playwright is and why it was chosen

### 📖 What is it?
Playwright (by Microsoft) is two things in one package:
1. A **test runner** (`@playwright/test`): finds tests, runs them in parallel, retries, reports.
2. An **automation library**: drives browsers (`page`) **and** sends HTTP requests (`APIRequestContext`).

### 📖 Why for this project?
| Need | Playwright feature |
|---|---|
| Hundreds of API calls, fast | parallel **workers** |
| Share login/services cleanly | **fixtures** (dependency injection) |
| Card 3DS and web checkout need a real browser | same tool → `page` |
| Readable reports | built-in HTML reporter + Allure integration + `test.step` |
| TypeScript without a build step | built-in TS transform + tsconfig `paths` |

Alternatives such as Jest + Axios or Supertest would need a separate browser tool for the 3DS flows.

---

## Lesson 5.2 — `playwright.config.ts`, line by line

File: [playwright.config.ts](../../playwright.config.ts)

```ts
import { defineConfig } from '@playwright/test';      // helper that gives autocomplete for config
import { ENV } from './src/config/env.config';         // loads staging.json (Module 08)
import { resolveHeadless } from './global-setup';      // headless on/off logic

export default defineConfig({
  testDir: './tests',                // where to look for *.spec.ts files
  globalSetup: './global-setup.ts',  // runs ONCE before all tests (clean reports, sweep locks)
  timeout: ENV.timeout,              // per-test timeout = 10000 ms (from staging.json)
  workers: 4,                        // 4 parallel worker processes (CI overrides with --workers)

  retries: 1,                        // a failed test is retried once; pass-on-retry = "flaky"
  use: {                             // default options for every test
    baseURL: ENV.baseURL,            // https://api-stage.example.com, prefixed to relative paths
    channel: 'chrome',               // browser tests use installed Google Chrome
    headless: resolveHeadless(),     // no visible window (always in CI)
  },
  reporter: [
    ['list'],                                                    // live lines in the terminal
    ['html', { outputFolder: 'reports/html-report', open: 'never' }], // static HTML report
    ['allure-playwright', {                                      // raw results for Allure
      resultsDir: 'reports/allure-results',
      categories: [ /* groups failures by regex on the error message, see below */ ],
    }],
  ],
});
```

### Allure categories (failure buckets)
| Category | Matches |
|---|---|
| Rate limited (429) | message contains `429` or `Too many request` |
| Wrong HTTP status | message contains `HTTP status is` (from `expectApiError`) |
| Wrong error code / body | `Error code is` or `errors.` |
| Broken (setup / login / network) | any **broken** test (an error outside `expect`) |
| Product defects | any other failed assertion |

These regexes match the **custom messages** written in [apiAssertions.ts](../../src/utils/apiAssertions.ts), so writing good assertion messages directly improves the report.

### 🔧 How to modify safely
- Change `workers` for local speed, but remember that each worker logs in with its own pooled account (60 accounts max).
- **Don't** raise `timeout` globally to hide slowness. Use `test.setTimeout()` in the slow test (the project does this 82 times).
- `fullyParallel` is **not** set, so tests **inside one file run in order in one worker**, while different files run in parallel.

---

## Lesson 5.3 — The API request context (`request`)

### 📖 What is it?
`APIRequestContext` is Playwright's HTTP client. The built-in **`request` fixture** gives every test a fresh one, already configured with `baseURL`.

### 🧪 Raw Playwright (beginner example)
```ts
import { test, expect } from '@playwright/test';

test('raw GET', async ({ request }) => {
  const res = await request.get('/api/v1/some/path', {
    headers: { Authorization: 'Bearer ...' },
    params: { page: 1 },                 // → ?page=1
    timeout: 3000,
  });
  expect(res.status()).toBe(200);
  const body = await res.json();
});
```

| Method | Signature used in the project |
|---|---|
| `request.get(url, { headers, params, timeout })` | BaseApiClient.get/getAs |
| `request.post(url, { headers, data, timeout })` | BaseApiClient.post, MakePaymentService.sdkPost |
| `request.patch(...)`, `request.put(...)` | BaseApiClient.patch / put |
| `request.delete(url, { headers, timeout })` | BaseApiClient.delete |
| `res.status()` | the number |
| `res.json()` | parsed body (rejects if not JSON) |
| `res.headers()` | an object with **lower-case** keys |
| `res.url()` | the final URL |
| `playwright.request.newContext({ baseURL, extraHTTPHeaders })` | build an **extra, independent** context (worker login, recipient login) |
| `request.dispose()` | free that extra context |

`data` is serialized to JSON automatically. Relative URLs (`/api/...`) get `baseURL` prepended. **Absolute** URLs (payweb at `http://<internal>/...`, wave at `https://api-wave-stage...`) are used as they are.

### 🏗️ In this project you rarely call `request` directly
Services wrap it. The test receives a ready service:
```ts
test('Get operator status', async ({ topUpService }) => {
  const res = await topUpService.getOperatorStatus();     // → BaseApiClient.get → request.get
```
Exception: the merchant SDK flows use `MakePaymentService.sdkPost(url, headers, data)`, a thin raw call that sends **only** the headers you pass and returns `{ status, body, headers }`.

---

## Lesson 5.4 — Assertions with `expect`

```ts
expect(actual, 'message shown on failure').toBe(expected);
```
The **second argument** (a custom message) is used on almost every assertion in this project. It makes reports read like a checklist.

### Matchers used in the project (with counts)
| Matcher | Meaning | Count |
|---|---|---|
| `toBe(x)` | strict equality (`===`) | ~680 |
| `toBeTruthy()` | not `false/0/''/null/undefined` | 53 |
| `toBeDefined()` | not `undefined` | 43 |
| `toMatch(/re/)` | string matches a regex | 34 |
| `toBeGreaterThan(n)` / `toBeGreaterThanOrEqual(n)` | numeric comparison | 42 |
| `toBeLessThan(n)` | numeric comparison | 20 |
| `toEqual(obj)` | deep equality (objects/arrays) | 13 |
| `toContain(x)` | string/array contains | 4 |
| `not.toBe(x)` | negation | 4 |
| `toHaveLength(n)` | length check | 3 |
| `toBeUndefined()` / `toBeNull()` | exactly undefined / null | 4 |
| `toBeVisible()` / `toBeDisabled()` | **web-first** browser assertions (auto-wait) | 6 |

### `toBe` vs `toEqual`
```ts
expect({ a: 1 }).toBe({ a: 1 });     // ❌ different objects
expect({ a: 1 }).toEqual({ a: 1 });  // ✅ same content
```
The refund tests use `toEqual(senderLimitBefore)` to compare whole limit snapshots.

### `expect.poll`: retrying an assertion ⭐
When the backend updates **asynchronously** (balance after a refund, notifications), poll instead of sleeping:
```ts
// tests/sendMoney/sendMoney/sendMoney.spec.ts
await expect.poll(async () => {
    const res = await memberService.getWalletBalance();
    return res.body.wallet_balance;
}, {
    message: 'Sender balance reverts to its pre-transaction value after refund',
    timeout: 20_000,                // keep trying up to 20 s
}).toBe(senderBalanceBefore);
```
The function is called repeatedly (default intervals 100, 250, 500, 1000 ms…) until the matcher passes or the timeout is reached. [NotificationValidator.ts](../../src/validators/NotificationValidator.ts) passes custom `intervals: [1000, 2000, 3000]`.

> ⚪ `expect.soft` (keep going after a failure) is **not used**. Every assertion stops the test at the first failure.

---

## Lesson 5.5 — Test structure: `test`, `test.describe`, tags, `test.step`

```ts
import { expect, test } from '@fixtures/apiFixtures';      // ← the project's extended test, NOT '@playwright/test'

test.describe('Send Money', () => {                        // a group (shows as a folder in reports)
  test('Send money when OTP is required',                  // title
    { tag: ['@sanity', '@smoke', '@regression'] },         // tags for filtering
    async ({ memberService, sendMoneyService, recipientUser, auth, testUser }) => {   // fixtures
      const { user_slug } = await test.step('Find Member', async () => {   // a named, nested step
        const res = await memberService.findReceiver(recipientUser.mobile);
        return CommonValidator.assertFindReceiverSuccess(res, { mobile: recipientUser.mobile });
      });
      // ...
    });
});
```
- **Tags** in use: `@sanity`, `@smoke`, `@regression`, `@negative`, `@e2e`, plus ad-hoc `@card`, `@savedCard`, `@biometric`. A `TAGS` constant exists in [tags.ts](../../src/constants/tags.ts) but **no spec imports it** (they use string literals). 💡 Either use it or delete it.
- **`test.step`** (used over 1000 times) can **return a value**. That is how steps pass data to the next step. Each step appears in the HTML/Allure report, and BaseApiClient nests the HTTP call inside it.

### Data-driven tests
```ts
// tests/payment/requestPaymentSdk/requestPaymentSdk.spec.ts — generates 4 tests
for (const version of ['v1', 'v2'] as const) {
  for (const { label, extra } of serviceCodeCases) {
    test(`Request payment via SDK: ... (${version}, ${label})`, ...);
  }
}
```
A loop **outside** `test()` creates separate tests. A loop **inside** one test (`for (const amount of ['1000', true, 1000.5])`) runs several checks in one test, each wrapped in its own `test.step`.

---

## Lesson 5.6 — Fixtures ⭐ (the heart of the framework)

### 📖 What is a fixture?
A **fixture** is something a test needs (a logged-in token, a service object, a browser page), which Playwright **creates before** the test and **cleans up after** it. The test simply **asks for it by name** in its parameter list.

```mermaid
sequenceDiagram
    participant PW as Playwright
    participant F as Fixture code
    participant T as Test body
    PW->>F: setup (code before use)
    F->>T: await use(value)
    T-->>F: test finished
    F->>PW: teardown (code after use)
```

### Built-in fixtures used
| Fixture | Scope | Use |
|---|---|---|
| `request` | test | a fresh `APIRequestContext` per test |
| `page` | test | a browser tab (Add Money 3DS, Request Payment WEB) |
| `playwright` | worker | to create extra request contexts |

### Custom fixtures: [apiFixtures.ts](../../src/fixtures/apiFixtures.ts)
```ts
export const test = base.extend<TestFixtures, WorkerFixtures>({
  auth: [async ({ playwright }, use, workerInfo) => { /* login once per worker */ }, { scope: 'worker' }],
  authToken: async ({ auth }, use) => { await use(auth.accessToken); },
  memberService: async ({ request, authToken, deviceId }, use) => {
      await use(new MemberService(request, authToken, deviceId));
  },
  _testLogger: [async ({}, use, testInfo) => { /* before */ await use(); /* after */ }, { auto: true }],
  // ...
});
```
- `base.extend<TestFixtures, WorkerFixtures>` adds new fixtures to Playwright's `test`. The two generic parameters list their **types**.
- **Fixtures can depend on fixtures:** `memberService` needs `request`, `authToken` and `deviceId`, and `authToken` needs `auth`. Playwright builds this **dependency graph** automatically and only builds what a test actually asks for.
- **`{ scope: 'worker' }`** means it is created **once per worker process** and shared by all tests in that worker (the expensive login).
- **`{ auto: true }`** means it runs for every test even if not requested (`_testLogger` sets Allure labels and flushes logs).

#### Fixture dependency graph (simplified)
```mermaid
flowchart TD
    playwright --> auth["auth (worker): pooled login"]
    auth --> authToken & deviceId & testUser & recipientUser
    request --> memberService & sendMoneyService & topUpService & makePaymentService & addMoneyService & transactionService & withdrawMoneyService & authService & autoPaymentService & customerCX
    authToken --> memberService & sendMoneyService & topUpService & makePaymentService & addMoneyService & transactionService & withdrawMoneyService
    deviceId --> memberService
    sendMoneyService & memberService --> sendMoneyFlow
    makePaymentService & memberService --> makePaymentFlow
    addMoneyService & memberService --> addMoneyFlow
    topUpService --> topUpFlow
    autoPaymentService --> autoPaymentFlow
    transactionService --> transactionFlow
    withdrawMoneyService --> withdrawMoneyFlow
    memberService & recipientUser --> recipientSlug
    playwright & auth --> recipientAuth["recipientAuth: 2nd login as receiver"]
    recipientAuth --> recipientMemberService & recipientTransactionService --> recipientTransactionFlow
```

The full line-by-line walkthrough of this file is in [Module 11](11-real-project-walkthrough.md#113-srcfixturesapifixturests).

---

## Lesson 5.7 — Hooks

| Hook | Runs | Used? |
|---|---|---|
| `test.beforeAll` | once before the tests of a `describe`/file | ✅ 6× (shared login in auth.spec, find merchant in makePaymentNegative) |
| `test.afterAll` | once after | ✅ 3× (release the account lock) |
| `test.beforeEach` / `afterEach` | around every test | ⚪ not used. Fixtures do this job instead |
| `globalSetup` | once before the whole run | ✅ [global-setup.ts](../../global-setup.ts) |

```ts
// tests/auth/auth.spec.ts
test.beforeAll(async ({ request }, testInfo) => {
  try {
    const claimed = await claimAccountForLogin(new AuthService(request), testInfo.workerIndex);
    // ... store account + challengeToken in describe-level `let` variables
  } finally {
    await attachApiLogs(testInfo);   // show the hook's HTTP calls in the report
  }
});
test.afterAll(() => release());
```
> ⚠️ A `beforeAll` runs **once per worker**. If a retry happens in another worker, it runs again there.

---

## Lesson 5.8 — `test.skip`, `test.setTimeout`, `test.info()`

```ts
test.setTimeout(60_000);   // this test may take 60 s (default 10 s)

test.skip(
  res.status === HTTP.CONFLICT && res.body.code === ERROR_CODES.DUPLICATE_KEY_FOUND,
  'Token already exists — add more merchant information in test-data/merchant.json'
);                         // conditional skip with a reason
test.skip(true, 'Group Send Money has no implementation yet');   // unconditional

test.info().annotations.push({ type: 'Sender balance', description: `${before} → ${after}` });
await test.info().attach('name', { body: 'text', contentType: 'text/plain' });
test.info().workerIndex;   // 0,1,2... which worker runs this test (used to pick pool slots)
```
**Special behaviour:** [BaseApiClient.ts](../../src/core/BaseApiClient.ts) calls `test.skip(true, reason)` when a **network connection error** happens (DNS, refused, timeout). A dead staging server therefore shows as **skipped**, not as hundreds of failures. Be aware of this when you read results.

---

## Lesson 5.9 — Test isolation, parallelism, retries

- **Isolation:** each test gets its own `request` and fresh service objects. **But** they share real backend data (balances, limits, 2FA settings). The project protects shared state with:
  - the account pool + lock files (no two workers use the same account at once),
  - `try/finally` cleanup (restore 2FA, remove limits, restore account status),
  - tolerant assertions where parallel tests may interfere (`toBeGreaterThan` for a receiver balance that others may also credit; `exact: false` in `LimitValidator`).
- **Parallel:** `workers: 4` locally, `--workers=20` in CI. Each worker = one Node process = one pooled login.
- **Retries:** `retries: 1`. A test that fails and then passes is marked **flaky** in the report. Investigate it, don't ignore it.

```mermaid
flowchart LR
    R[Runner] --> W0[Worker 0<br/>account A] & W1[Worker 1<br/>account B] & W2[Worker 2<br/>account C] & W3[Worker 3<br/>account D]
    W0 --> F1[file1 tests in order]
    W1 --> F2[file2 tests in order]
```

---

## Lesson 5.10 — Running, filtering, debugging

| Command | Does |
|---|---|
| `npm test` | clean Allure results, then run everything |
| `npm run test:sanity` / `test:smoke` / `test:regression` | `--grep @tag` |
| `npx playwright test tests/topUp` | one folder |
| `npx playwright test -g "OTP is required"` | by title text |
| `npx playwright test --grep @negative --grep-invert @e2e` | include/exclude |
| `npx playwright test --list` | list without running |
| `npx playwright test --workers=1` | serial, easier to read logs |
| `npx playwright test --retries=0` | see the first failure only |
| `npx playwright test --ui` | interactive UI mode (time-travel, re-run) |
| `npx playwright test --debug` | step through with the inspector (best for `page` tests) |
| `VERBOSE=true npx playwright test ...` | print every request/response ([Logger.ts](../../src/core/Logger.ts)) |
| `API_CALL_DELAY_MS=0 ...` | remove the throttle |
| `npx playwright show-report reports/html-report` | open the HTML report |

### 🐞 Debugging workflow for a failed API test
1. Open the HTML report → the failed test → **Attachments**: every call has a `METHOD url → status` entry with full headers and bodies.
2. Read the **assertion message** (e.g. `Error code is SID422`).
3. Re-run only that test with `--retries=0 --workers=1 VERBOSE=true`.
4. If it's a 429, it's an environment/rate problem, not a product bug.
5. If it's skipped with "Connection timeout", check VPN / hosts / staging health.

> ⚪ **Trace viewer**, **video** and **screenshot-on-failure** are **not configured** in `use:`. Browser helpers attach their own screenshots on failure (`AllureReport.attachScreenshot`). 💡 For browser tests, consider `use: { trace: 'retain-on-failure' }`.

---

## Lesson 5.11 — Reporting

| Reporter | Output | Open with |
|---|---|---|
| list | terminal | — |
| html | `reports/html-report/` | `npx playwright show-report reports/html-report` |
| allure-playwright | `reports/allure-results/` (raw JSON) | `npm run allure:generate` then `npm run allure:open` |

Allure configuration is in [allurerc.mjs](../../allurerc.mjs) (Allure **3**, the `awesome` plugin, grouping by `parentSuite > suite > feature > subSuite`). The suite labels are set automatically by the `_testLogger` fixture **from the folder path**:

| Path | parentSuite | feature | suite |
|---|---|---|---|
| `tests/topUp/topUpNegative.spec.ts` | Top Up | — | Negative |
| `tests/payment/requestPaymentSdk/requestPaymentSdk.spec.ts` | Make Payment (override) | Request Payment SDK (override) | Positive |

Archive scripts ([scripts/archive-report.js](../../scripts/archive-report.js)) keep a timestamped history in `reports/archive/` with a "Previous Reports" page. See Module 11.

### ✍️ Exercise
Write a test that asserts the themes endpoint returns exactly one default theme, using the `memberService` fixture and a step.

<details><summary>Solution</summary>

```ts
import { expect, test } from '@fixtures/apiFixtures';
import { HTTP } from '@constants/statusCodes';

test('Exactly one default theme', { tag: ['@regression'] }, async ({ memberService }) => {
  const themes = await test.step('Get themes', async () => {
    const res = await memberService.getThemes();
    expect(res.status, 'Get themes returns 200 OK').toBe(HTTP.OK);
    return res.body.data;
  });
  expect(themes.filter(t => t.default).length, 'Exactly one default theme').toBe(1);
});
```
(The real version is "Fetches the available themes" in [sendMoney.spec.ts](../../tests/sendMoney/sendMoney/sendMoney.spec.ts).)
</details>

### ❓ Knowledge check
1. What's the difference between a test-scoped and a worker-scoped fixture?
2. Why use `expect.poll` instead of `setTimeout` + `expect`?
3. What happens to a test if staging is unreachable?
4. Why must specs import `test` from `@fixtures/apiFixtures`?

<details><summary>Answers</summary>

1. Test-scoped is created for each test. Worker-scoped is created once per worker process and shared.
2. It retries until the value is right (fast when the system is fast, tolerant when it is slow) instead of guessing a fixed wait.
3. BaseApiClient catches the connection error and calls `test.skip`, so it is reported as skipped.
4. Only that `test` knows the custom fixtures (`memberService`, `auth`, …) and the auto `_testLogger`.
</details>

➡️ **Next:** [Module 06 — Project Architecture](06-project-architecture.md)
