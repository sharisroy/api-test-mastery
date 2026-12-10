# Module 01 — Programming Fundamentals (from absolute zero)

> **Previous:** [Module 00](00-welcome.md) · **Next:** [Module 02 — JavaScript](02-javascript.md)
>
> You can type every example into a file `play.js` and run it with `node play.js`.
> Every concept here appears later in the project's code, and each lesson points to where.

---

## Lesson 1.1 — What is programming?

### 📖 What / Why / How
- **Programming** means writing step-by-step instructions that a computer follows exactly.
- A **programming language** is a precise way to write those instructions. This project uses **TypeScript**, which is **JavaScript plus types**.
- The computer runs instructions **top to bottom**, one line after another, unless you tell it to jump (conditions, loops, functions).

### 🧪 Beginner example
```js
console.log("Hello, tester!");   // prints text to the terminal
```
`console.log(...)` means "print this". `//` starts a **comment**: text for humans that the computer ignores.

### 🏗️ In this project
Comments are used heavily to explain *why* code exists. Example from [BaseApiClient.ts](../../src/core/BaseApiClient.ts):
```ts
// Kept well under the 10s test-level timeout ... so a hung connection is caught here
protected requestTimeoutMs = 3000;
```

---

## Lesson 1.2 — Variables and constants

### 📖 What is it?
A **variable** is a named box that holds a value.
- `let`: a box whose content **can change**.
- `const`: a box whose content **cannot be re-assigned**.

### 🧪 Beginner example
```js
const pin = "00000";   // example value, will never change
let attempts = 0;      // will change
attempts = attempts + 1;
console.log(attempts); // 1
```

### 🏗️ In this project
[makePaymentNegative.spec.ts](../../tests/payment/makePayment/makePaymentNegative.spec.ts) counts wrong-PIN attempts:
```ts
let attempts = 0;
let res;
do {
    res = await ...confirm({ invoice_id: ..., pin: '00000' });
    attempts++;            // same as attempts = attempts + 1
} while (res.body.code !== ERROR_CODES.PIN_LOCKED && attempts < 10);
```
`attempts` must be `let` because it changes. `ERROR_CODES` is a `const` because it never changes.

### ⚠️ Common mistake
`const x = 1; x = 2;` → **TypeError: Assignment to constant variable.** Use `let` when the value must change.

---

## Lesson 1.3 — Data types

| Type | Example | In this project |
|---|---|---|
| **string** (text) | `"01700000000"` | phone numbers, PINs, invoice IDs |
| **number** | `1000` | amounts (in **poysha**, so `1000` = 10.00 BDT) |
| **boolean** | `true` / `false` | `trust_this_device: true` |
| **undefined** | nothing assigned yet | optional fields such as `note?` |
| **null** | "intentionally empty" | `res.json().catch(() => null)` |
| **object** | `{ amount: 1000 }` | request bodies, responses |
| **array** | `[1, 2, 3]` | lists of accounts in `users.json` |

> 💡 **Amounts are in poysha.** In the validators, `(spec.amount / 100).toFixed(2)` turns `1000` into `"10.00"` ([NotificationValidator.ts](../../src/validators/NotificationValidator.ts)).

### ✍️ Exercise
What type is each value? `"1000"`, `1000`, `true`, `[]`, `{}`.

<details><summary>Solution</summary>
string, number, boolean, array (which is a kind of object), object.

Fun fact: the negative tests send exactly these wrong types, for example `amount: '1000'` and `amount: true` in [sendMoneyNegative.spec.ts](../../tests/sendMoney/sendMoney/sendMoneyNegative.spec.ts).
</details>

---

## Lesson 1.4 — Operators

| Operator | Meaning | Example |
|---|---|---|
| `+ - * / %` | arithmetic (`%` = remainder) | `amount % 1000 === 0` |
| `===` / `!==` | strictly equal / not equal | `res.status === 200` |
| `> < >= <=` | comparison | `res.status >= 500` |
| `&&` | AND (both true) | `a && b` |
| `\|\|` | OR (at least one true) | `headers['a'] \|\| headers['A']` |
| `!` | NOT | `!challengeToken` |
| `??` | "if left is null/undefined, use right" | `opts.priority ?? 9999` |

### 🏗️ In this project
```ts
// tests/payment/makePayment/makePayment.spec.ts
do { amount = 1100 + Math.floor(Math.random() * 3800); } while (amount % 1000 === 0);
```
This keeps picking a random amount until it is **not** a multiple of 1000 (the backend rejects round repeat amounts).

### ⚠️ Common mistake
Using `==` instead of `===`. `"1" == 1` is `true` (JavaScript converts the types), but `"1" === 1` is `false`. **Always use `===`.** The project does.

---

## Lesson 1.5 — Conditions (`if / else`, `switch`)

```js
const status = 401;
if (status === 200) {
  console.log("success");
} else if (status === 401) {
  console.log("needs OTP or not logged in");
} else {
  console.log("something else");
}
```

### 🏗️ In this project
[SendMoneyFlow.ts](../../src/services/sendMoney/SendMoneyFlow.ts) decides what to do after the PIN is confirmed:
```ts
if (confirm.status === HTTP.TWO_FA_REQUIRED && confirm.body.code === RESPONSE_CODES.TWO_FA_REQUIRED) {
    // OTP needed → call verifyOtp
}
if (confirm.status === HTTP.OK) {
    // done, no OTP
}
throw new Error(`Unexpected confirm response ...`);
```
`switch` is used in [TransactionValidator.ts](../../src/validators/TransactionValidator.ts) (`switch (invoice.invoice_type) { case ...: ... break; }`) to run different checks per transaction type.

---

## Lesson 1.6 — Loops

