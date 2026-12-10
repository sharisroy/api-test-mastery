# Module 12 — Professional API Automation Engineer Skills

> **Previous:** [Module 11](11-real-project-walkthrough.md) · **Next:** [Module 13 — Code Quality](13-code-quality-and-static-analysis.md) · **Back to:** [TUTORIAL.md](../../TUTORIAL.md)

---

## 12.1 Test strategy and planning
A **test strategy** answers *what to test, how deep, and when*. This project's (implicit) strategy:

| Layer | Tag | When to run | Size |
|---|---|---|---|
| Sanity | `@sanity` | every deploy / default CI run | 33 |
| Smoke | `@smoke` | before deeper runs | 42 |
| E2E side effects | `@e2e` | nightly / pre-release | 26 |
| Negative | `@negative` | regression | 416 |
| Regression | `@regression` | release candidate | 524 |

**Plan a new feature:** list the endpoints → the happy path → the side effects (balance, history, limits, notifications) → the error catalogue (status/code/field) → state-based cases (blocked users, limits) → cleanup needs → tags.

## 12.2 Test case design
- One behaviour per test. The title says the expected outcome ("Rejects zero amount on create invoice").
- Arrange → Act → Assert, expressed as `test.step`s.
- Assert **business meaning**, not just status (`total_amount = amount + fee`, balance delta).
- Use the techniques from Module 07: equivalence partitioning, BVA, state transitions, pairwise testing for combinations.

## 12.3 Automation architecture and maintainability
The layered design (Module 06) gives:
- **Single responsibility:** a Service maps endpoints, a Flow orchestrates, a Validator asserts.
- **DRY:** one place for headers (BaseApiClient), one place for each contract (TransactionFlowValidator), one place for error codes.
- **Readable failures:** a custom message on every `expect`.

## 12.4 Clean code checklist (applied to this repo)
| Rule | Good example in repo | Watch-out in repo |
|---|---|---|
| Meaningful names | `assertBalanceDebitedExactly` | — |
| No magic numbers | `HTTP.UNPROCESSABLE`, `OTP.RESEND_TIMEOUT_SECONDS` | literal amounts like `1000` are fine if obvious |
| Small functions | service methods | some e2e tests are 100+ lines; extract helpers |
| Comments explain *why* | "Confirmed live: …" notes | comments that drifted from the code (global-setup "CI always verbose") |
| Remove dead code | — | unused `TAGS` constant, `BaseApiClient.put` unused, unused imports in some specs |

## 12.5 SOLID in this project
| Principle | Where you see it |
|---|---|
| **S**ingle responsibility | Service vs Flow vs Validator |
| **O**pen/closed | new domains = a new `extends BaseApiClient`, without editing the base |
| **L**iskov substitution | any service can be used wherever a `BaseApiClient` is expected |
| **I**nterface segregation | `Pick<GetTokenResModel,'token'\|'customer_slug'>` asks only for what is needed |
| **D**ependency inversion | fixtures inject services/flows; flows receive services through their constructor |

## 12.6 Design patterns used
| Pattern | Where |
|---|---|
| Template method / inheritance | `BaseApiClient.perform` + overridable `headers()` |
| Service object (API client) | `*Service` classes |
| Facade | `*Flow` classes hide multi-call journeys |
| Dependency injection | Playwright fixtures |
| Object pool | AccountPool |
| Factory method | `CallbackInbox.create()` (private constructor) |
| Strategy (by parameter) | `PartnerWebPage` card brand → Mastercard/Visa flow; `assertConfirmResponse` branching |
| Builder-ish | `endpoints.ts` `versioned()` |
| Memoization | `recipientSlugCache` |

## 12.7 Code reviews
Review for: correctness of the expected values, missing cleanup, shared-state risks under parallel workers, hard-coded data, rate-limit impact (logins per test), flakiness (sleeps), clear titles/tags, and no secrets. Ask "what happens if this test fails halfway?"

## 12.8 Debugging strategies
1. Classify: **failed** (assertion) vs **broken** (setup/network) vs **skipped** (connection) vs **flaky** (passed on retry).
2. Read the attached request/response in the report.
3. Reproduce alone: `--workers=1 --retries=0 -g "<title>"`, with `VERBOSE=true`.
4. Compare with a manual call (Postman/curl) using the same headers.
5. Check environment state: is the account blocked, a limit left applied, 2FA off? (CustomerCX `getCustomerDetails`)
6. Decide: a product bug (report it with the request/response), a test bug (fix it), or environment (escalate).

