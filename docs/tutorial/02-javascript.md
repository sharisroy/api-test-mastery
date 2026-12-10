# Module 02 — JavaScript: Beginner to Advanced

> **Previous:** [Module 01](01-programming-fundamentals.md) · **Next:** [Module 03 — TypeScript](03-typescript.md)
>
> **Why JavaScript first?** TypeScript **is** JavaScript plus types. When the tests run, Playwright removes the types and Node.js executes plain JavaScript. Every `async`, `await`, `=>`, `...` and `?.` you see in the project is JavaScript. For a one-page lookup of every keyword, see [keywords-reference.md](keywords-reference.md).

---

## Lesson 2.1 — `var`, `let`, `const`

| Keyword | Re-assign? | Scope | Use in this project |
|---|---|---|---|
| `var` | yes | function (old, confusing) | **never used** (0 occurrences) |
| `let` | yes | block `{ }` | counters, values assigned later |
| `const` | no | block `{ }` | almost everything else |

**Rule of thumb:** start with `const`. Switch to `let` only if you must re-assign.

> ⚠️ `const` stops **re-assignment**, not **change**: `const arr = []; arr.push(1)` is allowed. To make an object truly read-only, TypeScript's `as const` (Module 03) is used.

---

## Lesson 2.2 — Primitive vs reference types

- **Primitives** (`string`, `number`, `boolean`, `null`, `undefined`, `bigint`, `symbol`) are **copied by value**.
- **Objects / arrays / functions** are **reference types**: a variable holds an **address**, so two variables can point to the same object.

```js
const a = { amount: 1000 };
const b = a;          // same object!
b.amount = 5;
console.log(a.amount); // 5
```

### 🏗️ In this project
This is why [AutoPaymentService.ts](../../src/services/autoPayment/AutoPaymentService.ts) builds a **new** object instead of editing the response:
```ts
return { ...res, body: { ...res.body, data: decrypted } };
```
`...` copies properties into a new object (spread, Lesson 2.7), so the original `res` is untouched.

---

## Lesson 2.3 — Type conversion and coercion

- **Conversion** (explicit): `Number("200")` → `200`, `String(200)` → `"200"`.
- **Coercion** (automatic, risky): `"5" * 2` → `10`, `"5" + 2` → `"52"`.

### 🏗️ In this project
[global-setup.ts](../../global-setup.ts) reads environment variables, which are **always strings**, and converts them explicitly:
```ts
return process.env.API_CALL_DELAY_MS !== undefined
    ? Number(process.env.API_CALL_DELAY_MS)     // "0" → 0
    : API_CALL_DELAY_MS_LOCAL;
```
and `process.env.VERBOSE === 'true'` turns the string into a boolean.

Coercion is also something the **backend** gets wrong, and the tests document it: the comment in sendMoneyNegative says *"string/boolean/fractional JSON values for amount aren't rejected as a type mismatch — they're coerced"*.

---

## Lesson 2.4 — Functions and arrow functions

```js
function add(a, b) { return a + b; }        // function declaration
const add2 = function (a, b) { return a + b; }; // function expression
const add3 = (a, b) => a + b;                // arrow function (short form)
```
Arrow-function rules:
- `x => x * 2` (one parameter: brackets optional).
- `(a, b) => { ...; return a + b; }` (with a body you need `return`).
- `() => ({ a: 1 })` (to return an object literal, wrap it in `( )`).

### 🏗️ In this project
Arrows are everywhere (≈2000 uses). Fixtures are arrow functions:
```ts
// src/fixtures/apiFixtures.ts
authService: async ({ request }, use) => { await use(new AuthService(request)); },
```
**Default parameters** are used too:
```ts
// src/utils/dataGenerator.ts
export function randomAmount(min = 90000, max = 100000): number { ... }
```

---

## Lesson 2.5 — Array methods

