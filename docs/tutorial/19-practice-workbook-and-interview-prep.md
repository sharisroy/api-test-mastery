# Module 19 — Practice Workbook & Interview Prep

> **Previous:** [Module 18 — Performance & Load Testing](18-performance-and-load-testing.md) · **Next:** [Module 20 — MCP Servers](20-mcp-servers-playwright-and-git.md) · **Back to:** [TUTORIAL.md](../../TUTORIAL.md)
>
> Level: **All levels**, ordered from beginner to expert

Reading is not enough. This workbook has graded exercises (Levels 1–5), debugging puzzles, mini-projects and interview questions. Solutions are folded away: try first, then open them.

| Section | Level | Covers modules |
|---|---|---|
| [Level 1 — Foundations](#level-1--foundations) | 🟢 Beginner | 00–02 |
| [Level 2 — TypeScript & async](#level-2--typescript--async) | 🟢 Beginner → 🟡 Intermediate | 02–03 |
| [Level 3 — API tests in this repo](#level-3--api-tests-in-this-repo) | 🟡 Intermediate | 04–06 |
| [Level 4 — Framework engineering](#level-4--framework-engineering) | 🟠 Advanced | 07, 11, 13–15 |
| [Level 5 — Expert](#level-5--expert) | 🔴 Expert | 12, 16–18 |
| [Debugging puzzles](#debugging-puzzles) | all | — |
| [Mini-projects](#mini-projects) | 🟠 🔴 | — |
| [Interview questions](#interview-questions) | all | — |
| [Self-assessment checklist](#self-assessment-checklist) | all | — |

---

## Level 1 — Foundations

**1.1** Write a function `isValidMobile(s)` that returns `true` for an 11-digit string starting with `01`.
<details><summary>Solution</summary>

```ts
const isValidMobile = (s: string): boolean => /^01\d{9}$/.test(s);
```
</details>

**1.2** Given `const amounts = [100, 250, 50, 1000]`, compute the total and the largest value without a `for` loop.
<details><summary>Solution</summary>

```ts
const total = amounts.reduce((sum, a) => sum + a, 0);   // 1400
const max = Math.max(...amounts);                        // 1000
```
</details>

**1.3** What does this print, and why?
```js
console.log(0.1 + 0.2 === 0.3);
```
<details><summary>Answer</summary>

`false`. Decimal fractions are stored as binary floating point, so `0.1 + 0.2` is `0.30000000000000004`. In money tests, compare in the smallest unit (poisha/cents) or round: `Number((a + b).toFixed(2))`.
</details>

**1.4** Write `formatBdt(1234.5)` → `"1,234.50"`.
<details><summary>Solution</summary>

```ts
const formatBdt = (n: number) => n.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
```
</details>

**1.5** Rewrite with destructuring and a default: `const name = user.name; const role = user.role || 'customer';`
<details><summary>Solution</summary>

```ts
const { name, role = 'customer' } = user;
```
Note: a default applies only when the value is `undefined`. `||` also replaces `''`, `0` and `null`. Use `??` to replace only `null`/`undefined`.
</details>

---

## Level 2 — TypeScript & async

**2.1** Define a type `ApiResult<T>` that is either `{ ok: true; data: T }` or `{ ok: false; error: string }`, and a function that narrows it.
<details><summary>Solution</summary>

```ts
type ApiResult<T> = { ok: true; data: T } | { ok: false; error: string };

function unwrap<T>(r: ApiResult<T>): T {
  if (r.ok) return r.data;            // narrowed to the success branch
  throw new Error(r.error);
}
```
</details>

**2.2** What's wrong here?
```ts
test('balances', async ({ memberService }) => {
  const ids = ['a', 'b', 'c'];
  ids.forEach(async id => { const r = await memberService.findReceiver(id); expect(r.status).toBe(200); });
});
```
<details><summary>Answer</summary>

`forEach` does not wait for async callbacks. The test ends before any request finishes, so it passes without checking anything. Use `for (const id of ids) { ... await ... }` for sequential calls, or `await Promise.all(ids.map(async id => ...))` for parallel ones.
</details>

**2.3** Write `retry<T>(fn: () => Promise<T>, times: number, delayMs: number): Promise<T>`.
<details><summary>Solution</summary>

```ts
async function retry<T>(fn: () => Promise<T>, times: number, delayMs: number): Promise<T> {
  let lastError: unknown;
  for (let i = 0; i < times; i++) {
    try { return await fn(); }
    catch (e) { lastError = e; await new Promise(r => setTimeout(r, delayMs)); }
  }
  throw lastError;
}
```
In tests, prefer `expect.poll` or `expect(...).toPass()`, which do this with better reporting.
</details>

**2.4** Use utility types: from `interface Invoice { id: string; amount: number; note?: string; status: string }` make (a) a type with only `id` and `amount`, (b) a type where every field is optional, (c) a type where `status` can't be changed.
<details><summary>Solution</summary>

```ts
type InvoiceKey = Pick<Invoice, 'id' | 'amount'>;
type InvoicePatch = Partial<Invoice>;
type FrozenStatus = Omit<Invoice, 'status'> & { readonly status: string };
```
</details>

**2.5** Run three independent lookups at the same time and fail if any fails.
<details><summary>Solution</summary>

```ts
const [a, b, c] = await Promise.all([svc.getLimit(), svc.get2Fa(), svc.getWalletBalance()]);
```
Use `Promise.allSettled` instead when you want every result even if some fail.
</details>

---

## Level 3 — API tests in this repo

**3.1** Run only the smoke tests for send money, with 1 worker, and open the HTML report.
<details><summary>Solution</summary>

```bash
npx playwright test tests/sendMoney --grep @smoke --workers=1
npx playwright show-report reports/html-report
```
</details>

**3.2** Write a negative test: find receiver with an unregistered mobile number. Assert the real error code.
<details><summary>Solution outline</summary>

1. Call `memberService.findReceiver('01999999999')` once with `VERBOSE=true` and read the real status and code.
2. Then:
```ts
test('find receiver: unregistered number', { tag: ['@regression', '@negative'] }, async ({ memberService }) => {
  const res = await memberService.findReceiver('01999999999');
  expectApiError(res, { status: HTTP.NOT_FOUND, code: ERROR_CODES./* real code */ });
});
```
</details>

**3.3** Convert three copy-pasted tests (amount `0`, `-1`, `'abc'`) into one data-driven block where each case is reported separately.
<details><summary>Solution</summary>

```ts
const cases = [
  { title: 'zero', amount: 0 },
  { title: 'negative', amount: -1 },
  { title: 'non-numeric', amount: 'abc' as unknown as number },
];
for (const c of cases) {
  test(`create invoice rejects ${c.title} amount`, { tag: ['@regression', '@negative'] }, async ({ sendMoneyService }) => {
    const res = await sendMoneyService.createInvoice({ /* valid fields */, amount: c.amount });
    expectApiError(res, { status: HTTP.UNPROCESSABLE, code: ERROR_CODES.INVALID_DATA, field: 'amount' });
  });
}
```
</details>

**3.4** Draw (on paper) the path of one `sendMoneyFlow.executeWithPinAndOtp` call through the layers. Name each file.
<details><summary>Answer</summary>

spec → `apiFixtures.ts` (provides `sendMoneyFlow`) → `SendMoneyFlow.ts` → `SendMoneyService.ts` (+ `MemberService.findReceiver`) → `BaseApiClient.perform()` → Playwright `APIRequestContext` → backend. Assertions come back through `TransactionFlowValidator`. Compare with [Module 06.3](06-project-architecture.md#lesson-63--how-one-api-test-moves-through-the-layers).
</details>

**3.5** A notification check fails because the notification hasn't arrived yet. Replace `await sleep(3000)` with something better.
<details><summary>Solution</summary>

```ts
await expect.poll(async () => (await memberService.getNotifications()).body.data.length,
  { timeout: 15_000, intervals: [500, 1000, 2000] }).toBeGreaterThan(before);
```
Or reuse `NotificationValidator.checkNotifications`, which already polls.
</details>

---

## Level 4 — Framework engineering

**4.1** Add a new worker-scoped fixture `merchantService` that's built with merchant credentials from `ENV`.
<details><summary>Hints</summary>

Follow an existing service fixture in [apiFixtures.ts](../../src/fixtures/apiFixtures.ts). Declare it in the worker-fixtures type, use `{ scope: 'worker' }`, and override `headers()` in the service for `Application-Key/Secret` (see how payweb services do it in [11.16](11-real-project-walkthrough.md#1116-payweb-admin-services)).
</details>

**4.2** Add a Zod schema for one response and call it from an existing validator method, so every test using that method gets schema validation. ([Module 14](14-schema-and-contract-testing.md))

**4.3** Add `typecheck` and `lint` scripts, fix every error in one folder, and open an MR. ([Module 13](13-code-quality-and-static-analysis.md))

**4.4** Write unit tests (tag `@unit`) for `randomAmount(min, max)`: always within range, always a number, varies across 100 calls. ([Module 15.3](15-mocking-and-test-doubles.md#lesson-153--unit-testing-helpers-without-a-network-))
<details><summary>Solution</summary>

```ts
test('randomAmount stays in range', { tag: '@unit' }, () => {
  const values = Array.from({ length: 100 }, () => randomAmount(10, 20));
  for (const v of values) { expect(v).toBeGreaterThanOrEqual(10); expect(v).toBeLessThanOrEqual(20); }
  expect(new Set(values).size).toBeGreaterThan(1);
});
```
</details>

**4.5** Measure every request's duration in `BaseApiClient` and attach a "slowest 5 calls" summary to each test. ([Module 18.3](18-performance-and-load-testing.md#lesson-183--latency-inside-the-functional-suite-))

---

## Level 5 — Expert

**5.1** Design a BOLA test suite: list every endpoint with an object ID and write a two-user test for the top three. ([Module 17.2](17-api-security-testing.md#lesson-172--api1-bola--idor--))

**5.2** Build a role × endpoint authorisation matrix (customer / merchant / admin) as a data-driven spec. ([17.6](17-api-security-testing.md#lesson-176--api5-broken-function-level-authorization-))

**5.3** Write a k6 smoke test for three read endpoints with per-endpoint thresholds and an agreed SLO. ([Module 18](18-performance-and-load-testing.md))

**5.4** Propose a CI pipeline with stages `verify → smoke → regression → security (manual) → perf-smoke (nightly)`. Write the YAML and a one-page justification. ([Module 10](10-cicd-and-github-actions.md))

**5.5** Measure flakiness: run the full suite 5 times (`--repeat-each=5` on a subset), list tests that both passed and failed, and diagnose the top three.

---

## Debugging puzzles
Each puzzle is a real class of failure. Diagnose before opening the answer.

**P1.** A test passes locally, fails in CI with `Connection timeout`, and shows as **skipped**, not failed.
<details><summary>Answer</summary>

`BaseApiClient` turns connection errors into `test.skip` ([11.1](11-real-project-walkthrough.md#111-srccorebaseapiclientts)). The CI runner can't reach staging (VPN/hosts), or the endpoint takes longer than `requestTimeoutMs` (3 s) there. Check the network route first, then the timing.
</details>

**P2.** Balance assertions fail randomly, only with `--workers=4`.
<details><summary>Answer</summary>

Two workers are using the same account, so one worker's transfer changes the other's balance. Make sure both tests get their account from the pool and don't hard-code a shared mobile number.
</details>

**P3.** Many tests fail with `WTMR429` at the start of the run.
<details><summary>Answer</summary>

Login rate limit. Too many logins in a short time: per-test login instead of the worker-scoped `auth` fixture, or stale locks forcing re-logins. See [07.6](07-advanced-api-automation.md#76-token-management--the-account-pool--).
</details>

**P4.** `res.body` is `null` but the status is 502.
<details><summary>Answer</summary>

The gateway returned HTML, not JSON, and `perform()` converts unparseable bodies to `null`. Read `await res.raw.text()` to see the actual page.
</details>

**P5.** A test with `expect.poll(...)` always passes, even when you break the API.
<details><summary>Answer</summary>

`await` is missing before `expect.poll`. The poll never completes inside the test. ESLint's `no-floating-promises` catches this ([Module 13](13-code-quality-and-static-analysis.md)).
</details>

**P6.** "Duplicate transaction" errors appear when re-running a failed test.
<details><summary>Answer</summary>

The backend rejects the same amount to the same receiver within 5 minutes. Use `randomAmount()` instead of a fixed value.
</details>

---

## Mini-projects

| # | Project | Skills | Level |
|---|---|---|---|
| M1 | **Endpoint from scratch:** add service method, types, validator, positive + negative + e2e tests for one new endpoint ([11.22](11-real-project-walkthrough.md#1122-capstone-add-a-brand-new-endpoint-end-to-end)) | layers, fixtures, validators | 🟠 |
| M2 | **Schema coverage:** Zod schemas for all member endpoints, plus a drift annotation report | Module 14 | 🟠 |
| M3 | **Quality gate:** typecheck + ESLint + Prettier + Husky + a CI `verify` stage | Module 13 | 🟠 |
| M4 | **Security pack:** `tests/security/` with JWT, BOLA and role-matrix specs, tagged `@security` | Module 17 | 🔴 |
| M5 | **Perf baseline:** k6 scripts for read endpoints + a stored baseline summary + a nightly job | Module 18 | 🔴 |
| M6 | **Mock lab:** a mock server that simulates bank timeouts/503s, and tests for the client's handling | Module 15 | 🔴 |

For each project, open an MR with a short description: *what, why, how to run, what's out of scope*.

---

## Interview questions

### 🟢 Beginner
1. What is the difference between `let`, `const` and `var`?
2. What are the main HTTP methods, and which are idempotent?
3. What do 200, 201, 400, 401, 403, 404, 422, 429 and 500 mean?
4. What is the difference between authentication and authorization?
5. What is a Promise? What does `await` do?
6. What's the difference between `==` and `===`?

### 🟡 Intermediate
7. Explain Playwright fixtures. What's the difference between test and worker scope?
8. How do you make tests independent so they can run in parallel?
9. How do you test an API that sends an OTP?
10. Positive vs negative vs boundary testing: give an example of each for an `amount` field.
11. What is `expect.poll`, and why is it better than `sleep`?
12. Interface vs type alias in TypeScript: when do you use each?
13. How do you chain API calls, and how do you pass data between them?

### 🟠 Advanced
14. How would you design an API automation framework from scratch? Describe the layers.
15. What causes flaky API tests, and how do you prevent each cause?
16. How do you handle rate limits in a parallel test suite?
17. Schema validation vs contract testing: what's the difference?
18. How do you clean up test data, and what if cleanup fails?
19. How do you validate side effects (balance, history, notifications)?
20. When would you mock an API, and when would you not?

### 🔴 Expert
21. Explain BOLA and how you'd test for it systematically.
22. Design a CI strategy for 500+ API tests: what runs when, and why?
23. What's the difference between load, stress, spike and soak tests? Which metrics matter?
24. How do you measure and report test-suite health over time?
25. A test fails 1 time in 50. Walk through your investigation.

<details><summary>Model answers for selected questions</summary>

**2.** GET, POST, PUT, PATCH, DELETE. GET, PUT and DELETE are idempotent (repeating them has the same effect); POST is not; PATCH may or may not be.

**7.** A fixture is a named, reusable setup that Playwright injects into a test by name. **Test** scope builds it for each test; **worker** scope builds it once per worker process and shares it. This repo logs in once per worker (`auth`) to avoid rate limits ([05.6](05-testing-framework.md#lesson-56--fixtures--the-heart-of-the-framework)).

**15.** Timing (use polling, not sleeps), shared data (pool accounts, unique data), test-order dependence (isolate setup), environment instability (detect connection errors, retries in CI), rate limits (share logins), non-deterministic data (random amounts vs duplicate checks).

**16.** Log in once per worker, keep a pool of accounts with exclusive locks, back off and switch accounts on 429, throttle calls (`API_CALL_DELAY_MS`), and cap workers to what the backend allows.

**17.** Schema validation checks a response's *shape* in your tests. Contract testing is an *agreement* between consumer and provider, verified on both sides, often in the provider's pipeline (e.g. Pact).

**25.** Collect evidence first: run it in a loop (`--repeat-each`), compare passing vs failing logs/traces, check timing (polling windows), shared data, worker count, and time of day (backend jobs). Form one hypothesis, change one thing, re-measure. Fix the cause, not with a retry.
</details>

---

## Self-assessment checklist
Tick each one you can do **without looking it up**.

**Foundations**
- [ ] Explain variables, types, functions, arrays and objects with examples
- [ ] Use `map`, `filter`, `reduce`, `find`, destructuring and spread
- [ ] Explain Promises, `async/await` and why `forEach` + `async` is a trap

**TypeScript**
- [ ] Write interfaces, unions and generics
- [ ] Use `Pick`, `Omit`, `Partial`, `Record` and narrowing

**API testing**
- [ ] Explain methods, status codes, headers, auth, idempotency
- [ ] Write positive, negative, boundary and data-driven tests
- [ ] Chain calls and validate side effects

**This framework**
- [ ] Explain the five layers and trace a request through them
- [ ] Add a fixture, a service method and a validator
- [ ] Debug skipped, failed and flaky tests from the reports

**Professional**
- [ ] Set up type-checking, linting and formatting
- [ ] Add schema validation and explain contract testing
- [ ] Write mocks for failure scenarios
- [ ] Write BOLA, auth and role security tests
- [ ] Write and interpret a k6 load test
- [ ] Design a CI pipeline for the suite

🎓 **When every box is ticked, you're ready to own an API automation framework.** Keep [keywords-reference.md](keywords-reference.md) and [glossary.md](glossary.md) close.
