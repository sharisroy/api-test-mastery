# 🎓 API Test Mastery — From Zero to Advanced TypeScript API Automation

A project-based course built around a realistic API test suite for an **example mobile-wallet backend** (a fictional service). It starts with "what is programming?" and ends with you able to design, write, debug, maintain and extend the Playwright + TypeScript API test suite, and run it in CI.

> The example suite uses Playwright 1.59.1, has 527 tests in 23 spec files and runs on GitLab CI. Hosts and URLs such as `api-stage.example.com` are placeholders, and links to `src/...` files refer to that example suite, which is not included in this repository.
> Markers used throughout: **✅ Implemented** · **🟡 Partial** · **💡 Recommended (not in the repo yet)**.

---

## 📚 Table of contents

| # | Module | You will learn |
|---|---|---|
| 00 | [Welcome to API Automation Testing](docs/tutorial/00-welcome.md) | APIs, HTTP, the project, setup, your first test run |
| 01 | [Programming Fundamentals](docs/tutorial/01-programming-fundamentals.md) | variables, types, operators, conditions, loops, functions, errors |
| 02 | [JavaScript — Beginner to Advanced](docs/tutorial/02-javascript.md) | arrow functions, array methods, destructuring, spread, classes, modules, **Promises, async/await**, event loop, JSON, fetch |
| 03 | [TypeScript — Beginner to Advanced](docs/tutorial/03-typescript.md) | interfaces, unions, `as const`, **generics**, access modifiers, utility types, narrowing, `tsconfig.json` |
| 04 | [API Testing Fundamentals](docs/tutorial/04-api-testing-fundamentals.md) | REST, methods, status codes, headers, params, auth, positive/negative/boundary, chaining, CRUD, idempotency, rate limits |
| 05 | [The Testing Framework: Playwright Test](docs/tutorial/05-testing-framework.md) | config, `request`, assertions, `expect.poll`, steps, tags, **fixtures**, hooks, parallelism, retries, debugging, reports |
| 06 | [Project Architecture](docs/tutorial/06-project-architecture.md) | folders, layers, request lifecycle diagrams, config/env, auth, validators, the dependency map |
| 07 | [Advanced API Automation](docs/tutorial/07-advanced-api-automation.md) | dynamic data, data-driven tests, account pooling, schema/contract testing, side effects, cleanup, flakiness, performance, security, encryption |
| 08 | [Node.js, npm & Configuration](docs/tutorial/08-nodejs-and-npm.md) | Node built-ins, npm, `package.json` / `global-setup.ts` / `env.config.ts` line by line, env vars |
| 09 | [Git & GitHub (GitLab)](docs/tutorial/09-git-and-github.md) | daily commands, branches, conflicts, MRs, `.gitignore`, SSH, workflow |
| 10 | [CI/CD: GitLab CI & GitHub Actions](docs/tutorial/10-cicd-and-github-actions.md) | YAML, `.gitlab-ci.yml` line by line, push→results flow, debugging pipelines, a GitHub Actions equivalent |
| 11 | [Real Project — Complete Code Walkthrough](docs/tutorial/11-real-project-walkthrough.md) | every core file, service, flow, validator, utility, constant, script and spec, plus a capstone |
| 12 | [Professional Engineer Skills](docs/tutorial/12-professional-testing-skills.md) | strategy, design, SOLID, patterns, reviews, debugging, security, coverage, production readiness |
| | **🚀 Advanced track** | |
| 13 | [Code Quality: Type-Checking, Linting & Hooks](docs/tutorial/13-code-quality-and-static-analysis.md) | `tsc --noEmit`, ESLint + typescript-eslint, Playwright lint rules, Prettier, Husky + lint-staged, a CI verify stage |
| 14 | [Schema & Contract Testing](docs/tutorial/14-schema-and-contract-testing.md) | JSON Schema, Ajv, Zod, where schemas live, strict vs loose, OpenAPI, Pact, shape snapshots |
| 15 | [Mocking, Stubbing & Test Doubles](docs/tutorial/15-mocking-and-test-doubles.md) | stub/fake/spy/mock, unit-testing helpers, a Node mock server, Prism, `page.route`, simulating failures |
| 16 | [Beyond REST](docs/tutorial/16-beyond-rest-graphql-websockets-webhooks.md) | GraphQL, WebSockets, webhooks (`CallbackInbox`), SSE, gRPC, multipart uploads |
| 17 | [API Security Testing](docs/tutorial/17-api-security-testing.md) | OWASP API Top 10, BOLA, JWT tampering, mass assignment, role matrices, hostile inputs |
| 18 | [Performance & Load Testing](docs/tutorial/18-performance-and-load-testing.md) | percentiles, test types, latency guards, k6 scripts, stages, thresholds, reading results, CI |
| 19 | [Practice Workbook & Interview Prep](docs/tutorial/19-practice-workbook-and-interview-prep.md) | graded exercises (Levels 1–5), debugging puzzles, mini-projects, interview questions, self-assessment |
| | **🤖 AI tooling** | |
| 20 | [MCP Servers: Playwright & Git](docs/tutorial/20-mcp-servers-playwright-and-git.md) | what MCP is, prerequisites, `.mcp.json` line by line, using the Playwright and Git servers, scopes, sharing through Git, debugging, safety |
| 📖 | [Keywords & API Reference](docs/tutorial/keywords-reference.md) | **every keyword** used in the code (`async`, `await`, `Promise`, `interface`, `as const`, `?.`, `??`…), plus Node, Playwright and Allure APIs |
| 📖 | [Glossary](docs/tutorial/glossary.md) | plain-English definitions |