| Loop | Use when | Project example |
|---|---|---|
| `for (let i = 0; i < n; i++)` | you need a counter | trying accounts one by one in `AuthFlow.ts` |
| `for (const x of list)` | visit every item | `for (const amount of ['1000', true, 1000.5])` |
| `while (cond)` | repeat until something changes | polling in `CallbackInbox.ts` |
| `do { } while (cond)` | run at least once | wrong-PIN attempts |

```js
for (const amount of ['1000', true, 1000.5]) {
  console.log("testing amount", amount);
}
```

### 🏗️ In this project
[CallbackInbox.ts](../../src/utils/CallbackInbox.ts) waits for a callback for up to 20 seconds:
```ts
const deadline = Date.now() + timeoutMs;
while (Date.now() < deadline) {
    // ask webhook.site "did anything arrive?"
    await new Promise((resolve) => setTimeout(resolve, pollIntervalMs)); // wait 2s
}
throw new Error(`... no request received ...`);
```

### ⚠️ Common mistake
An **infinite loop**: a `while` whose condition never becomes false. Notice that the project always has an exit (`attempts < 10`, `deadline`).

---

## Lesson 1.7 — Functions

A **function** is a named, reusable block of instructions. It can take **parameters** (inputs) and **return** a value (output).

```js
function getOtp(mobile) {
  return mobile.slice(-6);  // last 6 characters
}
console.log(getOtp("01700000000")); // "000000"
```

### 🏗️ In this project
That is almost exactly the real function in [dataGenerator.ts](../../src/utils/dataGenerator.ts):
```ts
export function getOtp(mobile?: string): string {
    const target = mobile ?? TEST_USERS.primary_account[0].mobile;
    // Staging backend accepts the last 6 digits of the registered phone number as the test OTP.
    return target.slice(-6);
}
```
Line by line:
1. `export`: other files may import this function.
2. `mobile?: string`: an optional text parameter (TypeScript syntax, Module 03).
3. `: string` after `)`: the function returns text.
4. `??`: if no mobile was given, use the first pooled account's.
5. `.slice(-6)`: take the last 6 characters.

---

## Lesson 1.8 — Arrays and objects

```js
const accounts = [
  { mobile: "017XXXXXXX1", pin: "*****" },
  { mobile: "017XXXXXXX2", pin: "*****" },
];
console.log(accounts.length);       // 2
console.log(accounts[0].mobile);    // first item's mobile
```
- An **array** `[...]` is an ordered list. Positions (**indexes**) start at `0`.
- An **object** `{ key: value }` is a set of named properties.

### 🏗️ In this project
[test-data/users.json](../../test-data/users.json) has exactly this shape: `primary_account` is an **array** of 60 `{ mobile, pin }` **objects**. An API response body is also an object: `res.body.data.invoice_id`.

---

## Lesson 1.9 — Scope

**Scope** means *where* a variable can be seen. A variable declared inside `{ }` exists only inside those braces.

```js
let total = 0;
for (const n of [1, 2]) {
  const doubled = n * 2;   // only visible inside the loop
  total += doubled;
}
// console.log(doubled);   // ❌ ReferenceError
console.log(total);        // 6
```

### 🏗️ In this project
In [auth.spec.ts](../../tests/auth/auth.spec.ts), `let account` and `let challengeToken` are declared **inside `test.describe`**, so the `beforeAll` hook and the test in that block share them, but other describe blocks cannot see them.

---

## Lesson 1.10 — Error handling (`try / catch / finally`, `throw`)

- `throw new Error("msg")` stops the code and reports a problem.
- `try { } catch (e) { }` catches the problem so that you can react.
- `finally { }` **always** runs, whether there was an error or not. It is perfect for **cleanup**.

```js
try {
  throw new Error("boom");
} catch (e) {
  console.log("caught:", e.message);
} finally {
  console.log("cleanup always runs");
}
```

### 🏗️ In this project
`finally` is the project's most important safety net (it is used over 250 times). From [sendMoney.spec.ts](../../tests/sendMoney/sendMoney/sendMoney.spec.ts):
```ts
// turn 2FA off ...
try {
    // ... run the test ...
} finally {
    // Turn 2FA back ON even if the test failed, so the shared account stays clean.
    await memberService.change2Fa(true, auth.mobile);
}
```

### ⚠️ Common mistake
Putting cleanup **after** the test code instead of in `finally`. If an assertion fails, cleanup is skipped, and the next test inherits a broken account.

---

## Lesson 1.11 — Debugging and problem-solving

### 🐞 A simple debugging routine
1. **Read the error message**: it usually names the file and line.
2. **Reproduce** with the smallest run: `npx playwright test path/to/file.spec.ts -g "title"`.
3. **Look at what was sent/received**: run with `VERBOSE=true` to print every request/response (see [Logger.ts](../../src/core/Logger.ts)).
4. **Add a `console.log`** of the value you are unsure about.
5. **Change one thing at a time**, then re-run.

### Problem-solving recipe for a new test
1. Write down the user story in plain English ("find receiver → invoice → PIN → OTP").
2. Find the API call for each step (in a service class).
3. Decide what "correct" looks like (status code, fields).
4. Code it, run it, read the report.

### ❓ Knowledge check
1. When should you use `let` instead of `const`?
2. Why is cleanup put in `finally`?
3. What does `.slice(-6)` return for `"01700000123456"`?

<details><summary>Answers</summary>

1. When the value must be re-assigned.
2. Because `finally` runs even when an error or failed assertion happens.
3. `"123456"`.
</details>

### 📌 Module summary
Variables, types, operators, conditions, loops, functions, arrays/objects, scope and error handling are the building blocks of **every** file in this project.

➡️ **Next:** [Module 02 — JavaScript](02-javascript.md)
