# Module 03 — TypeScript: Beginner to Advanced ⭐

> **Previous:** [Module 02](02-javascript.md) · **Next:** [Module 04 — API Testing Fundamentals](04-api-testing-fundamentals.md)
>
> Every example below either **is** project code or is followed by the project code that uses the same idea.

---

## Lesson 3.1 — What is TypeScript and why use it for API tests?

### 📖 What is it?
**TypeScript (TS)** is JavaScript with **type annotations**: you write down what kind of value each variable, parameter and response holds. A tool checks these types *before* the code runs, and the types are then **erased**, leaving plain JavaScript.

```ts
let amount: number = 1000;
amount = "1000";   // ❌ TS error: Type 'string' is not assignable to type 'number'.
```

### 📖 Why for API automation?
| Benefit | Example in this project |
|---|---|
| **Autocomplete** for response fields | type `res.body.data.` and VS Code lists `invoice_id`, `amount`, `fee`… |
| **Typos caught early** | `res.body.data.invoce_id` is flagged red |
| **Living documentation** | [member.type.ts](../../src/services/member/member.type.ts) documents the API's response shapes |
| **Safe refactoring** | rename a field and every usage is highlighted |

### JavaScript vs TypeScript
| | JavaScript | TypeScript |
|---|---|---|
| Types | checked at run time only | checked while you write |
| File extension | `.js` | `.ts` |
| Runs directly in Node? | yes | after the types are removed |
| In this project | `scripts/*.js` | everything else |

> ⚠️ **Important project fact:** Playwright **removes types without checking them**, and the `typescript` package is **not installed**. VS Code still shows red squiggles (it bundles its own TS), but `npx playwright test` will happily run code that has type errors. 💡 *Recommended:* `npm i -D typescript` and add a script `"typecheck": "tsc --noEmit"` (see Module 08).

---

## Lesson 3.2 — Type annotations and primitive types

```ts
const mobile: string = "017XXXXXXXX";
const amount: number = 1000;
const trusted: boolean = true;
let note: string | undefined;          // may be missing
```
Function annotations:
```ts
// src/utils/dataGenerator.ts
export function randomDigits(length: number): string { ... }
//                          ^ parameter type   ^ return type
```

### Special types
| Type | Meaning | Project use |
|---|---|---|
| `any` | "turn off checking" (avoid) | `let config: any` in env.config.ts; `amount as any` in negative tests to send deliberately wrong types |
| `unknown` | "something, but check before use" (safe) | `isConnectionError(err: unknown)`, `waitForRequest(): Promise<unknown>` |
| `void` | function returns nothing | `releaseAccount(...): void` |
| `never` | function never returns normally (always throws) | `logStepFailure(...): Promise<never>` in PartnerWebPage.ts |
| `null` / `undefined` | empty / not set | `let claimedMobile: string \| null = null;` |

### ⚠️ Common mistake
Using `any` to make errors disappear. The project uses `as any` **only** in negative tests, where breaking the type contract is the whole point:
```ts
sendMoneyService.createInvoice({ amount: amount as any, receiver_slug: recipientSlug });
```

---

## Lesson 3.3 — Arrays and tuples

```ts
const accounts: TestUser[] = [];            // array of TestUser
const versions: Array<string> = ["v1"];     // same thing, generic style
const pair: [string, number] = ["a", 1];    // tuple: fixed length + fixed types
```

### 🏗️ In this project
- `primary_account: TestUser[]` in [userFixtures.ts](../../src/fixtures/userFixtures.ts).
- `readonly T[]` in `randomElement<T>(items: readonly T[])` means "I promise not to modify the array".
- Tuples appear when you destructure `Promise.all`: `const [r1, r2] = await Promise.all([...])`. The data-driven loop in addMoneyNegative iterates over `[card_number, type]` pairs.
- `['v1', 'v2'] as const` gives the **readonly tuple** `readonly ['v1','v2']`, so `version` is typed `'v1' | 'v2'`, not just `string`:
  ```ts
  for (const version of ['v1', 'v2'] as const) {
      const paths = ENDPOINTS.requestPayment[version];
  ```

