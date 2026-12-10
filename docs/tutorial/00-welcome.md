# Module 00 — Welcome to API Automation Testing

> **Where you are:** Start of the course. No knowledge assumed.
> **Next:** [Module 01 — Programming Fundamentals](01-programming-fundamentals.md)

---

## How every lesson in this course is organised

Every lesson uses the same structure, so you always know where to look:

| Part | What it gives you |
|---|---|
| 🎯 **Objectives** | What you will be able to do after the lesson |
| 📖 **What / Why / How** | The idea itself, why it matters, how it works |
| 🧪 **Beginner example** | The smallest possible example |
| 🏗️ **In this project** | The real code in this repository, with a clickable file link |
| 🔍 **Line by line** | The real code explained one line at a time |
| ⚠️ **Common mistakes** | What beginners usually get wrong |
| 🐞 **Debugging tips** | What to do when it breaks |
| ✍️ **Exercise + solution** | Practice (the solution is hidden in a fold-out box) |
| ❓ **Knowledge check** | Quick questions to test yourself |
| 📌 **Summary** | The lesson in a few bullet points |

When a lesson says **✅ Implemented**, the feature really exists in this repository. **🟡 Partial** means it exists in a limited form. **💡 Recommended** means it does **not** exist yet and is only a suggestion.

---

## Lesson 0.1 — What is an API?

### 🎯 Objectives
- Explain in plain words what an API is.
- Name the two sides of every API conversation (client and server).

### 📖 What is it?
**API** stands for **Application Programming Interface**. An API is a set of rules that lets one program ask another program to do something.

Think of a restaurant:
- **You** (the customer) are the **client**.
- **The kitchen** is the **server**.
- **The waiter** is the **API**. You never walk into the kitchen. You give the waiter an order in an agreed format ("one tea, no sugar"), and the waiter brings back a result.

In this project, the "kitchen" is the **example wallet customer backend** (a fictional mobile wallet used for this tutorial: send money, top up, pay merchants, and so on). The mobile app normally talks to it. Our tests pretend to be the app.

### 📖 Why does it matter?
Every button in a mobile app ("Send Money", "Pay", "Recharge") ends up as an API call. If the API is wrong, the app is wrong, no matter how nice the screen looks.

### 📖 How does it work?
```mermaid
sequenceDiagram
    participant C as Client (mobile app / our test)
    participant S as Server (customer backend)
    C->>S: Request: "POST /api/v1/.../invoice  {amount: 1000}"
    S-->>C: Response: "200 OK  {invoice_id: '...'}"
```

### 🧪 Beginner example
Open this address in a browser: `https://api.github.com/zen`. Your browser (the client) sent a request, and GitHub's server sent back a short sentence. That was an API call.

### ❓ Knowledge check
1. In the restaurant analogy, who is the API?
2. In this project, what plays the role of the client?

<details><summary>Answers</summary>

1. The waiter.
2. The automated tests (they pretend to be the mobile app).
</details>

### 📌 Summary
- An API is a contract for how programs talk to each other.
- A **client** sends a **request**, and a **server** sends back a **response**.

---

## Lesson 0.2 — HTTP, HTTPS, requests and responses

### 🎯 Objectives
- Describe the parts of an HTTP request and response.
- Know why `https://` matters.

### 📖 What is it?
**HTTP** (HyperText Transfer Protocol) is the language clients and servers use on the web. **HTTPS** is the same thing, but **encrypted**, so nobody in between can read the data. Our main API uses HTTPS: `https://api-stage.example.com`.

A **request** has:
| Part | Example from this project |
|---|---|
| **Method** (the verb) | `POST` |
| **URL** (the address) | `https://api-stage.example.com/api/v1/...` |
| **Headers** (extra info) | `Authorization: Bearer eyJ...`, `Content-Type: application/json` |
| **Body** (data, optional) | `{"amount": 1000, "receiver_slug": "abc"}` |

A **response** has:
| Part | Example |
|---|---|
| **Status code** | `200` (OK), `401` (unauthorized), `422` (invalid data) |
| **Headers** | `X-Challenge-Token: ...` |
| **Body** | `{"network_code": 200, "data": {"invoice_id": "..."}}` |