| Method | Returns | Project example |
|---|---|---|
| `.map(fn)` | new array, each item transformed | `TEST_USERS.primary_account.map(a => ({ mobile: a.mobile, encryptedPin: ... }))` (AutoPaymentFlow) |
| `.filter(fn)` | new array with items that pass | `primary_account.filter(a => a.mobile !== auth.mobile)` (apiFixtures, recipient ≠ sender) |
| `.find(fn)` | first matching item or `undefined` | `history.find(t => t.invoice_id === invoiceId)` (TransactionFlow) |
| `.some(fn)` | `true` if any item matches | `candidates.some(t => regex.test(title))` (NotificationValidator) |
| `.reduce(fn, start)` | one combined value | sum of required notification counts |
| `.forEach(fn)` | nothing (just loops) | archive-report script |
| `.slice(a, b)` | a part of the array/string | `notifications.slice(0, unreadCount)` |
| `.includes(x)` | `true`/`false` | `n.title.includes(spec.text)` |
| `.join(sep)` | a string | `entry.lines.join('\n')` (BaseApiClient) |
| `.at(-1)` | last item | `Logger.getEntries().at(-1)` (BaseApiClient) |
| `.flatMap(fn)` | map then flatten | `this._entries.flatMap(e => e.lines)` (Logger) |

### 🧪 Example
```js
const txs = [{ id: "a", type: "debit" }, { id: "a", type: "credit" }];
const credit = txs.find(t => t.id === "a" && t.type === "credit");
```
This is the same logic as `findByInvoiceId(invoiceId, chargeType)` in [TransactionFlow.ts](../../src/services/transaction/TransactionFlow.ts). A refunded invoice has **two** rows with the same ID, so the charge type is used to pick the right one.

### ✍️ Exercise
From `[{m:"1",ok:true},{m:"2",ok:false},{m:"3",ok:true}]`, get an array of the `m` values where `ok` is true.

<details><summary>Solution</summary>

```js
list.filter(x => x.ok).map(x => x.m); // ["1","3"]
```
</details>

---

## Lesson 2.6 — Objects and destructuring

**Destructuring** pulls values out of objects/arrays into variables.
```js
const res = { status: 200, body: { data: { invoice_id: "x", amount: 1000 } } };
const { status } = res;                         // status = 200
const { invoice_id, amount } = res.body.data;   // two variables at once
const [first, second] = ["a", "b"];             // array destructuring
const { page = 1 } = {};                        // default value → 1
```

### 🏗️ In this project
```ts
// src/services/makePayment/MakePaymentFlow.ts
const { merchant_id, terminal_id } = merchant.body.data;

// tests/sendMoney/sendMoney/sendMoney.spec.ts — destructuring a step's return value
const { user_slug } = await test.step('Find Member', async () => { ... });

// makePaymentNegative.spec.ts — array destructuring of Promise.all
const [r1, r2] = await Promise.all([ ... , ... ]);

// PartnerWebPage.ts — destructuring with defaults
const { otpRequired = true, resendOtp = false, mobilePrefilled = false } = options;
```
Even **test parameters** are destructured: `async ({ memberService, sendMoneyService, testUser }) => { ... }` picks fixtures out of one object (Module 05).

---

## Lesson 2.7 — Spread and rest (`...`)

- **Spread** expands: `{ ...a, x: 1 }` copies `a`'s properties and then adds/overrides `x`. `[...arr, 4]` does the same for arrays.
- **Rest** collects "everything else": `const { a, ...others } = obj;`.

### 🏗️ In this project
Spread builds headers in [BaseApiClient.ts](../../src/core/BaseApiClient.ts):
```ts
return {
    'Content-Type': 'application/json',
    ...(this.token ? { Authorization: `Bearer ${this.token}` } : {}),   // conditionally add
    ...(this.deviceId ? { 'X-Device-Id': this.deviceId } : {}),
    ...(appAgent ? { 'App-Agent': appAgent } : {}),
    ...extra,                                                          // caller overrides last
};
```
Rest **removes** a field from a body before sending it:
```ts
// SendMoneyService.verifyOtp
const { challenge_token, ...body } = data;  // challenge_token goes to a header, the rest is the body
```
And rest **splits** filters in `TransactionService.transactionHistory`: `const { page, per_page, ...filters } = params;`.

---

## Lesson 2.8 — Template literals

