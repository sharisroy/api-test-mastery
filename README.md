# api-test-mastery

A free, project-based course that takes you from **"what is programming?"** to **advanced TypeScript API automation with Playwright**.

It is written for manual testers, QA engineers moving into automation, and developers who want to test APIs properly. You don't need any programming experience to start.

**Start here:** [TUTORIAL.md](TUTORIAL.md) has the full table of contents, a learning roadmap and a 12-week study plan.

---

## What you will learn

- **Programming from zero:** variables, conditions, loops, functions, and then JavaScript and TypeScript up to Promises, async/await, generics and utility types.
- **API testing fundamentals:** HTTP, REST, status codes, headers, authentication, 2FA/OTP flows, request chaining, idempotency and rate limits.
- **Playwright Test for APIs:** the `request` context, assertions, `expect.poll`, steps, tags, fixtures, hooks, parallel workers, retries and reports (HTML and Allure).
- **Real-world test architecture:** a layered design (spec → fixture → flow → service → core), config per environment, account pooling, test data and cleanup.
- **Tooling:** Node.js and npm, Git workflows, and CI/CD with GitLab CI and GitHub Actions.
- **Advanced topics:** linting and type-checking, JSON Schema and contract testing, mocking, GraphQL/WebSockets/webhooks, OWASP API security testing, and load testing with k6.
- **AI tooling:** using MCP servers (Playwright and Git) with Claude Code.
- **Career prep:** a graded practice workbook, debugging puzzles, mini-projects and interview questions.

---

## Course outline

| # | Module | Topics |
|---|---|---|
| 00 | [Welcome to API Automation Testing](docs/tutorial/00-welcome.md) | APIs, HTTP, setup, your first test run |
| 01 | [Programming Fundamentals](docs/tutorial/01-programming-fundamentals.md) | variables, types, operators, conditions, loops, functions, errors |
| 02 | [JavaScript](docs/tutorial/02-javascript.md) | arrow functions, array methods, classes, modules, Promises, async/await |
| 03 | [TypeScript](docs/tutorial/03-typescript.md) | interfaces, unions, `as const`, generics, utility types, `tsconfig.json` |
| 04 | [API Testing Fundamentals](docs/tutorial/04-api-testing-fundamentals.md) | REST, methods, status codes, headers, auth, positive/negative/boundary tests |
| 05 | [Playwright Test](docs/tutorial/05-testing-framework.md) | config, assertions, fixtures, hooks, parallelism, retries, reports |
| 06 | [Project Architecture](docs/tutorial/06-project-architecture.md) | folder layout, layers, request lifecycle, config and auth |
| 07 | [Advanced API Automation](docs/tutorial/07-advanced-api-automation.md) | data-driven tests, account pooling, side effects, cleanup, flakiness |
| 08 | [Node.js & npm](docs/tutorial/08-nodejs-and-npm.md) | runtime, packages, scripts, environment variables |
| 09 | [Git & GitHub](docs/tutorial/09-git-and-github.md) | daily commands, branches, conflicts, pull/merge requests, SSH |
| 10 | [CI/CD](docs/tutorial/10-cicd-and-github-actions.md) | GitLab CI line by line, a GitHub Actions equivalent |
| 11 | [Code Walkthrough](docs/tutorial/11-real-project-walkthrough.md) | every core file, service and flow, plus a capstone exercise |
| 12 | [Professional Skills](docs/tutorial/12-professional-testing-skills.md) | test strategy, SOLID, patterns, reviews, production readiness |
| 13 | [Code Quality](docs/tutorial/13-code-quality-and-static-analysis.md) | `tsc --noEmit`, ESLint, Prettier, Husky + lint-staged |
| 14 | [Schema & Contract Testing](docs/tutorial/14-schema-and-contract-testing.md) | JSON Schema, Ajv, Zod, OpenAPI, Pact |
| 15 | [Mocking & Test Doubles](docs/tutorial/15-mocking-and-test-doubles.md) | stubs, fakes, spies, mock servers, simulating failures |
| 16 | [Beyond REST](docs/tutorial/16-beyond-rest-graphql-websockets-webhooks.md) | GraphQL, WebSockets, webhooks, SSE, gRPC, file uploads |
| 17 | [API Security Testing](docs/tutorial/17-api-security-testing.md) | OWASP API Top 10, BOLA, JWT tampering, mass assignment |
| 18 | [Performance & Load Testing](docs/tutorial/18-performance-and-load-testing.md) | percentiles, latency guards, k6, thresholds |
| 19 | [Practice Workbook & Interview Prep](docs/tutorial/19-practice-workbook-and-interview-prep.md) | Levels 1–5 exercises, puzzles, mini-projects, interview questions |
| 20 | [MCP Servers: Playwright & Git](docs/tutorial/20-mcp-servers-playwright-and-git.md) | MCP basics, `.mcp.json`, using the servers with Claude Code |

