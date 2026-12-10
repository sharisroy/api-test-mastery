# Module 13 — Code Quality: Type-Checking, Linting, Formatting & Git Hooks

> **Previous:** [Module 12 — Professional Skills](12-professional-testing-skills.md) · **Next:** [Module 14 — Schema & Contract Testing](14-schema-and-contract-testing.md)
>
> Level: **Intermediate** · Legend: **✅ Implemented** · **🟡 Partial** · **💡 Recommended (not in the repo)**

The quick facts in [TUTORIAL.md](../../TUTORIAL.md) list "**no type-check step, no linter**". Playwright strips the types and runs the code without checking them, so a type error can sit in a spec until someone opens the file. This module shows how to catch those problems before the tests run.

| # | Lesson | Status |
|---|---|---|
| 13.1 | Why static analysis matters for a test suite | — |
| 13.2 | Type-checking with `tsc --noEmit` | 💡 |
| 13.3 | Linting with ESLint + typescript-eslint | 💡 |
| 13.4 | Playwright-specific lint rules | 💡 |
| 13.5 | Formatting with Prettier | 💡 |
| 13.6 | Git hooks with Husky + lint-staged | 💡 |
| 13.7 | Adding the checks to CI | 💡 |

---

## Lesson 13.1 — Why static analysis matters

### 🎯 Objectives
- Explain the difference between *static* checks (read the code) and *dynamic* checks (run the code).
- Name three bug types that a linter finds faster than a test run.

### 📖 What / Why / How
**Static analysis** means tools that read your source code without running it. They find mistakes in seconds, while a full API run takes minutes and needs network access to staging.

| Bug | Found by a test run? | Found statically? |
|---|---|---|
| Forgot `await` before `expect.poll(...)` | Sometimes. The test can pass without asserting anything | ✅ ESLint `no-floating-promises` |
| Passed a `string` where a `number` is expected | Only if that line runs | ✅ `tsc` |
| `test.only` committed by accident | ❌ Every other test silently stops running | ✅ `playwright/no-focused-test` |
| Unused import / variable | ❌ | ✅ ESLint |
| Tabs vs spaces, quote style arguments in review | ❌ | ✅ Prettier |

### ⚠️ Common mistake
"TypeScript checks my types when I run the tests." It doesn't. Playwright **transpiles** TypeScript (it removes the types) and never type-checks it. See [Module 03, Lesson 3.16](03-typescript.md#lesson-316--compilation-vs-transpilation-how-ts-actually-runs-here).

---

## Lesson 13.2 — Type-checking with `tsc --noEmit` 💡

### 📖 What is it?
`tsc` is the TypeScript compiler. `--noEmit` means "check everything, but don't write any `.js` files". It reads [tsconfig.json](../../tsconfig.json), so path aliases like `@fixtures/*` work.

### 🧪 Beginner example
```bash
npm i -D typescript          # already pulled in indirectly; add it explicitly
npx tsc --noEmit             # prints nothing and exits 0 when everything is fine
```
A typical error:
```
tests/sendMoney/sendMoney/sendMoney.spec.ts:42:51 - error TS2345:
Argument of type 'string' is not assignable to parameter of type 'number'.
```
Read it as **file:line:column — code — message**.

### 🏗️ Add it to the project (💡)
```jsonc
// package.json → "scripts"
"typecheck": "tsc --noEmit"
```

### 🐞 Debugging tips
- `Cannot find module '@utils/...'`: `tsconfig.json` needs `"baseUrl"` and `"paths"` for the alias. Playwright reads the same settings.
- Hundreds of errors on the first run: fix them module by module, or start with `"strict": false` and turn strict flags on one at a time.

---

## Lesson 13.3 — Linting with ESLint + typescript-eslint 💡

### 📖 What is it?
**ESLint** runs *rules* over your code. **typescript-eslint** adds rules that understand types. The most valuable one for async test code is `@typescript-eslint/no-floating-promises`: it reports any Promise you forgot to `await`.

### 🧪 Install and configure
```bash
npm i -D eslint @eslint/js typescript-eslint eslint-plugin-playwright
```
```js
// eslint.config.mjs  (ESLint 9 "flat config")
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import playwright from 'eslint-plugin-playwright';
import { defineConfig } from 'eslint/config';

export default defineConfig(
  { ignores: ['reports/**', 'test-results/**', 'node_modules/**'] },
  js.configs.recommended,
  tseslint.configs.recommended,
  {
    languageOptions: { parserOptions: { projectService: true } }, // enables type-aware rules
    rules: {
      '@typescript-eslint/no-floating-promises': 'error',  // missing await
      '@typescript-eslint/await-thenable': 'error',        // await on a non-Promise
      '@typescript-eslint/no-explicit-any': 'warn',
      'no-console': ['warn', { allow: ['warn', 'error'] }], // use Logger instead
    },
  },
  { ...playwright.configs['flat/recommended'], files: ['tests/**/*.ts'] },
);
```
```jsonc
// package.json → "scripts"
"lint": "eslint .",
"lint:fix": "eslint . --fix"
```