---

## Lesson 3.4 — Object types, interfaces and type aliases

### Interface
An **interface** names the shape of an object.
```ts
// src/models/ApiResponse.ts
export interface ApiEnvelope<T> {
    network_code?: number;               // ? = optional
    code?: string;
    title?: string;
    id?: string;
    errors?: Record<string, string>;
    data: T;                             // required, generic (Lesson 3.9)
}

export interface ApiResponse<T> {
    status: number;
    body: ApiEnvelope<T>;
    raw: APIResponse;                    // Playwright's raw response object
}
```
This is the **most important type in the project**. Every service method returns `Promise<ApiResponse<Something>>`, which is why tests can always write `res.status`, `res.body.code` and `res.body.data.xxx`.

### Type alias
`type` gives any type a name, including unions, which interfaces cannot express:
```ts
// src/services/member/member.type.ts
export type LimitType = 'daily' | 'monthly';
export type ServiceLimit = Partial<Record<LimitType, LimitPeriod>>;
```

### Interface vs type, the project's convention
- `interface` for object shapes (request/response models): 126 uses.
- `type` for unions, mapped/utility types and derived types: 22 uses.

### `extends` on interfaces
```ts
// userFixtures.ts — a recipient is a user plus two extra fields
export interface TestRecipient extends TestUser {
  user_slug: string;
  auto_pay_token: string;
}
```

---

## Lesson 3.5 — Optional and readonly properties

```ts
interface SendMoneyParams {
    receiverPhone?: string;      // optional
    receiverSlug?: string;
    amount: number;              // required
}
```
Optional fields have type `T | undefined`, so you must handle the missing case:
```ts
// SendMoneyFlow.ts
let receiverSlug = params.receiverSlug;
if (!receiverSlug) {
    if (!params.receiverPhone) throw new Error('...requires either receiverSlug or receiverPhone');
    ...
}
```
**readonly** properties cannot be re-assigned after construction:
```ts
// src/utils/CallbackInbox.ts
private constructor(
    private readonly uuid: string,
    readonly callbackUrl: string,
) { }
```

---

## Lesson 3.6 — Union and intersection types

- **Union `A | B`**: the value is **one of** A or B.
- **Intersection `A & B`**: the value has **all properties of both**.

### 🏗️ In this project
```ts
// AuthService.login — union + intersection in one line
async login(
    data: ({ mobile: string } | { user_slug: string }) & { pin: string; device_id: string }
)
```
In plain words: the body must contain `pin` **and** `device_id`, **plus either** `mobile` **or** `user_slug`. auth.spec.ts tests both forms.

```ts
// endpoints.ts — an object with `versions` plus any other string keys
type VersionedGroup = { versions: string[] } & Record<string, string>;
```
Union return types:
```ts
this.post<LoginResponse | ValidateOtpResponse>(ENDPOINTS.auth.login, data);
// a login answers with an OTP challenge (LoginResponse) OR, on a trusted device, a session (ValidateOtpResponse)
```

---

## Lesson 3.7 — Enums vs `as const` objects

TypeScript has an `enum` keyword:
```ts
enum Status { Pending = 'pending', Success = 'success' }   // NOT used in this project
```
The project **does not use enums** (0 occurrences). It uses **`as const` objects + derived union types** instead, which is a popular modern pattern:
```ts
// src/constants/transactionStatus.ts
export const TX_STATUS = {
  PENDING: 'pending',
  PROCESSING: 'processing',
  SUCCESS: 'success',
  FAILED: 'failed',
  REVERSED: 'reversed',
} as const;

export type TxStatus = typeof TX_STATUS[keyof typeof TX_STATUS];
//          = 'pending' | 'processing' | 'success' | 'failed' | 'reversed'
```
Line by line:
1. `as const` makes every value a **literal type** (`'pending'`, not `string`) and makes the object **readonly**.
2. `typeof TX_STATUS` gives the *type* of that object.
3. `keyof typeof TX_STATUS` gives `'PENDING' | 'PROCESSING' | ...` (its keys).
4. `typeof TX_STATUS[keyof typeof TX_STATUS]` gives the union of all **values**.