Backticks `` ` `` let you insert values with `${...}` and write multiple lines.
```js
const version = "v1";
const path = `/api/${version}/payments`;
```

### 🏗️ In this project
```ts
// src/config/endpoints.ts
const apiPath = (version: string, path: string) => `/api/${version}/${path}`;
detail: (invoiceId: string) => `${endpoint.transactions?.detail}/${invoiceId}`,
```
Test titles too: ``test(`Request payment via SDK: ... (${version}, ${label})`, ...)``.

---

## Lesson 2.9 — Modern operators: optional chaining `?.` and nullish coalescing `??`

- `a?.b` returns `undefined` instead of crashing if `a` is null/undefined.
- `a ?? b` uses `b` only when `a` is `null` or `undefined` (unlike `||`, which also replaces `0` and `""`).

```js
const res = {};
res.body?.data?.invoice_id   // undefined, no crash
0 || 5   // 5   ← || treats 0 as "missing"
0 ?? 5   // 0   ← ?? keeps 0
```

### 🏗️ In this project
```ts
// src/config/env.config.ts
paywebBaseURL: config.web?.web_url as string,
endpoints: config.endpoint ?? config.endpoints,
// src/services/payweb/LimitService.ts
const id = mapping.body?.data?.user_profile_mapping?.[0]?.id;   // ?.[0] also works on arrays
```

---

## Lesson 2.10 — Scope, hoisting, closures, execution context

- **Hoisting:** function declarations can be called before the line where they are written. `let`/`const` cannot be used before their line (the "temporal dead zone").
- **Execution context:** every function call gets its own private set of variables.
- **Closure:** a function **remembers** variables from where it was created, even after that outer function has finished.

```js
function makeCounter() {
  let n = 0;
  return () => ++n;     // remembers n
}
const next = makeCounter();
next(); next(); // 2
```

### 🏗️ In this project
Closures carry the **release** callback in [AuthFlow.ts](../../src/services/auth/AuthFlow.ts):
```ts
return {
    session,
    account,
    release: () => releaseAccount(account.mobile, preferredIndex + attempt),
};
```
Later, a test calls `pooled.release()`. The arrow function still remembers `account` and `attempt` from the moment it was created.

A **module-level** variable acts like a closure too: `const recipientSlugCache = new Map()` in [apiFixtures.ts](../../src/fixtures/apiFixtures.ts) lives for the whole worker process and caches lookups.

**Hoisting in action:** helper `function`s at the top of spec files (for example `claimAccountForLogin` in auth.spec.ts) could legally be placed anywhere in the file.

---

## Lesson 2.11 — `this`

`this` is "the object the method was called on".
```js
const client = {
  token: "abc",
  show() { return this.token; }
};
client.show(); // "abc"
```
Arrow functions do **not** have their own `this`; they use the surrounding one. That is why arrow callbacks inside class methods can safely use `this`.

### 🏗️ In this project
```ts
// BaseApiClient.get — `this` is the AuthService/MemberService/... instance
const reqHeaders = this.headers(extraHeaders);
const r = await this.perform('GET', path, reqHeaders, params,
    () => this.request.get(path, { ... }));   // arrow keeps `this`
```

---

## Lesson 2.12 — Classes and inheritance

A **class** is a blueprint for objects. `extends` creates a child class that **inherits** everything from its parent.
```js
class Animal { speak() { return "..."; } }
class Dog extends Animal { speak() { return "woof"; } }   // override
new Dog().speak(); // "woof"
```

### 🏗️ In this project
Every service inherits from one base class:
```mermaid
classDiagram
    BaseApiClient <|-- AuthService
    BaseApiClient <|-- MemberService
    BaseApiClient <|-- SendMoneyService
    BaseApiClient <|-- TopUpService
    BaseApiClient <|-- TopUpPackageService
    BaseApiClient <|-- MakePaymentService
    BaseApiClient <|-- AddMoneyService
    BaseApiClient <|-- AutoPaymentService
    BaseApiClient <|-- TransactionService
    BaseApiClient <|-- WithdrawMoneyService
    BaseApiClient <|-- CustomerCXService
    BaseApiClient <|-- BackofficeService
    BaseApiClient <|-- LimitService
    class BaseApiClient {
      #requestTimeoutMs = 3000
      +get() post() put() patch() delete()
      #headers()
      #beforeRequest()
    }
