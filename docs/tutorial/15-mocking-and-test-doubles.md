# Module 15 — Mocking, Stubbing & Test Doubles

> **Previous:** [Module 14 — Schema & Contract Testing](14-schema-and-contract-testing.md) · **Next:** [Module 16 — Beyond REST](16-beyond-rest-graphql-websockets-webhooks.md)
>
> Level: **Intermediate → Advanced** · Legend: **✅ Implemented** · **🟡 Partial** · **💡 Recommended (not in the repo)**

This repository tests a **real** staging backend. That is the right default for API tests, but some things are hard to test against a real server: a 500 error, a 30-second timeout, a third-party bank that is down. Test doubles fill those gaps.

| # | Lesson | Status |
|---|---|---|
| 15.1 | Dummy, stub, fake, spy, mock: the vocabulary | — |
| 15.2 | When to mock and when not to | — |
| 15.3 | Unit-testing validators and utilities without a network | 💡 |
| 15.4 | A tiny mock server with Node's `http` module | 💡 |
| 15.5 | Mock servers from an OpenAPI spec (Prism) | 💡 |
| 15.6 | Browser-side mocking with `page.route` | 🟡 (browser flows exist) |
| 15.7 | Simulating failures: errors, timeouts, slow responses | 💡 |
| 15.8 | Keeping mocks honest | — |

---

## Lesson 15.1 — The vocabulary

### 🎯 Objectives
- Tell the five kinds of test double apart.

| Double | What it does | Example |
|---|---|---|
| **Dummy** | passed in but never used | `new SendMoneyService(request, 'unused-token')` in a test that only checks headers |
| **Stub** | returns a canned answer | a function that always returns `{ status: 200, body: { data: {...} } }` |
| **Fake** | a working but simplified implementation | an in-memory "bank" that tracks balances in a `Map` |
| **Spy** | records how it was called | counts how many times `login()` ran |
| **Mock** | a stub with expectations that are checked | "expect `POST /invoice` to be called exactly once with amount 100" |

People often say "mock" for all of them. Knowing the difference helps you pick the simplest one that works.

---

## Lesson 15.2 — When to mock and when not to

```mermaid
flowchart TD
  Q{What are you testing?}
  Q -->|The backend's behaviour| R[Use the real API. No mocks.]
  Q -->|Your own helper code: validators, generators, AccountPool| U[Unit test with stubs]
  Q -->|How a client reacts to rare errors| M[Mock server]
  Q -->|A dependency you don't own and can't control| M
```
⚠️ **Never mock the system under test.** An API test that hits a mock of the API proves nothing about the API.

---

## Lesson 15.3 — Unit-testing helpers without a network 💡

The project's validators and utilities are plain functions. You can test them with **stub responses** in milliseconds, with no staging access.

### 🧪 Example: testing `expectApiError`
```ts
// tests/unit/apiAssertions.unit.spec.ts
import { test, expect } from '@playwright/test';
import { expectApiError } from '@utils/apiAssertions';
import { ERROR_CODES } from '@constants/errorCodes';

const stub = (status: number, body: unknown) => ({ status, body }) as any;

test.describe('expectApiError (unit)', { tag: '@unit' }, () => {
  test('passes on matching status and code', () => {
    expectApiError(stub(422, { code: ERROR_CODES.INVALID_DATA, errors: { amount: ['required'] } }),
                   { status: 422, code: ERROR_CODES.INVALID_DATA });
  });

  test('fails on wrong status', () => {
    expect(() => expectApiError(stub(200, { code: 'OK' }), { status: 422, code: ERROR_CODES.INVALID_DATA }))
      .toThrow(/HTTP status is 422/);
  });
});
```
Run only these: `npx playwright test --grep @unit`.

💡 Note the import uses `@playwright/test`, **not** `@fixtures/apiFixtures`. Fixtures would try to log in.

### Example: a fake for `AccountPool`-style logic
Point lock-file code at a temporary directory (`fs.mkdtempSync(path.join(os.tmpdir(), 'pool-'))`) so tests can create, steal and expire locks without touching `test-data/`.

---

