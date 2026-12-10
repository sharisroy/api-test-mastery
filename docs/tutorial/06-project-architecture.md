# Module 06 — Understanding the Project Architecture

> **Previous:** [Module 05](05-testing-framework.md) · **Next:** [Module 07 — Advanced API Automation](07-advanced-api-automation.md)

---

## Lesson 6.1 — The folder structure

```
customer-backend-apis/
├── .gitlab-ci.yml            # CI pipeline (GitLab) ................ Module 10
├── .gitignore                # files Git must not track ............ Module 09
├── allurerc.mjs              # Allure 3 report config .............. Module 05/11
├── global-setup.ts           # runs once before all tests + env toggles
├── playwright.config.ts      # test runner config .................. Module 05
├── package.json / -lock.json # dependencies + npm scripts ........... Module 08
├── tsconfig.json             # TypeScript + @aliases ............... Module 03
├── README.md, TESTING_GUIDE.md   # existing team docs
├── scripts/                  # plain-JS helpers for Allure report archiving
│   ├── archive-report.js
│   └── open-archived-report.js
├── src/                      # ── reusable framework code (no tests) ──
│   ├── config/               # environment + endpoint URLs
│   │   ├── env.config.ts
│   │   ├── endpoints.ts
│   │   └── environments/staging.json
│   ├── constants/            # HTTP codes, error codes, tx types, tags, OTP timings, notification templates
│   ├── core/                 # BaseApiClient (HTTP) + Logger
│   ├── fixtures/             # Playwright fixtures + typed test data
│   ├── models/               # shared response interfaces
│   ├── services/<domain>/    # one folder per API domain: XxxService + XxxFlow (+ types)
│   ├── utils/                # account pool, crypto, data generators, browser helpers, assertions
│   └── validators/           # reusable assertion classes
├── test-data/                # JSON test data: users, merchants, cards, banks, limit codes
├── tests/<feature>/[<sub>/]  # *.spec.ts (positive) + *Negative.spec.ts
├── reports/                  # generated (git-ignored): html-report, allure-results/report, archive
└── test-results/             # generated (git-ignored): Playwright per-test artifacts
```

**Naming conventions (verified):**
- `XxxService.ts` contains **one method per endpoint** (thin).
- `XxxFlow.ts` contains **multi-step business journeys** built from services (thick).
- `xxx.type.ts` holds the domain's request/response interfaces.
- `foo.spec.ts` = happy paths, `fooNegative.spec.ts` = error paths. The file name decides the Allure "Positive/Negative" suite.

---

## Lesson 6.2 — The layers

```mermaid
flowchart TB
    subgraph L1["① Test layer — tests/**/*.spec.ts"]
      S[Spec: steps + business assertions]
    end
    subgraph L2["② Fixture layer — src/fixtures"]
      F[apiFixtures.ts: login, services, flows, logging]
      U[userFixtures.ts: typed users/merchants]
    end
    subgraph L3["③ Flow layer — src/services/*/XxxFlow.ts"]
      FL[Multi-step journeys: invoice→confirm→OTP]
    end
    subgraph L4["④ Service layer — src/services/*/XxxService.ts"]
      SV[One method per endpoint, typed]
    end
    subgraph L5["⑤ Core layer — src/core"]
      B[BaseApiClient: headers, timeout, throttle, logging, Allure step]
      LG[Logger]
    end
    subgraph X["Cross-cutting"]
      C[config: ENV + ENDPOINTS]
      K[constants]
      V[validators + apiAssertions]
      UT[utils: AccountPool, crypto, dataGenerator, PartnerWebPage]
    end
    S --> F --> FL --> SV --> B --> PW[Playwright APIRequestContext] --> API[(Backend)]
    F --> SV
    S --> V
    S --> SV
    SV --> C
    B --> LG
```

| Layer | Responsibility | Must NOT do |
|---|---|---|
| Spec | describe *what* is tested, assert business rules | build headers, hard-code URLs |
| Fixture | create/clean shared objects, log in | contain test assertions |
| Flow | orchestrate several calls, throw on unexpected states | assert with `expect` (it throws `Error` instead, so the flow stays reusable in setup code) |
| Service | map one endpoint to one method | contain business logic |
| Core | the HTTP mechanics, used by everyone | know about any specific endpoint |
| Validator | reusable `expect` bundles | make HTTP calls (except Transaction/Notification validators, which fetch then assert) |

---

## Lesson 6.3 — How one API test moves through the layers

Example: the first step of *"Send money when OTP is required"*.