```
```ts
export class SendMoneyService extends BaseApiClient {
    async createInvoice(data: {...}) {
        return this.post<CreateInvoiceResponse>(ENDPOINTS.sendMoney.invoice, data);
    }
}
```
`SendMoneyService` never writes HTTP code itself. It **inherits** `post()` from `BaseApiClient`.

Custom **error classes** also use inheritance:
```ts
export class LoginRateLimitedError extends Error {
    constructor(mobile: string) {
        super(`Login rate limited for account: ${mobile}`);  // call parent constructor
        this.name = 'LoginRateLimitedError';
    }
}
```
`super(...)` calls the parent's constructor. Later, `e instanceof LoginRateLimitedError` checks which kind of error happened.

---

## Lesson 2.13 — Modules: `import` / `export` / `require`

Each file is a **module**. You **export** what others may use, and **import** what you need.
```ts
// a.ts
export const X = 1;
export function f() {}
export default function main() {}
// b.ts
import main, { X, f } from './a';
import * as fs from 'fs';            // everything as one object
import type { APIRequestContext } from '@playwright/test'; // types only, removed at runtime
```
**CommonJS** (the older Node style) uses `require` / `module.exports`. The two report scripts use it: [scripts/archive-report.js](../../scripts/archive-report.js) has `const { join } = require('path');`. `package.json` says `"type": "commonjs"` and tsconfig says `"module": "commonjs"`.

The project imports with **path aliases** such as `@services/...` and `@utils/...` instead of long `../../..` paths (configured in [tsconfig.json](../../tsconfig.json), see Module 03).

It also imports **JSON files** directly: `import users from '../../test-data/users.json';` (allowed by `resolveJsonModule: true`).

---

## Lesson 2.14 — Callbacks

A **callback** is a function you pass to another function, which calls it later.
```js
setTimeout(() => console.log("1 second later"), 1000);
[1,2].map(n => n * 2);  // the arrow is a callback
```

### 🏗️ In this project
- `page.on('framenavigated', (frame) => { ... })` in [PartnerWebPage.ts](../../src/utils/PartnerWebPage.ts) runs the callback on every browser navigation.
- `LimitService.withLimit(userSlug, code, fn)` takes a callback `fn` and runs it while a limit is active.
- `BaseApiClient.perform(..., exec)`: `exec` is a callback that performs the actual HTTP call.

---

## Lesson 2.15 — Promises ⭐

### 📖 What is a Promise?
A **Promise** is an object that represents a value that **is not ready yet but will be later**, like a receipt with an order number at a coffee shop. It is always in one of three states:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Fulfilled: resolve(value)
    Pending --> Rejected: reject(error) / throw
```

### 📖 Why does it matter?
Network calls take time (milliseconds to seconds). JavaScript does not freeze while it waits. The HTTP call immediately returns a **Promise**, and you get the real response when the Promise is fulfilled. **Every API call in this project returns a Promise.**

### 🧪 Beginner example
```js
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve("done!"), 1000);   // fulfil after 1s
});
p.then(value => console.log(value))           // "done!"
 .catch(err => console.error(err))            // runs if rejected
 .finally(() => console.log("always"));
```

### 🏗️ In this project: the `sleep` pattern
The project creates Promises to **wait**, for example in [BaseApiClient.ts](../../src/core/BaseApiClient.ts):
```ts
protected async beforeRequest(): Promise<void> {
    await new Promise((resolve) => setTimeout(resolve, ENV.apiCallDelayMs));
}
```
Line by line:
1. `new Promise((resolve) => ...)` creates a pending Promise. You receive a `resolve` function.
2. `setTimeout(resolve, ms)` asks Node to call `resolve` after `ms` milliseconds.
3. `await` pauses this function until the Promise is fulfilled. Net effect: "sleep for ms".
4. `Promise<void>` (TypeScript) says the function's Promise fulfils with **no value**.