---

## ✅ Prerequisites
- A computer (macOS, Linux or Windows with Git Bash/WSL).
- Willingness to type and run code. **No programming knowledge required.**
- To run tests for real: Node.js 20+ and an API to point them at (your own staging environment, or a local mock server from [Module 15](docs/tutorial/15-mocking-and-test-doubles.md)). See [Module 00](docs/tutorial/00-welcome.md#lesson-05--set-up-your-computer).

---

## 🗺️ Learning roadmap

```mermaid
flowchart LR
    subgraph Foundations
      M0[00 Welcome] --> M1[01 Programming] --> M2[02 JavaScript] --> M3[03 TypeScript]
    end
    subgraph Testing
      M4[04 API Testing] --> M5[05 Playwright] --> M6[06 Architecture]
    end
    subgraph Mastery
      M7[07 Advanced] --> M11[11 Walkthrough] --> M12[12 Professional]
    end
    subgraph Tooling
      M8[08 Node & npm] --> M9[09 Git] --> M10[10 CI/CD]
    end
    subgraph Advanced["Advanced track"]
      M13[13 Code quality] --> M14[14 Schema & contracts] --> M15[15 Mocking] --> M16[16 Beyond REST] --> M17[17 Security] --> M18[18 Performance]
    end
    M3 --> M4
    M6 --> M7
    M6 --> M8
    M10 --> M11
    M12 --> M13
    M18 --> M19[19 Workbook & interview prep]
    M19 --> M20[20 MCP: Playwright & Git]
    REF[(Keywords reference<br/>+ Glossary)] -.-> M2 & M3 & M5 & M11
```

### Recommended sequence and pace
| Week | Modules | Goal |
|---|---|---|
| 1 | 00, 01 | Run your first test; read simple code |
| 2 | 02 | Understand every JavaScript construct used in a spec |
| 3 | 03 | Read services and types fluently |
| 4 | 04, 05 | Write your first API test with fixtures and validators |
| 5 | 06, 08 | Navigate the whole repo; change config safely |
| 6 | 07 | Write data-driven, negative and e2e tests with cleanup |
| 7 | 09, 10 | Branch, open an MR, run the GitLab pipeline |
| 8 | 11, 12 | Walk through every file; complete the capstones |
| 9 | 13, 14 | Add type-checking, linting and schema validation |
| 10 | 15, 16 | Mock failure scenarios; test GraphQL, WebSockets and webhooks |
| 11 | 17, 18 | Write security tests and a k6 load test |
| 12 | 19, 20 | Work through Levels 1–5, the puzzles and one mini-project; set up the MCP servers |

**Tip:** [Module 20](docs/tutorial/20-mcp-servers-playwright-and-git.md) has no prerequisites. Do it on day one if you want Claude Code's browser and Git tools while you learn.

**Tip:** you can start [Module 19](docs/tutorial/19-practice-workbook-and-interview-prep.md) early. Do each level as soon as you finish the modules it covers.

**Tip:** keep [keywords-reference.md](docs/tutorial/keywords-reference.md) open in a second tab. Whenever you meet an unfamiliar word in the code (`Promise`, `Awaited`, `override`, `test.step`…), look it up there.

---

## 🧭 Module descriptions

- **00 – Welcome:** what an API is, how HTTP works, why API automation matters, what this repository tests, and how to install and run it.
- **01 – Programming fundamentals:** the absolute basics, each tied to a real line of project code.
- **02 – JavaScript:** everything the project's code is made of, with deep lessons on Promises and async/await.
- **03 – TypeScript:** how types describe requests/responses, how generics power `BaseApiClient`, and why `as const` replaces enums here.
- **04 – API testing fundamentals:** REST concepts mapped to this backend's invoice → confirm → OTP contract, its headers and its error-code system.
- **05 – Playwright:** the config line by line, the request context, assertions, polling, fixtures (worker vs test scope, auto fixtures), hooks, parallelism and reports.
- **06 – Architecture:** the five layers (spec → fixture → flow → service → core), diagrams of a request's journey, and configuration flow.
- **07 – Advanced:** techniques that are implemented (pooling, side-effect checks, cleanup, flake prevention, encryption) and improvements (schema/contract testing, performance, security).
- **08 – Node & npm:** the runtime, packages and scripts, environment variables, and the security note about committed secrets.
- **09 – Git:** the workflow on this repo's GitLab (`develop` as the integration branch).
- **10 – CI/CD:** the real manual GitLab pipeline explained line by line, its gaps, and a GitHub Actions translation.
- **11 – Walkthrough:** a file-by-file tour with exercises and a capstone that adds a new endpoint end to end.
- **12 – Professional skills:** strategy, clean code, SOLID, patterns, reviews and a production-readiness checklist.
- **13 – Code quality:** catch type errors, missing `await`s and stray `test.only`s before the tests run.
- **14 – Schema & contracts:** validate real response bodies at runtime and protect the API agreement between teams.
- **15 – Mocking:** test your own helpers without a network, and simulate errors and timeouts the real backend rarely produces.
- **16 – Beyond REST:** the same testing skills applied to GraphQL, WebSockets, webhooks, SSE, gRPC and file uploads.
- **17 – Security:** the OWASP API Top 10 turned into concrete Playwright tests (BOLA, auth, roles, inputs).
- **18 – Performance:** latency guards in the suite and real load tests with k6, with SLO thresholds.
- **19 – Workbook:** graded practice from beginner to expert, debugging puzzles, mini-projects and interview prep.
- **20 – MCP servers:** use the repo's Playwright and Git MCP servers with Claude Code, locally and shared through Git.

---

## 🎯 Final learning objectives

By the end you will be able to:
- Read and write JavaScript and TypeScript confidently, including Promises, async/await, generics and utility types.
- Explain HTTP, REST, status codes, headers, authentication and this backend's 2FA contract.
- Use Playwright Test for API testing: fixtures, steps, assertions, polling, tags, parallel workers, retries and reports.
- Find your way around every folder and file of this project and explain how they connect.
- Write new positive, negative, boundary, data-driven and end-to-end API tests independently.
- Create reusable services, flows and validators.
- Handle authentication, account pooling, dynamic test data and cleanup safely under parallel execution.
- Validate responses deeply (data, format, side effects) and add schema validation.
- Debug failing, broken, skipped and flaky tests from the reports.
- Use Git professionally and run, read and improve the GitLab CI pipeline.
- Maintain, extend and improve this automation project.
- Add static checks (type-checking, linting, formatting) and runtime schema validation.
- Use mocks and mock servers to cover failure scenarios.
- Test GraphQL, WebSocket and webhook APIs.
- Write security tests based on the OWASP API Top 10, and load tests with k6.

---

## 🔎 Quick facts about the example test suite

| Item | Value |
|---|---|
| Language / runtime | TypeScript on Node.js (CI: `node:22`) |
| Framework | `@playwright/test` ^1.59.1 (API + Chrome for 2 browser flows) |
| Reports | list, HTML (`reports/html-report`), Allure 3 (`reports/allure-report`, archived) |
| Tests | 527 in 23 files · `@regression` 524 · `@negative` 416 · `@smoke` 42 · `@sanity` 33 · `@e2e` 26 |
| CI | GitLab CI, a manual job (`TEST_TAG`, `WORKERS`). **No GitHub Actions** |
| Config | `src/config/environments/staging.json` (+ `TEST_ENV`, `CONFIG_PATH`, `VERBOSE`, `API_CALL_DELAY_MS`, `DELETE_LOCK_USERS`) |
| Not present | type-check step, linter, schema library, DB access, performance tests |

Back to the [README](README.md) for an overview of this repository.