**References:** [Keywords & API Reference](docs/tutorial/keywords-reference.md) (every keyword used in the code, explained) and the [Glossary](docs/tutorial/glossary.md) (plain-English definitions).

---

## How to use this course

**Read it on GitHub.** Every module is a Markdown file, and diagrams are written in Mermaid, which GitHub renders automatically. Just click a module above.

**Or clone it and read locally** (VS Code's Markdown preview works well):

```bash
git clone https://github.com/sharisroy/api-test-mastery.git
cd api-test-mastery
code .
```

**Suggested pace:** about one module per week for the first 12 weeks. See the weekly plan in [TUTORIAL.md](TUTORIAL.md#recommended-sequence-and-pace). Keep the [keywords reference](docs/tutorial/keywords-reference.md) open in a second tab while you read code.

---

## About the example project

The course teaches through a realistic API test suite for an **example mobile-wallet backend** (send money, top up, pay merchants, request payments). The service, hosts and URLs in the course are **fictional placeholders**:

| Placeholder | Meaning |
|---|---|
| `https://api-stage.example.com` | the staging API the tests call |
| `https://git.example.com/qa-team/customer-backend-apis.git` | the test suite's repository |
| `X-Device-Id`, `X-Session-Id`, `X-Challenge-Token` | custom request/response headers |

> **Note:** this repository contains the course material only. Links in the modules to `src/...` files refer to the example test suite and do not open here. The code snippets inside each module are complete enough to follow along and adapt to your own API.

To practise against a real API, point the examples at any public test API (for example a local mock server from [Module 15](docs/tutorial/15-mocking-and-test-doubles.md)) or at your own project's staging environment.

---

## Repository structure

```
api-test-mastery/
├── README.md              ← you are here
├── TUTORIAL.md            ← table of contents, roadmap, weekly plan
├── .mcp.json              ← Playwright + Git MCP servers for Claude Code
└── docs/
    └── tutorial/
        ├── 00-welcome.md … 20-mcp-servers-playwright-and-git.md
        ├── keywords-reference.md
        └── glossary.md
```

---

## Prerequisites

- A computer running macOS, Linux, or Windows (with Git Bash or WSL).
- [Node.js](https://nodejs.org/) 20 or newer, for running Playwright examples.
- A code editor; [VS Code](https://code.visualstudio.com/) is recommended.
- No programming knowledge. Module 01 starts from zero.

---

## MCP quick start (Claude Code)

This repo includes [.mcp.json](.mcp.json) with two MCP servers for Claude Code: a **Playwright** browser and **Git** tools.

```bash
brew install node uv          # prerequisites (npx + uvx)
git clone https://github.com/sharisroy/api-test-mastery.git
cd api-test-mastery
claude                        # approve "playwright" and "git" when asked, then type /mcp
```

Full guide: [Module 20 — MCP Servers: Playwright & Git](docs/tutorial/20-mcp-servers-playwright-and-git.md).

---

## Contributing

Found a typo, a broken link or an unclear explanation? Open an issue or a pull request. Suggestions for new exercises and modules are welcome too.

## Author

Created by [Haris Chandra Roy](https://github.com/sharisroy).