### Other Promise tools used
| Tool | Meaning | Project example |
|---|---|---|
| `.catch(() => null)` | turn a rejection into a value | `await res.json().catch(() => null)` (the body might not be JSON) |
| `Promise.all([p1, p2])` | run in parallel, wait for all | concurrent confirm test in [makePaymentNegative.spec.ts](../../tests/payment/makePayment/makePaymentNegative.spec.ts) |
| caching a Promise | share one in-flight request | `recipientSlugCache.set(mobile, lookup)` stores the **Promise** itself, so parallel tests wait on the same lookup |
| `Promise<T>` type | "a Promise that gives a T" | `async getHistory(...): Promise<TransactionListItem[]>` |
| `Awaited<T>` type | "what T gives once awaited" | `type FullLoginSession = Awaited<ReturnType<AuthFlow['fullLogin']>>` |

### ⚠️ Common mistakes
- **Forgetting `await`**: `const res = service.get(...)` gives you a *Promise*, not the response. `res.status` is then `undefined`.
- **Floating Promise:** calling an async function without awaiting it, so errors are silently lost. The one intentional case is marked with `void`: `void AllureReport.attachText(...)` in PartnerWebPage (explicitly "fire and forget").

---

## Lesson 2.16 — `async` / `await` ⭐

- `async function` **always returns a Promise**.
- Inside it, `await somePromise` pauses **only this function** until the Promise settles, then gives you the value (or throws the error).
- Errors from an awaited Promise can be caught with normal `try/catch`.

```js
async function getStatus() {
  try {
    const res = await fetch("https://api.github.com/zen");
    return res.status;
  } catch (e) {
    console.error("network failed", e);
  }
}
```

### 🏗️ In this project
Every test body is async:
```ts
test('Get operator status', { tag: ['@sanity'] }, async ({ topUpService }) => {
    const res = await topUpService.getOperatorStatus();   // wait for HTTP
    expect(res.status, 'Get operator status returns 200 OK').toBe(HTTP.OK);
});
```
Flows chain several awaited calls in order ([SendMoneyFlow.ts](../../src/services/sendMoney/SendMoneyFlow.ts)): `await findReceiver` → `await createInvoice` → `await confirm` → `await verifyOtp`. Each step needs the previous step's result, so they **must** run one after another.

---

## Lesson 2.17 — The event loop

JavaScript runs on **one thread**. When you `await` a network call, Node hands the work to the operating system, runs other ready code, and then comes back when the response arrives. The **event loop** is the scheduler that does this.

```mermaid
flowchart LR
    A[Your code runs] -->|await HTTP| B[OS does network I/O]
    A --> C[Event loop runs other ready callbacks]
    B -->|response ready| D[Callback queue]
    D --> C
    C -->|resume after await| A
```

**Why testers care:** `setTimeout(fn, 1000)` means "*at least* 1 s", and timing-based checks can be flaky. That is why the project uses **polling** (`expect.poll`) instead of fixed sleeps when it waits for balances to change (Module 05).

> In Playwright, **parallelism comes from separate worker processes** (each has its own event loop), not from threads.

---

## Lesson 2.18 — JSON

**JSON** (JavaScript Object Notation) is the text format APIs use.
```js
JSON.stringify({ a: 1 })         // '{"a":1}'   object → text
JSON.stringify(obj, null, 2)     // pretty-printed with 2-space indent
JSON.parse('{"a":1}')            // { a: 1 }    text → object
```

### 🏗️ In this project
- [Logger.ts](../../src/core/Logger.ts): `` `Body: ${JSON.stringify(body, null, 2)}` `` pretty-prints responses into reports.
- [env.config.ts](../../src/config/env.config.ts): `JSON.parse(fs.readFileSync(localPath, 'utf-8'))` reads the environment file.
- [TokenizationFlow.ts](../../src/services/autoPayment/TokenizationFlow.ts): `JSON.parse(decrypted.toString('utf-8'))` after AES decryption.
- Error messages: `` throw new Error(`Invoice failed: ${JSON.stringify(invoice.body)}`) ``.

---

## Lesson 2.19 — The Fetch API