### 🏗️ In this project
Every request goes through one place, [BaseApiClient.ts](../../src/core/BaseApiClient.ts). It builds the headers, sends the request, and turns the response into `{ status, body, raw }`. You will study it line by line in Module 06.

### ❓ Knowledge check
1. What are the four parts of a request?
2. What is the difference between HTTP and HTTPS?

<details><summary>Answers</summary>

1. Method, URL, headers, body.
2. HTTPS is encrypted. HTTP is not.
</details>

---

## Lesson 0.3 — What is API testing and API automation?

### 📖 What is it?
**API testing** means sending requests directly to the server and checking that the responses are correct, without any screen in between.

**API automation** means writing **code** that sends those requests and checks the answers by itself, so you can repeat hundreds of checks in minutes.

### Manual vs automated testing

| | Manual (e.g. Postman by hand) | Automated (this project) |
|---|---|---|
| Speed | One request at a time | 527 tests, up to 20 at once in CI |
| Repeatable | Depends on the person | Exactly the same every run |
| Cost over time | Grows with every release | Written once, re-run for free |
| Good for | Exploring a brand-new API | Regression (proving that old things still work) |

### 📖 Why API testing?
- **Faster** than UI tests (no screens to load).
- **More stable** (buttons move, but API contracts change less often).
- **Deeper**: you can send invalid data that the app's UI would never allow (for example `amount: true`), which is exactly what the negative tests in this project do.

### 🏗️ In this project
A real example from [sendMoney.spec.ts](../../tests/sendMoney/sendMoney/sendMoney.spec.ts): the test **"Send money when OTP is required"** does what a user does in the app (find a receiver, create an invoice, enter the PIN, enter the OTP), but in about one second and without a phone.

---

## Lesson 0.4 — Meet the project

### What this repository is
`customer-backend-apis` is a **Playwright + TypeScript API test suite** for a mobile-wallet backend. It tests these features:

| Feature folder | What the feature does |
|---|---|
| `tests/auth` | Login with PIN, OTP (one-time password), trusted devices, biometric login |
| `tests/sendMoney` | Wallet-to-wallet transfers (plus a placeholder for group send) |
| `tests/topUp` | Mobile recharge and data packages |
| `tests/payment/makePayment` | Paying a shop (merchant) terminal |
| `tests/payment/requestPaymentSdk` | A merchant app asks a customer to pay (SDK flow) |
| `tests/payment/requestPaymentWeb` | Hosted web checkout (uses a real browser) |
| `tests/payment/autoPayment` | Tokenization, direct debit, pre-authorisation (encrypted API) |
| `tests/addMoney` | Adding money from a Visa/Mastercard card (3-D Secure in a browser) |
| `tests/withdrawMoney` | Withdrawing to a bank account (SBT/NPSB/BEFTN) or a mobile wallet (MFS) |

**Size (verified with `npx playwright test --list`):** 527 tests in 23 spec files. 416 are tagged `@negative`, 33 `@sanity`, 42 `@smoke`, 26 `@e2e`, and 524 `@regression`.

### Technologies (all verified in [package.json](../../package.json))

| Technology | Version | Role |
|---|---|---|
| **TypeScript** | (compiled by Playwright) | The language the tests are written in |
| **Node.js** | v22 in CI | The program that runs JavaScript/TypeScript outside a browser |
| **@playwright/test** | ^1.59.1 | Test runner + HTTP client (+ browser for 2 flows) |
| **allure-playwright / allure** | ^3.10 / ^3.12 | Rich HTML test reports |
| **dotenv** | ^17.4.2 | Loads variables from a `.env` file |
| **@types/node** | ^25 | Type information for Node's built-in modules |
| **Node `crypto`** | built in | RSA/AES encryption, JWT signing |
| **GitLab CI** | `.gitlab-ci.yml` | Runs the tests on a server (CI/CD) |

> ⚠️ **Not used:** there is **no GitHub Actions** workflow (CI is GitLab), **no** Jest/Mocha/Axios/Supertest, **no** schema-validation library (zod/ajv), and **no** linter. The TypeScript compiler (`typescript` package) is **not installed**. Playwright strips the types and runs the code, so type errors do **not** fail a test run. Module 08 explains this and recommends a fix.