The same pattern appears in `HTTP` ([statusCodes.ts](../../src/constants/statusCodes.ts)), `TRANSACTION_TYPES` + `TransactionType`, `CHARGE_TYPES` + `ChargeType`, `ACCOUNT_STATUS`, `OTP`, `TAGS`, `ERROR_CODES`.

**Why not enums?** `as const` objects are plain JavaScript (nothing extra is generated), work well with JSON strings coming from APIs, and support type stripping.

---

## Lesson 3.8 — Functions: parameter and return types, inference

```ts
function getHistory(params: TransactionHistoryParams = {}): Promise<TransactionListItem[]> { ... }
```
**Type inference:** TS works out types you don't write:
```ts
const amount = 1000;           // inferred: number
const res = await memberService.findReceiver(m);   // inferred: ApiResponse<FindMemberResponse>
```
Most service methods in this project **omit** the return type and let TS infer it from `this.post<T>(...)`.

---

## Lesson 3.9 — Generics ⭐

### 📖 What is it?
A **generic** is a type **parameter**, a placeholder written `<T>` that is filled in when the code is used. It lets one function work with many types while staying type-safe.

### 🧪 Beginner example
```ts
function first<T>(items: T[]): T { return items[0]; }
first([1, 2]);        // T = number → returns number
first(["a", "b"]);    // T = string → returns string
```

### 🏗️ In this project
**1. Typed HTTP calls.** [BaseApiClient.ts](../../src/core/BaseApiClient.ts):
```ts
async post<T>(path: string, data?: any, extraHeaders?: Record<string, string>): Promise<ApiResponse<T>> {
    ...
    return { status: r.status, body: r.body as ApiEnvelope<T>, raw: r.raw };
}
```
A service then fills in `T`:
```ts
return this.post<CreateInvoiceResponse>(ENDPOINTS.sendMoney.invoice, data);
// → Promise<ApiResponse<CreateInvoiceResponse>> → res.body.data.invoice_id is typed
```

**2. Generic constraints (`T extends ...`).** [AccountPool.ts](../../src/utils/AccountPool.ts):
```ts
export function claimAccount<T extends { mobile: string }>(accounts: T[], workerIndex: number): T
```
"T can be any object type **as long as it has a `mobile: string`**." So it works with `TestUser`, `TestAccount` and the auto-payment `TokenizationCustomer`, and it returns the **same** type that was passed in.

**3. Generic callbacks.** [LimitService.ts](../../src/services/payweb/LimitService.ts):
```ts
async withLimit<T>(userSlug: string, limit_code: string, fn: () => Promise<T>): Promise<T>
```
Whatever `fn` returns, `withLimit` returns the same type.

**4. Two type parameters.** AutoPaymentService:
```ts
private async postEncrypted<TReq, TRes>(path: string, payload: TReq, ...): Promise<ApiResponse<TRes>>
```

**5. Generic interfaces.** `ApiEnvelope<T>`, `PooledLogin<T extends { mobile: string; pin: string }>`.

### ⚠️ Common mistake
`get<T>()` is a **promise, not a guarantee**: TS believes your `T`, but the server might return something else. Generics give autocomplete, **not** runtime validation. Runtime checks still need `expect(...)` (see "schema validation" in Module 07).

---

## Lesson 3.10 — Classes in TypeScript: access modifiers, `static`, `override`, parameter properties