```mermaid
sequenceDiagram
    autonumber
    participant Spec as sendMoney.spec.ts
    participant Fx as apiFixtures (memberService)
    participant Svc as MemberService.findReceiver
    participant Base as BaseApiClient.get/perform
    participant Log as Logger + Allure step
    participant PW as Playwright request
    participant API as Backend
    participant Val as CommonValidator
    participant Rep as Reporters
    Spec->>Fx: ask for memberService (needs auth → pooled login once per worker)
    Fx-->>Spec: new MemberService(request, token, deviceId)
    Spec->>Svc: findReceiver(mobile)
    Svc->>Base: get<FindMemberResponse>(ENDPOINTS.member.findReceiver, {phone_number})
    Base->>Base: beforeRequest() (throttle) + headers()
    Base->>Log: Logger.request(...) + step("GET /api/...")
    Base->>PW: request.get(path, {headers, params, timeout: 3000})
    PW->>API: HTTPS GET
    API-->>PW: 200 JSON
    PW-->>Base: APIResponse
    Base->>Log: Logger.response(...) + attach to test
    Base-->>Svc: {status, body, raw}
    Svc-->>Spec: ApiResponse<FindMemberResponse>
    Spec->>Val: assertFindReceiverSuccess(res, {...})
    Val-->>Spec: { user_slug } (or the test fails)
    Spec->>Rep: list / HTML / Allure (with step + attachment)
```

Short form:

**Test → Fixture → (Flow) → Service → BaseApiClient → Playwright → HTTPS → Server → Response → BaseApiClient (log + attach) → Validator/expect → Report**

---

## Lesson 6.4 — Configuration and environment management

```mermaid
flowchart LR
    ENVF[".env (optional, git-ignored)"] -->|dotenv| PE[process.env]
    PE -->|TEST_ENV, CONFIG_PATH| EC[env.config.ts]
    JSON1["src/config/environments/staging.json"] --> EC
    JSON2["external file via CONFIG_PATH"] --> EC
    PE -->|VERBOSE, API_CALL_DELAY_MS,<br/>DELETE_LOCK_USERS, CI| GS[global-setup.ts resolvers]
    GS --> EC
    EC --> ENV["ENV object"]
    ENV --> EP[endpoints.ts → ENDPOINTS]
    ENV --> PC[playwright.config.ts baseURL/timeout]
    ENV --> BAC[BaseApiClient: appAgent, delay]
    ENV --> LOG[Logger: verbose]
    EP --> Services
```

| Variable | Default | Effect | Read in |
|---|---|---|---|
| `TEST_ENV` | `staging` | picks `environments/<name>.json` | env.config.ts |
| `CONFIG_PATH` | unset | load config from an external file (supports `~`) | env.config.ts |
| `VERBOSE` | `false` | print every request/response to the console | global-setup.ts → Logger |
| `API_CALL_DELAY_MS` | `200` | wait before every API call | global-setup.ts → BaseApiClient |
| `DELETE_LOCK_USERS` | `true` | sweep stale account lock files at start | global-setup.ts |
| `CI` | unset | forces headless | global-setup.ts |

Only `staging.json` exists, so there is effectively **one environment**. Adding `qa.json` and running `TEST_ENV=qa npx playwright test` is the designed extension point.

**Endpoint composition** ([endpoints.ts](../../src/config/endpoints.ts)):
- Static paths come straight from JSON: `ENDPOINTS.auth.login`.
- Versioned groups `{ versions: ["v1","v2"], invoice: "..." }` expand to `ENDPOINTS.requestPayment.v1.invoice` / `.v2.invoice`.
- Path parameters become functions: `ENDPOINTS.transactions.detail(invoiceId)`.
- Admin hosts are prefixed: `ENDPOINTS.payweb.*` = `web_url + path`, `ENDPOINTS.wave.*` = `wave_url + path`.

---

## Lesson 6.5 — Authentication utilities

| Piece | File | Role |
|---|---|---|
| `AuthService` | [AuthService.ts](../../src/services/auth/AuthService.ts) | raw auth endpoints (login, validateOTP, logout, biometric…) |
| `AuthFlow.fullLogin` | [AuthFlow.ts](../../src/services/auth/AuthFlow.ts) | login → challenge → OTP → tokens |
| `loginWithPooledAccount` | AuthFlow.ts | claim a free account + login + walk on 429 |
| `loginWithPooledBiometricAccount` | AuthFlow.ts | same, with a biometric token |
| `auth` worker fixture | [apiFixtures.ts](../../src/fixtures/apiFixtures.ts) | one login per worker, shared token |
| `AccountPool` | [AccountPool.ts](../../src/utils/AccountPool.ts) | lock files so accounts are never shared concurrently |
| `JwtGeneratorService` | [JwtGeneratorService.ts](../../src/utils/JwtGeneratorService.ts) | RS256 biometric JWTs |
| `getOtp` / `generateDeviceId` | [dataGenerator.ts](../../src/utils/dataGenerator.ts) | staging OTP + random 32-hex device ID |
| Admin auth | payweb services | `auth_key`/`auth_secret` headers |
| Merchant auth | AutoPaymentService, SDK specs | `Application-Key`/`Secret` (+ AES/RSA) |

**Token management strategy:** the access token is obtained **once per worker** and injected into every service through the fixtures. There is **no refresh logic**. The worker's life (one run) is shorter than the token's expiry, so it's not needed. 💡 If runs become longer, add a refresh step in the `auth` fixture.

