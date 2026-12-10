# Keywords & API Reference — every keyword used in this project

> A lookup page. For each **keyword, symbol, built-in or library API** you'll find: what it means, a tiny example, and **where this project uses it**. Entries are grouped by kind and sorted A→Z inside each group.
> Counts like "(×1873)" are approximate occurrences in the repo's code.
>
> Sections: [A. JavaScript keywords](#a-javascript-language-keywords) · [B. TypeScript-only keywords & types](#b-typescript-only-keywords--types) · [C. Operators & symbols](#c-operators--symbols) · [D. Built-in objects & functions](#d-built-in-objects--functions) · [E. Promise in depth](#e-promise-in-depth) · [F. Node.js APIs](#f-nodejs-apis) · [G. Playwright APIs](#g-playwright-apis) · [H. Allure & dotenv APIs](#h-allure--dotenv-apis) · [I. Project-specific terms](#i-project-specific-vocabulary)

---

## A. JavaScript language keywords

| Keyword | Meaning | Mini example | In this project |
|---|---|---|---|
| `async` | marks a function that returns a **Promise** and may use `await` (×1873) | `async () => {}` | every test body, fixture, service method |
| `await` | pause this async function until a Promise settles; gives its value or throws (×2860) | `const r = await svc.get()` | every API call |
| `break` | leave a loop or `switch` case | `break;` | `auth` fixture loop after a successful login; `switch` in TransactionValidator |
| `case` | one branch of a `switch` | `case 'send_money':` | TransactionValidator |
| `catch` | handle an error thrown in `try` (×78) | `catch (e) {}` / `catch {}` | AccountPool, BaseApiClient, PartnerWebPage |
| `class` | define a blueprint for objects (×35) | `class A {}` | all services, flows, validators, Logger |
| `const` | block-scoped constant binding | `const x = 1` | everywhere |
| `constructor` | method that runs when `new` creates an object | `constructor(private s: S) {}` | BaseApiClient, flows, error classes |
| `continue` | skip to the next loop iteration (×15) | `continue;` | `loginWithPooledAccount` after a rate limit; biometric pool walk |
| `default` | (1) `switch` fallback; (2) `export default` | `default: break;` | TransactionValidator; config files |
| `delete` | ⚪ JS operator to remove a property, **not used**. `.delete()` methods on Map/request are different things | — | `recipientSlugCache.delete(mobile)`, `this.delete(...)` (HTTP) |
| `do … while` | loop that runs at least once | `do {…} while (c)` | wrong-PIN / OTP retry loops, `randomPaymentAmount` |
| `else` | alternative branch of `if` | `if (a) {} else {}` | many |
| `export` | make a name importable by other files | `export function f(){}` | every module |
| `export default` | the module's main export | `export default defineConfig({...})` | playwright.config.ts, global-setup.ts, allurerc.mjs |
| `extends` | (1) class inheritance; (2) generic constraint (TS) (×21) | `class S extends BaseApiClient` | all services; `LoginRateLimitedError extends Error`; `<T extends {mobile:string}>` |
| `false` / `true` | boolean literals | `trust_this_device: true` | everywhere |
| `finally` | always runs after try/catch (×261) | `finally { release(); }` | cleanup everywhere |
| `for` | counter loop (×24) | `for (let i=0;i<n;i++)` | AuthFlow, AccountPool, randomDigits |
| `for … of` | iterate the values of an array/iterable (×39) | `for (const x of list)` | data-driven checks, version loops |
| `function` | declare a function | `function f() {}` | helpers in utils/specs |
| `if` | conditional | `if (!token) throw …` | everywhere |
| `import` | bring in exports from another module | `import { HTTP } from '@constants/statusCodes'` | every file |
| `import * as X` | import the whole module as one object | `import * as fs from 'fs'` | env.config.ts, AccountPool.ts |
| `in` | ⚪ "property exists" check, not used | `'a' in obj` | — |
| `instanceof` | is this object created by that class? (×14) | `e instanceof LoginRateLimitedError` | error branching, `err instanceof Error` |
| `let` | block-scoped variable that can change (×279) | `let attempts = 0` | counters, values set later |
| `new` | create an object from a class/constructor | `new MemberService(request)` | services, `new Promise`, `new Set`, `new URL`, `new Error` |
| `null` | intentional "no value" | `let x: string \| null = null` | auth fixture, `.catch(() => null)` |
| `of` | part of `for…of` | — | — |
| `require` | CommonJS import (×6) | `const { join } = require('path')` | scripts/*.js, env.config (`require('os')`) |
| `return` | give back a value / exit a function | `return res.body.data` | everywhere |
| `static` | member on the class itself, not instances (×53) | `static info() {}` → `Logger.info()` | Logger, all validators, CallbackInbox.create |
| `super` | call the parent class's constructor/method | `super(message)` | `LoginRateLimitedError`, `TokenizationRateLimitedError` |
| `switch` | multi-branch on one value | `switch (tx.type) {…}` | TransactionValidator |
| `this` | the current object (×200) | `this.request.get(...)` | services, Logger (`this._entries`) |
| `throw` | raise an error (×89) | `throw new Error('...')` | flows, AccountPool |
| `try` | start a block whose errors can be caught (×286) | `try {…}` | everywhere |
| `typeof` | (JS) type name of a value as a string; (TS) type of a variable (×35) | `typeof x === 'string'` | TransactionValidator, BaseApiClient; `typeof TX_STATUS` |
| `undefined` | "not set" | `if (x !== undefined)` | optional checks everywhere |
| `var` | old-style variable, **never used** (0) | — | — |
| `void` | (JS) evaluate and discard a Promise; (TS) "returns nothing" (×60) | `void attach(...)` | PartnerWebPage (fire-and-forget), `Promise<void>` |
| `while` | loop while a condition is true (×19) | `while (Date.now() < deadline)` | CallbackInbox, AccountPool |
| `yield`, `function*`, `switch(true)`, `with`, `label:` | ⚪ not used | — | — |

---

## B. TypeScript-only keywords & types

| Keyword / type | Meaning | In this project |
|---|---|---|
| `abstract` | class/method that must be subclassed. ⚪ **not used** | — |
| `any` | disable type checking (×29) | `let config: any`, `amount as any` in negative tests |
| `as` | type assertion "treat as this type" | `res.body as ApiEnvelope<T>`, `users as {...}` |
| `as const` | make literals exact + readonly (×19) | all constants files, `['v1','v2'] as const` |
| `Array<T>` / `T[]` | array type | `TestUser[]`, `Array<{id:string}>` |
| `Awaited<T>` | the value a Promise resolves to (×13) | `Awaited<ReturnType<AuthFlow['fullLogin']>>` |
| `boolean`, `number`, `string` | primitive types | everywhere |
| `declare`, `namespace`, `enum`, `implements`, `satisfies`, `Omit`, `Readonly` | ⚪ not used | — |
| generic `<T>` | type parameter (×26 declarations) | `get<T>()`, `claimAccount<T extends …>`, `withLimit<T>` |
| `import type` | import only types (erased at runtime) | apiAssertions.ts, AuthFlow.ts, specs |
| `interface` | named object shape (×126) | ApiEnvelope, ApiResponse, all `*ResModel` |
| indexed access `T['k']` | type of a property | `AuthService['login']` |
| `keyof` | union of an object type's keys (×6) | `keyof typeof TX_STATUS`, `key as keyof TwoFaResponse` |
| `KeyObject` | Node crypto key type | TokenizationCrypto.ts |
| literal type | an exact value as a type | `'v1' \| 'v2'`, `'accepted' \| 'failed'` |
| `never` | never returns (always throws) | `logStepFailure(): Promise<never>` |
| `override` | explicitly overrides a parent member (×12) | `protected override headers()`, `override requestTimeoutMs` |
| `Partial<T>` | all properties optional | `LimitV2Response`, `ServiceLimit` |
| `Pick<T,K>` | keep only some properties | `Pick<ApiResponse<T>,'status'\|'body'>`, `WalletTokenRef` |
| `private` | only accessible inside the class (×33) | `private async perform`, `private static _entries` |
| `Promise<T>` | a Promise that resolves to T (×49) | `Promise<void>`, `Promise<ApiResponse<T>>` |
| `protected` | the class + subclasses (×14) | `protected request`, `protected headers()` |
| `public` | default visibility (rarely written) | implicit on service methods |
| `readonly` | assign once (×3) | `private readonly uuid`, `readonly T[]` |
| `Record<K,V>` | object type with keys K and values V (×42) | `Record<string,string>` headers, `Record<CardBrand,number>` |
| `ReturnType<F>` | return type of a function type | auth.spec.ts, AuthFlow.ts |
| `type` | type alias | `type LimitType = 'daily' \| 'monthly'` |
| union `A \| B` | one of | `string \| null`, `LoginResponse \| ValidateOtpResponse` |
| intersection `A & B` | both | `VersionedGroup`, AuthService.login param |
| `unknown` | safe "anything", must narrow before use (×34) | `isConnectionError(err: unknown)` |
| `?` (optional property/param) | may be undefined | `note?: string`, `mobile?: string` |
| `!` (non-null assertion) | "trust me, not null" (×86) | `headers()['x-challenge-token']!`, `tx!.type` |

---

## C. Operators & symbols

| Symbol | Name | Example in project |
|---|---|---|
| `=` | assignment | `attempts = 0` |
| `===` / `!==` | strict (in)equality | `res.status === HTTP.OK` |
| `+ - * / %` | arithmetic, `%` = remainder | `amount % 1000 === 0` |
| `++` / `+=` | increment / add-assign | `attempts++` |
| `> < >= <=` | comparison | `res.status() >= 500` |
| `&&` / `\|\|` / `!` | and / or / not | `headers()['a'] \|\| headers()['A']` |
| `??` | nullish coalescing (×79) | `opts.priority ?? 9999` |
| `?.` | optional chaining (×96) | `config.web?.web_url`, `mapping.body?.data?.x?.[0]?.id` |
| `? :` | ternary (inline if/else) | `brand === 'master' ? completeMastercardFlow(...) : completeVisaFlow(...)` |
| `...` | spread / rest (×117) | `{ ...SDK_HEADERS, 'Payment-Reference-Token': t }`, `const { a, ...rest } = obj` |
| `=>` | arrow function (×1963) | `(x) => x * 2` |
| `` ` ${} ` `` | template literal (×533) | `` `/api/${version}/${path}` `` |
| `{ a, b } =` | object destructuring | `const { merchant_id, terminal_id } = merchant.body.data` |
| `[a, b] =` | array destructuring | `const [r1, r2] = await Promise.all([...])` |
| `/…/flags` | regular expression literal | `/^[0-9a-f-]{36}$/`, `/\D/g` |
| `//`, `/* */`, `/** */` | comments; `/** */` = JSDoc shown on hover | everywhere |
| `@name/...` | import path alias | `@services/auth/AuthService` |
| `<T>` | generic type argument | `this.post<CreateInvoiceResponse>(...)` |
| `_` numeric separator | readability only | `60_000`, `5_000_001` |
| `#` | ⚪ JS private fields, not used (TS `private` instead) | — |

---

## D. Built-in objects & functions

| API | Meaning | In this project |
|---|---|---|
| `Array.isArray(x)` | is it an array? | NotificationValidator |
| `arr.at(i)` | item at index (negative = from end) | `Logger.getEntries().at(-1)` |
| `arr.filter(fn)` | keep matching items | recipient pool excludes sender |
| `arr.find(fn)` | first match or undefined | history row by invoice_id |
| `arr.flatMap(fn)` | map + flatten | `Logger.getLogs()` |
| `arr.forEach(fn)` | loop, no return value | open-archived-report.js |
| `arr.includes(x)` / `str.includes(x)` | contains? | notification title contains text |
| `arr.join(sep)` | array → string | `entry.lines.join('\n')` |
| `arr.length` | number of items | everywhere |
| `arr.map(fn)` | transform each item | TOKENIZATION_CUSTOMERS |
| `arr.push(x)` | add to end | Logger entries, `annotations.push` |
| `arr.reduce(fn, init)` | fold into one value | `change2Fa`, required notification count |
| `arr.reverse()` / `arr.sort()` | order | archive scripts (newest first) |
| `arr.slice(a,b)` / `str.slice` | sub-part | `mobile.slice(-6)` (OTP), unread notifications |
| `arr.some(fn)` | any match? | template matching |
| `console.log / error / warn` | print to the terminal | Logger, env.config fallback warning |
| `Date.now()` | milliseconds since 1970 | polling deadlines, JWT `iat` |
| `new Date()` / `getFullYear()`… | date parts | archive-report timestamp |
| `Error` / `new Error(msg)` | error object (`.message`, `.name`) | flows, custom error classes |
| `JSON.parse(text)` | text → object | env.config, decrypted payloads, lock files |
| `JSON.stringify(v, null, 2)` | object → (pretty) text | Logger, error messages |
| `Map` (`get/set/delete`) | key→value store | `recipientSlugCache` |
| `Math.floor(x)` | round down | random helpers |
| `Math.random()` | random in [0,1) | `randomAmount`, `randomJump` |
| `Number(x)` | convert to a number | `API_CALL_DELAY_MS`, archive index |
| `num.toFixed(2)` | number → string with 2 decimals | poysha → "10.00" |
| `Object.entries(o)` | `[key, value]` pairs | `versioned()`, history filters |
| `Object.fromEntries(pairs)` | pairs → object | `versioned()`, history filters |
| `Object.keys(o)` | list of keys | `change2Fa`, limit comparison |
| `Object.values(o)` | list of values | `Object.values(TX_STATUS)` |
| `RegExp` `.test()` / `str.match()` / named groups `(?<amount>…)` | pattern matching | NotificationValidator, BaseApiClient |
| `Set` (`add/has/size`) | unique values | `CONNECTION_ERROR_CODES`, `visited` in claimAccount |
| `setTimeout(fn, ms)` | run fn later (×110) | sleep pattern, polling |
| `String(x)` | convert to string | error message fallback |
| `str.padStart(n, '0')` | left-pad | `"7"` → `"07"` in timestamps / log sequence |
| `str.replace(re, fn)` | replace text | `titleCaseFromDirName`, regex escaping |
| `str.split(sep)` | string → array | test path segments in `_testLogger` |
| `str.startsWith(x)` / `str.toUpperCase()` | string helpers | `CONFIG_PATH` `~`, title case |
| `fetch(url, opts)` | built-in HTTP (Node 18+) | CallbackInbox (webhook.site) |
| `new URL(str)` / `.searchParams.get()` / `.hostname` | parse URLs | PartnerWebPage, NotificationValidator.extractIconKey |

---

## E. `Promise` in depth

**`Promise`** is an object for a result that arrives **later**. Its states are *pending → fulfilled (value)* or *pending → rejected (error)*.

| Promise API | Meaning | Project usage |
|---|---|---|
| `new Promise((resolve, reject) => …)` | create one manually (×27) | `await new Promise(r => setTimeout(r, ms))` = sleep (BaseApiClient, AuthFlow, CallbackInbox, NotificationValidator, specs) |
| `await p` | get the value / throw the error | everywhere |
| `p.then(fn)` | run fn with the value (older style) | rarely; `await` is preferred |
| `p.catch(fn)` | handle a rejection | `res.json().catch(() => null)`, `fetch(...).catch(() => {})`, `lookup.catch(() => cache.delete(...))` |
| `p.finally(fn)` | always run | (the project uses try/finally instead) |
| `Promise.all([p1, p2])` | run concurrently, wait for all, reject if any rejects (×3) | concurrent-confirm tests |
| `Promise.race`, `Promise.allSettled`, `Promise.any` | ⚪ not used | — |
| `Promise<T>` (TS) | the type | `Promise<void>`, `Promise<never>`, `Promise<ApiResponse<T>>` |
| `Awaited<T>` (TS) | unwrap the Promise type | AuthFlow session types |
| a cached Promise | share one in-flight call | `recipientSlugCache: Map<string, Promise<string>>` |
| IIFE `(async () => {…})()` | start an async block immediately and keep its Promise | `resolveRecipientSlug` in apiFixtures |

```ts
// Sleep helper used across the project
await new Promise((resolve) => setTimeout(resolve, 1000));
// 1) a pending promise  2) setTimeout calls resolve after 1s  3) await continues after that
```
**Most common bug:** forgetting `await`. You then hold a Promise, and `res.status` is `undefined`.

---

## F. Node.js APIs

| API | Module | Meaning | Where |
|---|---|---|---|
| `Buffer.from(x, 'base64'\|'hex'\|'utf-8')`, `.toString(enc)`, `Buffer.concat` | global | binary data ⇄ text | crypto utils, JwtGeneratorService |
| `createCipheriv` / `createDecipheriv('aes-256-cbc', key, iv)` | crypto | AES encryption | TokenizationCrypto |
| `createPrivateKey` / `createPublicKey({format:'der',type})` | crypto | parse RSA keys | TokenizationCrypto |
| `createSign('RSA-SHA256').update().sign(key,'base64url')` | crypto | signature | JwtGeneratorService |
| `publicEncrypt` / `privateDecrypt` (+ `constants.RSA_PKCS1_OAEP_PADDING` / `RSA_PKCS1_PADDING`) | crypto | RSA encrypt/decrypt | CardEncryption, TokenizationCrypto |
| `sign` / `verify('sha256', …)` | crypto | RSA sign/verify | TokenizationCrypto |
| `randomBytes(16)` | crypto | secure random bytes | generateDeviceId |
| `randomUUID()` | crypto | random UUID v4 | order/request IDs |
| `fs.readFileSync(p,'utf-8')` | fs | read a file | env.config, AccountPool, scripts |
| `fs.writeFileSync(p, data, {flag:'wx'})` | fs | write; `wx` = create exclusively | AccountPool locks |
| `fs.existsSync`, `readdirSync({withFileTypes})`, `unlinkSync`, `rmSync({recursive,force})`, `mkdirSync`, `cpSync` | fs | file system ops | AccountPool, global-setup, scripts |
| `path.resolve`, `path.join`, `basename`, `relative`, `sep` | path | build paths portably | env.config, AccountPool, apiFixtures |
| `__dirname` | CommonJS global | folder of the current file | env.config, scripts |
| `os.homedir()` | os | home folder | CONFIG_PATH `~` expansion |
| `execFileSync(bin, args, {stdio:'inherit'})` | child_process | run a program | open-archived-report.js |
| `process.env.X` | process | environment variables | global-setup, env.config |
| `process.pid` / `process.kill(pid, 0)` | process | own PID / "is the process alive?" | AccountPool |
| `process.cwd()` | process | current directory | AccountPool LOCK_DIR |
| `process.argv[2]` / `process.exit(1)` | process | CLI args / exit code | open-archived-report.js |
| error `.code` (`'EEXIST'`, `'ECONNREFUSED'`…) | system errors | why a system call failed | AccountPool, BaseApiClient |

---

## G. Playwright APIs

### Test runner (`@playwright/test`)
| API | Meaning | Where |
|---|---|---|
| `defineConfig({...})` | typed config | playwright.config.ts |
| `test(title, {tag}, fn)` | declare a test | all specs |
| `test.describe(title, fn)` | group tests | specs (×58) |
| `test.step(title, fn)` | named report step; returns fn's value (×1080) | specs |
| `test.beforeAll / afterAll` | hooks | auth.spec, makePaymentNegative |
| `test.skip(cond, reason)` | skip (conditionally) | BaseApiClient, specs |
| `test.setTimeout(ms)` | per-test timeout (×82) | long e2e tests |
| `test.info()` | current TestInfo (×100) | annotations, attach, workerIndex |
| `test.extend<T, W>({...})` | define custom fixtures | apiFixtures.ts |
| `[fn, { scope: 'worker' }]` | worker-scoped fixture | `auth` |
| `[fn, { auto: true }]` | always-on fixture | `_testLogger` |
| `use(value)` | hand the fixture value to the test | every fixture |
| `testInfo.workerIndex / title / titlePath / file / status / project.testDir` | info about the running test | apiFixtures, specs |
| `testInfo.attach(name, {body, contentType})` | add an attachment to the report | BaseApiClient, attachApiLogs |
| `testInfo.annotations.push({type, description})` | key/value notes in the report | balance/limit before→after |
| `workerInfo.workerIndex` | worker number in worker fixtures | `auth`, recipient fixtures |
| `expect(v, msg)` + matchers | assertion (see Module 05 for all matchers) | everywhere |
| `expect.poll(fn, {timeout, intervals, message})` | retry until the matcher passes (×45) | balances, notifications |
| `await expect(locator).toBeVisible()/toBeDisabled()` | web-first assertions | requestPaymentWebNegative |

### HTTP (`APIRequestContext`, `APIResponse`)
| API | Where |
|---|---|
| fixture `request` | every service |
| `playwright.request.newContext({ baseURL, extraHTTPHeaders })` | `auth`, `recipientAuth` |
| `request.get/post/put/patch/delete(url, { headers, params, data, timeout })` | BaseApiClient, sdkPost |
| `request.dispose()` | fixtures |
| `res.status()`, `res.json()`, `res.headers()`, `res.url()` | BaseApiClient, sdkPost |

### Browser (`page`, used by 2 features)
| API | Meaning | Where |
|---|---|---|
| fixture `page` | a browser tab | addMoney, requestPaymentWeb specs |
| `page.goto(url)` | navigate | PartnerWebPage |
| `page.waitForURL(predicate, {timeout})` | wait for navigation | PartnerWebPage |
| `page.locator(css)` / `.first()` / `.fill()` / `.press()` / `.click()` / `.waitFor({state})` | find + act + wait | PartnerWebPage |
| `page.getByRole('button', {name})` / `page.getByText(text)` | accessible locators | web checkout |
| `page.frameLocator('iframe')` | elements inside an iframe | Visa OTP |
| `page.selectOption(sel, value)` / `page.click(sel)` | form actions | Mastercard ACS |
| `page.on('framenavigated', cb)` / `page.mainFrame()` | navigation events | URL tracking |
| `page.url()` / `page.screenshot()` | state / image | failure context |
| types `Page`, `Locator`, `FrameLocator`, `TestInfo`, `APIRequestContext`, `APIResponse` | TS types | imports |

### CLI
`npx playwright test [path] [-g title] [--grep @tag] [--grep-invert] [--workers=N] [--retries=N] [--list] [--ui] [--debug] [--shard=i/n]`, `npx playwright show-report <dir>`, `npx playwright install chrome`, `npx playwright --version`.

---

## H. Allure & dotenv APIs

| API | Package | Where |
|---|---|---|
| `step(name, fn)` | allure-js-commons | BaseApiClient (each HTTP call), PartnerWebPage |
| `parentSuite()`, `suite()`, `feature()`, `subSuite()` | allure-js-commons | `_testLogger` labels |
| reporter `['allure-playwright', {resultsDir, categories}]` | allure-playwright | playwright.config.ts |
| `defineConfig({name, output, plugins:{awesome:{options:{groupBy}}}})` | allure | allurerc.mjs |
| `allure generate <dir>`, `allure open <dir>` | allure CLI | npm scripts |
| `dotenv.config()` | dotenv | env.config.ts |

---

## I. Project-specific vocabulary

| Term | Meaning |
|---|---|
| **poysha** | 1/100 BDT. All amounts are in poysha (`1000` = ৳10.00) |
| **invoice** | the first step of any transaction. `invoice_id` is a UUID |
| **confirm** | the PIN step |
| **verify** | the OTP step |
| **2FA / W2FAR401** | "OTP required" response (HTTP 401 + code) |
| **challenge token** | `X-Challenge-Token` header linking confirm → verify |
| **trusted device** | a device ID that passed OTP with `trust_this_device: true`, so the next login skips 2FA |
| **user_slug** | the backend's stable ID for a customer |
| **receiver_slug** | the recipient's user_slug |
| **network_code** | the HTTP status echoed inside the JSON body |
| **fund source** | a saved card/bank/MFS account |
| **SBT / NPSB / BEFTN** | bank channels: same-bank / instant interbank / batch interbank |
| **MFS** | Mobile Financial Service (Nagad, mCash, Upay…) |
| **ACS / 3DS / DDC** | card 3-D Secure challenge pages (Mastercard ACS, Visa Cardinal DDC) |
| **tokenization** | a customer authorises a merchant to charge later (auto-payment) |
| **preauth / capture / release** | hold money, then take it (capture) or free it (release) |
| **direct debit (C2B)** | the merchant charges a tokenized customer immediately |
| **PayBE** | the payment backend that the auto-payment protocol talks to |
| **payweb** | the internal admin API (limits, refunds, customer status, fund transfer) |
| **wave** | the API host for top-up package catalogues |
| **limit profile** | an admin-assigned ceiling (daily/monthly amount/count) |
| **account pool / lock file** | AccountPool mechanism (`test-data/.lock-<mobile>`) |
| **worker** | a parallel Playwright process |
| **fixture** | an injectable test dependency |
| **flow** | a multi-step business journey class |
| **service** | a one-method-per-endpoint API client class |
| **validator** | a reusable assertion class |

↩ Back to [TUTORIAL.md](../../TUTORIAL.md) · See also [glossary.md](glossary.md)