| Modifier | Who can access | Project example |
|---|---|---|
| `public` (default) | anyone | `async get<T>(...)` |
| `protected` | the class + subclasses | `protected requestTimeoutMs = 3000;`, `protected headers()` |
| `private` | only this class | `private async perform(...)` in BaseApiClient, `private static _entries` in Logger |
| `readonly` | assign once | `private readonly uuid` |
| `static` | belongs to the class, not instances | `Logger.info(...)`, `TransactionFlowValidator.assertCreateInvoiceSuccess(...)` |
| `override` | explicitly replaces a parent member | `protected override headers(...)` in AutoPaymentService, payweb services; `protected override requestTimeoutMs = 60_000` in WithdrawMoneyService |

### Parameter properties (a TS shortcut)
```ts
// BaseApiClient
constructor(
    protected request: APIRequestContext,
    protected token?: string,
    protected deviceId?: string,
    protected appAgent?: string
) { }
```
Writing a modifier on a constructor parameter **declares and assigns** the property automatically. Without the shortcut you would write `this.request = request;` and so on.

### 🏗️ Override in practice
The payweb admin API does **not** want the customer's bearer token, so the child class replaces `headers()`:
```ts
// src/services/payweb/CustomerCXService.ts
protected override headers(extra: Record<string, string> = {}) {
    return { 'Content-Type': 'application/json', ...extra };
}
```
Because `BaseApiClient.get/post/...` call `this.headers(...)`, the **child's version** runs. This is **polymorphism**.

---

## Lesson 3.11 — Inheritance and abstract classes

`extends` was covered in Module 02. TypeScript also offers **`abstract`** classes (they cannot be instantiated and can force subclasses to implement methods):
```ts
abstract class Client { abstract headers(): Record<string,string>; }   // NOT used in this project
```
**Project status:** `BaseApiClient` is a **concrete** class (0 uses of `abstract`/`implements`). Making it abstract would stop anyone from writing `new BaseApiClient(request)` directly. That is 💡 optional and low value here.

---

## Lesson 3.12 — Type narrowing and type guards

**Narrowing** means TS learns a more specific type inside an `if`.
```ts
function len(x: string | string[]) {
  if (typeof x === 'string') return x.length;   // x: string here
  return x.length;                              // x: string[] here
}
```

| Guard | Project example |
|---|---|
| `typeof` | `typeof code === 'string' && CONNECTION_ERROR_CODES.has(code)` (BaseApiClient) |
| `instanceof` | `err instanceof Error ? err.message : String(err)` |
| `Array.isArray` | `Array.isArray(templates) ? templates : [templates]` (NotificationValidator) |
| truthiness | `if (!challengeToken) throw ...` (after this, the token is a `string`) |
| `in` | (not used, but available: `'mobile' in data`) |

**Custom type guard** (supplementary, 💡 not used yet):
```ts
function isApiError(x: unknown): x is { code: string } {
  return typeof x === 'object' && x !== null && 'code' in x;
}
```
`isConnectionError(err: unknown): boolean` in BaseApiClient could become `err is Error`, but it only needs a yes/no, so `boolean` is fine.

### Non-null assertion `!` and type assertion `as`
```ts
challengeToken = loginResponse.raw.headers()['x-challenge-token']!;  // "trust me, not undefined"
const data = response.body.data as ValidateOtpResponse;                 // "treat it as this type"
return res as unknown as ApiResponse<TRes>;                             // double cast (AutoPaymentService)
```
⚠️ Both **silence the compiler without checking anything at run time**. The project usually follows `!` with an `expect(...).toBeTruthy()` so a missing value still fails clearly.

---

## Lesson 3.13 — Utility types