## 12.9 Logging and reporting
- ✅ Every call is attached, with Allure steps, failure categories and an archived history.
- 💡 Mask secrets in logs; add a JUnit reporter for CI widgets; add trace-on-failure for browser tests.

## 12.10 Security best practices for test code
- Keep secrets out of Git (CONFIG_PATH / CI variables), rotate the exposed staging keys, and mask tokens in logs.
- Least privilege: admin keys are used only by the payweb services.
- Never point the suite at production (the OTP rule, refunds and status changes would be dangerous).

## 12.11 Performance and scalability of the suite
- Scales with workers **only as far as the account pool and the rate limits allow** (60 accounts; CI uses 20 workers).
- 💡 Shard in CI (`--shard`), lower `API_CALL_DELAY_MS` where safe, and share more setup through `beforeAll`.

## 12.12 Coverage and regression strategy
| Area | Coverage |
|---|---|
| Auth, Send Money, Top Up, Make Payment, Request Payment, Auto Payment, Add Money (card) | positive + negative |
| Withdraw (bank/MFS) | positive only, 💡 add negatives |
| Group Send Money | placeholder |
| Bill payment, donation, request money, debit card | constants exist, **no tests** |

Track coverage as an **endpoint × scenario matrix**. 💡 Generate it from `ENDPOINTS` versus the service methods used in specs.

## 12.13 Production-ready automation checklist
- [ ] Type-check in CI (`tsc --noEmit`)
- [ ] Lint/format (ESLint + Prettier)
- [ ] Secrets externalised
- [ ] Automatic CI trigger (MR smoke + nightly regression)
- [ ] Browser image for 3DS/WEB tests in CI
- [ ] JUnit/MR reporting + notifications (Slack/email)
- [ ] Runtime schema validation
- [ ] Flaky-test tracking (retry statistics in Allure history)

## 12.14 A professional daily workflow
```mermaid
flowchart LR
    A[Pick ticket] --> B[git switch -c feature/...]
    B --> C[Explore API manually]
    C --> D[Add types + service method]
    D --> E[Write positive + negative tests]
    E --> F[Run locally, read report]
    F --> G[Commit + push]
    G --> H[Merge Request + review]
    H --> I[Run pipeline with tag]
    I --> J[Merge to develop]
```

### Final exercise (capstone)
Add **negative tests for MFS withdrawal**: invalid MFS code, amount 0, blank phone number, wrong PIN, wrong OTP. Use `withdrawMoneyService`, `expectApiError` and `getOtp`, and tag them `@regression @negative`. Put them in `tests/withdrawMoney/mfs/mfsNegative.spec.ts`. The Allure suite becomes "Negative" automatically.

<details><summary>Starter</summary>

```ts
import { expect, test } from '@fixtures/apiFixtures';
import { HTTP } from '@constants/statusCodes';
import { ERROR_CODES } from '@constants/errorCodes';
import { expectApiError } from '@utils/apiAssertions';

test.describe('Withdraw Money - MFS - Negative', () => {
  test('Rejects amount 0 on MFS invoice', { tag: ['@regression', '@negative'] },
    async ({ withdrawMoneyService }) => {
      const list = await withdrawMoneyService.getMfsList();
      const nagad = list.body.data.mfs_list.find(m => m.code === 'nagad')!;
      const res = await withdrawMoneyService.createMfsInvoice('nagad', {
        amount: 0, phone_number: '01XXXXXXXXX', beneficiary_name: 'Test Name',
        source_id: nagad.id, toc_agreement: true,
      });
      expectApiError(res, { status: HTTP.UNPROCESSABLE, code: ERROR_CODES.INVALID_DATA });
  });
});
```
Run the call manually first and assert the **real** code the backend returns.
</details>

🎓 **You've finished the core course.** Keep going with the advanced track: code quality, schema and contract testing, mocking, other API styles, security and performance, then test yourself in the practice workbook.

➡️ **Next:** [Module 13 — Code Quality: Type-Checking, Linting, Formatting & Git Hooks](13-code-quality-and-static-analysis.md)