`fetch(url, options)` is the built-in HTTP client in browsers and in Node 18+.
```js
const res = await fetch("https://webhook.site/token", { method: "POST" });
if (!res.ok) throw new Error(`status ${res.status}`);
const body = await res.json();
```

### 🏗️ In this project
Most calls use **Playwright's** request client (Module 05). `fetch` is used **only** in [CallbackInbox.ts](../../src/utils/CallbackInbox.ts) to talk to the third-party `webhook.site` service, which captures the asynchronous callback in the auto-payment flow. Those calls deliberately bypass the Allure logging.

---

## Lesson 2.20 — Error handling in depth

| Technique | Project example |
|---|---|
| Throw with context | `` throw new Error(`OTP verify failed: ${JSON.stringify(verify.body)}`) `` |
| Custom error class | `LoginRateLimitedError`, `TokenizationRateLimitedError` |
| `instanceof` to branch | `if (e instanceof LoginRateLimitedError) { lockAccountForCooldown(...) } else { throw e; }` |
| Narrow unknown errors | `err instanceof Error ? err.message : String(err)` (BaseApiClient) |
| Swallow on purpose (best effort) | `catch { /* already gone is fine */ }` in AccountPool |
| Re-throw after logging | `logStepFailure(...)` in PartnerWebPage logs, takes a screenshot, then `throw error` |
| `finally` cleanup | releasing account locks, restoring 2FA, removing limits |

---

## Lesson 2.21 — Functional programming ideas

- **Pure functions:** same input → same output, no side effects. Examples: `last4Digits(value)` in [AddMoneyFlow.ts](../../src/services/addMoney/AddMoneyFlow.ts) and `titleCaseFromDirName` in apiFixtures.
- **Higher-order functions:** functions that take or return functions. Examples: `withLimit(..., fn)`, and `versioned(group)` in [endpoints.ts](../../src/config/endpoints.ts), which uses `Object.fromEntries(versions.map(...))`.
- **Immutability:** build new objects with spread instead of mutating.

```ts
// endpoints.ts — turn {versions:["v1","v2"], invoice:"x"} into {v1:{invoice:"/api/v1/x"}, v2:{...}}
function versioned(group: VersionedGroup) {
  const { versions, ...paths } = group;
  return Object.fromEntries(
    versions.map((v) => [
      v,
      Object.fromEntries(Object.entries(paths).map(([name, p]) => [name, apiPath(v, p)])),
    ]),
  );
}
```
Line by line: rest-destructure `versions` away from the paths → for each version `v` → build `[v, {...}]` pairs → convert `Object.entries` (pairs) back to an object with `Object.fromEntries`.

---

### ✍️ Module exercise
Write an async function `waitUntil(check, timeoutMs)` that calls `check()` every 500 ms until it returns `true`, or throws after `timeoutMs`.

<details><summary>Solution</summary>

```js
async function waitUntil(check, timeoutMs) {
  const deadline = Date.now() + timeoutMs;
  while (Date.now() < deadline) {
    if (await check()) return;
    await new Promise(r => setTimeout(r, 500));
  }
  throw new Error(`condition not met within ${timeoutMs}ms`);
}
```
This is the same pattern as `CallbackInbox.waitForRequest`. In tests, prefer Playwright's built-in `expect.poll`.
</details>

### ❓ Knowledge check
1. What does `await` do to the *rest of the program*?
2. What is the difference between `||` and `??`?
3. Why does the project store a **Promise** (not a value) in `recipientSlugCache`?
4. What does `const { challenge_token, ...body } = data` do?

<details><summary>Answers</summary>

1. Nothing. It pauses only the current async function, and the event loop keeps running other work.
2. `||` falls back on any "falsy" value (`0`, `""`, `false`). `??` falls back only on `null`/`undefined`.
3. So that two tests asking at the same moment share one in-flight HTTP request instead of making two (this avoids rate limits).
4. It removes `challenge_token` into its own variable and puts every other property into `body`.
</details>

### 📌 Summary
Promises and async/await are the heart of API automation. Destructuring, spread/rest, template literals, `?.` and `??` make up most of the project's syntax. Classes + `extends` give the service layer its shape.

➡️ **Next:** [Module 03 — TypeScript](03-typescript.md)