| Utility | Meaning | Project example |
|---|---|---|
| `Record<K, V>` | object whose keys are K and values are V | `Record<string, string>` headers; `Record<CardBrand, number>` in AddMoneyFlow |
| `Partial<T>` | all properties optional | `Partial<Record<LimitService, ServiceLimit>>` (LimitV2Response) |
| `Pick<T, K>` | keep only some keys | `Pick<ApiResponse<T>, 'status' \| 'body'>` in [apiAssertions.ts](../../src/utils/apiAssertions.ts); `Pick<GetTokenResModel, 'token' \| 'customer_slug'>` in AutoPaymentFlow |
| `ReturnType<F>` | the return type of a function | `ReturnType<AuthService['login']>` |
| `Awaited<P>` | the value inside a Promise | `Awaited<ReturnType<AuthFlow['fullLogin']>>` |
| `Omit<T, K>` | drop some keys | not used (supplementary) |
| `Readonly<T>` | all properties readonly | not used, `as const` covers it |
| `keyof T` | union of keys | `acc[key as keyof TwoFaResponse] = status;` (MemberService.change2Fa) |
| indexed access `T['k']` | the type of one property | `AuthFlow['fullLogin']` |

### 🏗️ Deep dive: deriving a type from a function
```ts
// src/services/auth/AuthFlow.ts
export type FullLoginSession = Awaited<ReturnType<AuthFlow['fullLogin']>>;
```
Read it inside-out:
1. `AuthFlow['fullLogin']` is the type of the method.
2. `ReturnType<...>` is what it returns: `Promise<{ accessToken: string; ... }>`.
3. `Awaited<...>` unwraps the Promise: `{ accessToken: string; ... }`.

**Why?** If someone adds a field to `fullLogin`'s return value, `FullLoginSession` updates automatically. There is one source of truth.

---

## Lesson 3.14 — Modules, namespaces, declaration files

- **Modules** (`import`/`export`): used everywhere.
- **Namespaces** (`namespace X { }`): an older way to group code. **Not used.** Modules replace them.
- **Declaration files (`.d.ts`)** describe the types of JavaScript code. The project gets them from packages: `@types/node` (for `fs`, `crypto`, `process`) and Playwright's built-in types. There are no hand-written `.d.ts` files.
- **`import type`** imports only types (erased at runtime):
  ```ts
  import type { ApiResponse } from '@models/ApiResponse';          // apiAssertions.ts
  import type { APIRequestContext } from "@playwright/test";      // AuthFlow.ts
  ```

---

## Lesson 3.15 — `tsconfig.json`, line by line

File: [tsconfig.json](../../tsconfig.json)

```jsonc
{
  "compilerOptions": {
    "target": "ES2022",          // emit modern JS (top-level features like .at(), ??, ?.)
    "module": "commonjs",        // module system: require/module.exports under the hood
    "strict": true,              // all strict checks: no implicit any, strict null checks, ...
    "esModuleInterop": true,     // lets `import crypto from 'crypto'` work with CommonJS modules
    "resolveJsonModule": true,   // allows `import users from '.../users.json'`
    "baseUrl": ".",              // alias paths below are relative to the repo root
    "paths": {                   // import aliases
      "@core/*":       ["src/core/*"],
      "@config/*":     ["src/config/*"],
      "@services/*":   ["src/services/*"],
      "@validators/*": ["src/validators/*"],
      "@models/*":     ["src/models/*"],
      "@utils/*":      ["src/utils/*"],
      "@constants/*":  ["src/constants/*"],
      "@fixtures/*":   ["src/fixtures/*"],
      "@test-data/*":  ["test-data/*"]
    }
  },
  "include": ["src/**/*", "tests/**/*", "*.ts"]   // which files belong to the project
}
```
**Who reads `paths`?** VS Code (for autocomplete) **and Playwright's loader**, which resolves aliases when it runs the tests. So `import { HTTP } from '@constants/statusCodes'` works without a bundler.

**How to modify safely:** adding a new alias (e.g. `"@pages/*": ["src/pages/*"]`) is safe. Changing `module` or `strict` affects every file, so only do that with a type-checker installed.

> ℹ️ Some files still use relative imports (`'../core/Logger'`) while others use aliases. Both work. The aliases are preferred for new code.