---

## Lesson 6.6 — Assertions architecture

```mermaid
flowchart LR
    Spec --> EA["expectApiError()<br/>utils/apiAssertions.ts<br/>(all negative tests)"]
    Spec --> TFV["TransactionFlowValidator<br/>invoice / 2FA / confirm / verify / capture / balance"]
    Spec --> TV["TransactionValidator<br/>history row + invoice detail (fetches)"]
    Spec --> LV["LimitValidator<br/>consumed limit deltas"]
    Spec --> NV["NotificationValidator<br/>polls + template regex (fetches)"]
    Spec --> CV["CommonValidator<br/>findMerchant / findReceiver"]
    EA & TFV & TV & LV & NV & CV --> EXP["Playwright expect (imported via @fixtures/apiFixtures)"]
    K["constants: ERROR_CODES, ERROR_TITLES, TX_STATUS,<br/>CUSTOMER_TRANSACTION_DISPLAY_NAMES, NOTIFICATION_TITLE_TEMPLATES"] --> EA & TV & NV
```
Design rule (from the comments): *"a contract change only needs fixing here"*. Every validator method uses `static`, so no object is created. Calling `TransactionFlowValidator.assertConfirmSuccess(res, id)` is enough.

---

## Lesson 6.7 — Dependency map (who imports whom)

Counted from the actual imports (`number = how many files import it`):

| File | Importers | Meaning |
|---|---|---|
| constants/statusCodes.ts | 33 | the most shared file |
| fixtures/apiFixtures.ts | 28 | every spec + every validator (for `expect`) |
| utils/dataGenerator.ts | 25 | OTP / IDs / random data |
| fixtures/userFixtures.ts | 25 | test data |
| constants/errorCodes.ts | 22 | negative tests |
| config/endpoints.ts | 18 | all services |
| core/Logger.ts, config/env.config.ts, services/member/MemberService.ts | 16 each | |
| core/BaseApiClient.ts | 13 | every service |
| constants/tags.ts | **0** | unused |

> ℹ️ Validators import `expect` from `@fixtures/apiFixtures`, which imports the services. That works, but it couples assertion code to the fixture file. 💡 Importing `expect` straight from `@playwright/test` in validators would decouple them.

---

## Lesson 6.8 — Test execution architecture (one complete run)

```mermaid
sequenceDiagram
    participant CLI as npx playwright test
    participant CFG as playwright.config.ts
    participant GS as global-setup.ts
    participant W as Worker N (process)
    participant FX as Fixtures
    participant T as Tests in a file
    participant R as Reporters
    CLI->>CFG: load (imports env.config → reads staging.json)
    CLI->>GS: globalSetup(): delete allure-results, sweep stale .lock files
    CLI->>W: start up to `workers` processes, hand out spec files
    W->>FX: first test needs `auth` → claimAccount + fullLogin (once)
    loop each test in the file
      FX->>T: build test fixtures (services, flows), _testLogger sets labels
      T->>T: steps → HTTP calls → assertions
      FX->>FX: teardown: _testLogger attaches logs; recipient locks released
      T->>R: result (pass/fail/skip/flaky)
    end
    W->>FX: worker teardown: release the account lock
    R->>R: write html-report + allure-results
```

### ✍️ Exercise
Draw (on paper) the layer path for `topUpFlow.executeWithPinAndOtp(...)`. Which files are involved?

<details><summary>Solution</summary>

Spec → `topUpFlow` fixture ([apiFixtures.ts](../../src/fixtures/apiFixtures.ts)) → [TopUpFlow.ts](../../src/services/topUp/TopUpFlow.ts) → [TopUpService.ts](../../src/services/topUp/TopUpService.ts) (`createInvoice`, `confirm`, `verifyOtp`) → [endpoints.ts](../../src/config/endpoints.ts) (`ENDPOINTS.topUp.*`) → [BaseApiClient.ts](../../src/core/BaseApiClient.ts) → Playwright → API. It also uses [dataGenerator.ts](../../src/utils/dataGenerator.ts) (`getOtp`), [statusCodes.ts](../../src/constants/statusCodes.ts) / [errorCodes.ts](../../src/constants/errorCodes.ts), and [Logger.ts](../../src/core/Logger.ts).
</details>

### ❓ Knowledge check
1. What is the difference between a Service and a Flow?
2. Where do you change the staging base URL?
3. Why do flows `throw new Error` instead of calling `expect`?

<details><summary>Answers</summary>

1. A Service has one method per endpoint. A Flow chains several service calls into a business journey.
2. `src/config/environments/staging.json` (`baseURL`), or point `CONFIG_PATH` to another file.
3. Flows are also used as **setup** for other tests. A plain error says "the setup broke" (Allure: *broken*) rather than "the feature under test failed".
</details>

➡️ **Next:** [Module 07 — Advanced API Automation](07-advanced-api-automation.md)