### 🔍 Line by line
- `ignores` keeps generated reports out of the scan.
- `projectService: true` lets rules ask TypeScript about types. Without it, `no-floating-promises` can't run.
- `no-console` nudges people to use the project's `Logger` (see [Module 11.2](11-real-project-walkthrough.md#112-srccoreloggerts)).

### ⚠️ Common mistake
Turning every rule to `error` on day one. The team then disables the linter. Start with `warn`, fix in batches, then raise to `error`.

---

## Lesson 13.4 — Playwright-specific rules 💡
`eslint-plugin-playwright` knows Playwright's API:

| Rule | Catches |
|---|---|
| `playwright/no-focused-test` | `test.only` / `test.describe.only` left in a commit |
| `playwright/no-skipped-test` | forgotten `test.skip` (set to `warn`; the repo uses intentional skips) |
| `playwright/missing-playwright-await` | `expect.poll(...)` or `test.step(...)` without `await` |
| `playwright/valid-expect` | `expect(x)` with no matcher |
| `playwright/no-conditional-in-test` | `if` inside a test (often hides a branch that never runs) |

💡 The config also has a `forbidOnly` option. Set `forbidOnly: !!process.env.CI` in [playwright.config.ts](../../playwright.config.ts) as a second safety net.

---

## Lesson 13.5 — Formatting with Prettier 💡
Prettier rewrites code into one consistent style, so reviews focus on logic.
```bash
npm i -D prettier eslint-config-prettier
```
```json
// .prettierrc
{ "singleQuote": true, "printWidth": 120, "tabWidth": 4, "trailingComma": "all" }
```
Add `eslint-config-prettier` as the **last** entry in `eslint.config.mjs`, so ESLint stops arguing with Prettier about spaces.

```jsonc
"format": "prettier --write .",
"format:check": "prettier --check ."
```

⚠️ Run `format` once in a **separate** merge request. Mixing a whole-repo reformat with real changes makes the diff impossible to review.

---

## Lesson 13.6 — Git hooks with Husky + lint-staged 💡
A **pre-commit hook** runs before Git accepts a commit. **lint-staged** limits the run to the files you staged, so it stays fast.
```bash
npm i -D husky lint-staged
npx husky init                       # creates .husky/pre-commit and a "prepare" script
echo "npx lint-staged" > .husky/pre-commit
```
```jsonc
// package.json
"lint-staged": {
  "*.ts": ["eslint --fix", "prettier --write"]
}
```
Type-checking needs the whole project, so keep `tsc --noEmit` in CI or in a `pre-push` hook instead.

---

## Lesson 13.7 — Adding the checks to CI 💡
A cheap job that fails fast, before the long API job:
```yaml
# .gitlab-ci.yml (sketch)
stages: [verify, test]

static-checks:
  stage: verify
  image: node:22
  script:
    - npm ci
    - npm run typecheck
    - npm run lint
    - npm run format:check
```
See [Module 10](10-cicd-and-github-actions.md) for how stages and jobs work.

---

### ✍️ Exercise
1. Add the `typecheck` script and run it. Write down how many errors appear.
2. Write a test that calls `expect.poll(...)` **without** `await`. Run it and watch it pass. Then turn on `no-floating-promises` and watch ESLint catch it.

<details><summary>Solution notes</summary>

```ts
test('floating poll', async ({ memberService }) => {
  expect.poll(async () => (await memberService.getWalletBalance()).status).toBe(999); // no await!
});
```
The test finishes before the poll resolves, so it reports **passed**. ESLint reports: `Promises must be awaited, end with a call to .catch, ...` on that line.
</details>

### ❓ Knowledge check
1. Why doesn't running Playwright tests catch type errors?
2. Which rule finds a missing `await`?
3. Why is `tsc` better in CI than in a pre-commit hook?

<details><summary>Answers</summary>

1. Playwright transpiles TypeScript and skips type-checking.
2. `@typescript-eslint/no-floating-promises` (and `playwright/missing-playwright-await` for Playwright calls).
3. It must check the whole project, which is slow. A pre-commit hook should take seconds.
</details>

### 📌 Summary
- `tsc --noEmit` checks types. ESLint checks patterns. Prettier fixes style.
- Hooks give fast local feedback. CI is the gate nobody can skip.
- Introduce rules gradually, as warnings first.

➡️ **Next:** [Module 14 — Schema & Contract Testing](14-schema-and-contract-testing.md)