### The architecture in one picture
```mermaid
flowchart LR
    Spec["Test spec<br/>tests/**/*.spec.ts"] --> Fix["Fixtures<br/>src/fixtures/apiFixtures.ts"]
    Fix --> Flow["Flow classes<br/>src/services/*/XxxFlow.ts"]
    Fix --> Svc["Service classes<br/>src/services/*/XxxService.ts"]
    Flow --> Svc
    Svc --> Base["BaseApiClient<br/>src/core/BaseApiClient.ts"]
    Base --> PW["Playwright APIRequestContext"]
    PW -->|HTTPS| API[("Customer backend<br/>staging")]
    Spec --> Val["Validators<br/>src/validators/*.ts"]
    Base --> Log["Logger + Allure step"]
    Log --> Rep["Reports<br/>HTML + Allure"]
```

---

## Lesson 0.5 — Set up your computer

### Step 1: Install Node.js
1. Go to <https://nodejs.org> and install the **LTS** version (CI uses Node 22, so 22 or newer is a safe choice).
2. Open a terminal and check:
   ```bash
   node -v   # e.g. v22.x.x
   npm -v    # e.g. 10.x.x
   ```
   **npm** (Node Package Manager) is installed together with Node.

### Step 2: Install VS Code
Download from <https://code.visualstudio.com>. Recommended extension: **Playwright Test for VS Code** (by Microsoft). It lets you run a single test by clicking a ▶ icon next to it.

### Step 3: Install Google Chrome
The config uses `channel: 'chrome'` ([playwright.config.ts](../../playwright.config.ts)), so the **real Google Chrome** must be installed. It is only needed for the browser-based tests (add money, request payment web). You can install it through Playwright:
```bash
npx playwright install chrome
```

### Step 4: Clone the repository
```bash
git clone https://git.example.com/qa-team/customer-backend-apis.git
cd customer-backend-apis
```
(You need access to the company GitLab. Module 09 explains `git clone`.)

### Step 5: Install the dependencies
```bash
npm ci        # installs the exact versions from package-lock.json
```
`npm ci` reads [package-lock.json](../../package-lock.json) and creates the `node_modules/` folder.

### Step 6: Network access
The staging API host must be reachable. In CI, the pipeline adds a line to `/etc/hosts` so the hostname resolves to an internal IP (see Module 10). On your laptop you usually need the company VPN or the same hosts entry.

### Step 7: Run your first test
```bash
npx playwright test tests/topUp/topUp.spec.ts -g "Get operator status"
```
- `npx playwright test` runs the Playwright test runner.
- The file path limits the run to one file.
- `-g "..."` (grep) runs only tests whose title contains that text.

Then open the report:
```bash
npx playwright show-report reports/html-report
```

### 🐞 Debugging tips for setup
| Symptom | Likely cause | Fix |
|---|---|---|
| `getaddrinfo ENOTFOUND api-stage...` | No network route to staging | VPN or hosts entry |
| Test shows **skipped** with "Connection timeout" | `BaseApiClient` turns network errors into skips | Same as above |
| `Chromium distribution 'chrome' is not found` | Chrome not installed | `npx playwright install chrome` |
| `Cannot find module '@playwright/test'` | Dependencies not installed | `npm ci` |

### ✍️ Exercise
Run all **sanity** tests and count how many passed.

<details><summary>Solution</summary>

```bash
npm run test:sanity
```
This runs `npm run clean:results && playwright test --grep @sanity` (see [package.json](../../package.json)). The list reporter prints a passed/failed/skipped summary at the end. Expect about 33 tests.
</details>

### 📌 Module summary
- An API is a contract between a client and a server, carried over HTTP(S).
- API automation means code that sends requests and checks responses.
- This repository = Playwright + TypeScript + Allure + GitLab CI, testing a mobile-wallet backend.
- Setup = Node + VS Code + Chrome + `npm ci` + network access to staging.

➡️ **Next:** [Module 01 — Programming Fundamentals](01-programming-fundamentals.md)