---

## Lesson 3.16 — Compilation vs transpilation (how TS actually runs here)

- **Compilation** (`tsc`) means **type-check** and produce JS.
- **Transpilation** means "just convert the syntax, don't check types".

```mermaid
flowchart LR
    TS[".ts files"] -->|Playwright's built-in transform<br/>strips types, resolves @aliases| JS[JavaScript in memory]
    JS --> Node[Node.js runs tests]
    TS -.->|"VS Code TS server<br/>(red squiggles only)"| Editor
    TS -.->|"💡 tsc --noEmit (not installed)"| Check[Type errors fail CI]
```
There is **no build step**. `dist/` and `build/` are in `.gitignore`, but they are never produced.

---

## Lesson 3.17 — How the project uses types end to end

```mermaid
flowchart TD
    A["member.type.ts<br/>interface FindMemberResponse"] --> B["MemberService.findReceiver()<br/>this.get&lt;FindMemberResponse&gt;"]
    B --> C["BaseApiClient.get&lt;T&gt;<br/>returns ApiResponse&lt;T&gt;"]
    C --> D["Test: res.body.data.user_slug<br/>(autocomplete + typo check)"]
    E["constants: TX_STATUS as const<br/>type TxStatus"] --> F["models/Transactions.ts<br/>status: TxStatus"]
    F --> D
```
- **Requests:** inline parameter types (`createInvoice(data: { amount: number; receiver_slug: string; ... })`).
- **Responses:** interfaces per domain (`member.type.ts`, `autoPayment.type.ts`, the `Transactions.ts` model, interfaces at the top of each service).
- **Test data:** `TEST_USERS = users as {...}` casts the imported JSON to a typed shape ([userFixtures.ts](../../src/fixtures/userFixtures.ts)).
- **Constants:** `as const` + derived unions.

---

## Lesson 3.18 — TypeScript best practices (and how the project measures up)

| Practice | Status |
|---|---|
| `strict: true` | ✅ |
| Prefer `unknown` over `any` | 🟡 mostly; `config: any`, `meta: any`, `body: any` remain in the core |
| Type every response | 🟡 some are untyped (`this.post(...)` without `<T>` in payweb services; `LimitProfileRuleResponse` has `[key: string]: any`) |
| `as const` for constants | ✅ |
| `import type` for type-only imports | 🟡 used in a few places |
| Run a type-checker in CI | 💡 not installed |
| Comment "Unverified against a real response" on guessed types | ✅ good habit, e.g. `BalanceAvailabilityResModel` |

### ✍️ Exercise
Write an interface for this response and a typed service method for `GET /api/v1/member/profile`:
```json
{ "network_code": 200, "data": { "name": "A", "mobile": "017...", "is_nid_verified": true } }
```
<details><summary>Solution</summary>

```ts
export interface ProfileResponse {
  name: string;
  mobile: string;
  is_nid_verified: boolean;
}
// in MemberService (path would come from ENDPOINTS, not hard-coded)
getProfile() {
  return this.get<ProfileResponse>('/api/v1/member/profile');
}
```
The envelope (`network_code`, `data`) is already modelled by `ApiEnvelope<T>`, so you only describe `data`.
</details>

### ❓ Knowledge check
1. What does `typeof HTTP[keyof typeof HTTP]` produce?
2. What does `<T extends { mobile: string }>` guarantee?
3. Why does a type error not fail `npx playwright test` in this repo?
4. What is the difference between `private` and `protected`?

<details><summary>Answers</summary>

1. The union of all values of `HTTP`: `200 | 201 | 400 | ...`.
2. Whatever T is, it has a `mobile` string property.
3. Playwright only strips types. No `tsc` runs.
4. `protected` members are visible in subclasses. `private` members are not.
</details>

➡️ **Next:** [Module 04 — API Testing Fundamentals](04-api-testing-fundamentals.md)