## Lesson 15.4 — A tiny mock server with Node's `http` 💡
```ts
// tests/mocks/mockServer.ts
import http from 'node:http';
import type { AddressInfo } from 'node:net';

type Route = (req: http.IncomingMessage, body: any) => { status: number; json?: unknown; delayMs?: number };

export async function startMockServer(routes: Record<string, Route>) {
  const calls: { method: string; url: string; body: any }[] = [];       // a spy
  const server = http.createServer(async (req, res) => {
    let raw = ''; for await (const chunk of req) raw += chunk;
    const body = raw ? JSON.parse(raw) : undefined;
    calls.push({ method: req.method!, url: req.url!, body });
    const route = routes[`${req.method} ${req.url}`];
    if (!route) { res.writeHead(404).end(); return; }
    const { status, json, delayMs = 0 } = route(req, body);
    setTimeout(() => res.writeHead(status, { 'Content-Type': 'application/json' }).end(JSON.stringify(json ?? {})), delayMs);
  });
  await new Promise<void>(r => server.listen(0, r));                  // port 0 = any free port
  const { port } = server.address() as AddressInfo;
  return { baseURL: `http://127.0.0.1:${port}`, calls, close: () => new Promise(r => server.close(r)) };
}
```
```ts
test('client handles a 503 from the bank', async ({ playwright }) => {
  const mock = await startMockServer({
    'POST /bank/transfer': () => ({ status: 503, json: { code: 'BANK_DOWN' } }),
  });
  const request = await playwright.request.newContext({ baseURL: mock.baseURL });
  const res = await request.post('/bank/transfer', { data: { amount: 100 } });
  expect(res.status()).toBe(503);
  expect(mock.calls).toHaveLength(1);
  await request.dispose(); await mock.close();
});
```
### 🔍 Key ideas
- `listen(0)` picks a free port, so parallel workers don't collide.
- `calls` turns the stub into a **spy**: you can assert what the client sent.
- `delayMs` simulates slow responses (Lesson 15.7).

---

## Lesson 15.5 — Mock servers from an OpenAPI spec (Prism) 💡
If you have an OpenAPI file, **Prism** serves realistic responses from it with one command:
```bash
npx @stoplight/prism-cli mock openapi.yaml --port 4010
```
- Responses use the `example` values from the spec.
- Prism **validates your requests** against the spec, so it also catches client bugs.
- Add `--dynamic` to generate random data that matches the schemas.

Useful when a new endpoint is designed but not built yet: write the tests against Prism, then switch `baseURL` to staging when the backend is ready.

---

## Lesson 15.6 — Browser-side mocking with `page.route` 🟡
Two flows in this repo open Chrome (3-D Secure card pages, see [Module 11.12](11-real-project-walkthrough.md#1112-add-money-cards--3-d-secure-in-a-browser)). For **browser** traffic, Playwright can intercept requests:
```ts
await page.route('**/api/v1/config', route =>
  route.fulfill({ status: 200, json: { feature_x: true } }));        // stub

await page.route('**/analytics/**', route => route.abort());          // block noise

await page.route('**/api/v1/balance', async route => {
  const response = await route.fetch();                               // call the real server
  const json = await response.json();
  await route.fulfill({ response, json: { ...json, balance: 0 } });   // then modify the answer
});
```
⚠️ `page.route` only sees requests made **by the page**. Calls through the `request` fixture (`APIRequestContext`), which is what every service here uses, are **not** intercepted. For those, use a mock server (Lessons 15.4 and 15.5).

---

## Lesson 15.7 — Simulating failures 💡
| Scenario | How to simulate | What to assert |
|---|---|---|
| 500 / 503 | mock route returns that status | the client reports it clearly and doesn't retry a payment twice |
| Timeout | `delayMs` longer than the client's `requestTimeoutMs` | `BaseApiClient` turns it into a **skip** with "Connection timeout" (see [11.1](11-real-project-walkthrough.md#111-srccorebaseapiclientts)) |
| Malformed JSON | `res.end('<html>oops')` | `res.body` is `null`, not a crash |
| Connection refused | point `baseURL` at a port nothing listens on | `ECONNREFUSED` → skip |
| Flaky dependency | fail the first N calls, then succeed | retry or polling logic works |

```ts
let n = 0;
const flaky: Route = () => (++n <= 2 ? { status: 503 } : { status: 200, json: { ok: true } });
```

---

## Lesson 15.8 — Keeping mocks honest
Mocks drift: the real API changes, the mock doesn't, and tests keep passing against a fiction.
- Build stub bodies from **real recorded responses** (copy them from a `VERBOSE=true` run).
- Validate stub bodies with the same schemas you use for real responses ([Module 14](14-schema-and-contract-testing.md)).
- Prefer OpenAPI-driven mocks (Prism) so the mock changes when the spec changes.
- Keep the real-API suite as the source of truth. Mocks only cover the gaps.

---

### ✍️ Exercise
Using `startMockServer`, write a test proving that a `POST` which takes 5 s is cut off by a 1 s timeout.

<details><summary>Solution</summary>

```ts
test('times out after 1s', async ({ playwright }) => {
  const mock = await startMockServer({ 'POST /slow': () => ({ status: 200, json: {}, delayMs: 5000 }) });
  const request = await playwright.request.newContext({ baseURL: mock.baseURL });
  await expect(request.post('/slow', { timeout: 1000 })).rejects.toThrow(/Timeout 1000ms exceeded/);
  await request.dispose(); await mock.close();
});
```
</details>

### ❓ Knowledge check
1. What is the difference between a stub and a mock?
2. Why can't `page.route` mock the services in this repo?
3. Name two ways to stop mocks drifting from reality.

<details><summary>Answers</summary>

1. A stub only returns canned data. A mock also checks how it was called.
2. The services use `APIRequestContext`, which `page.route` doesn't intercept.
3. Build stubs from recorded real responses; validate them with schemas; generate them from OpenAPI.
</details>

### 📌 Summary
- Real API for backend behaviour. Doubles for your own code and for rare failures.
- `page.route` is for browser traffic; a mock server is for API-client traffic.
- Keep mocks tied to reality with recordings and schemas.

➡️ **Next:** [Module 16 — Beyond REST](16-beyond-rest-graphql-websockets-webhooks.md)
