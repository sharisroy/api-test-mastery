# Module 08 — Node.js, npm and Project Configuration

> **Previous:** [Module 07](07-advanced-api-automation.md) · **Next:** [Module 09 — Git & GitHub/GitLab](09-git-and-github.md)

---

## Lesson 8.1 — What is Node.js?

**Node.js** is a program that runs JavaScript **outside the browser**, on your computer or a CI server. It adds what browsers don't have: file access (`fs`), processes (`process`, `child_process`), crypto, and an OS-level network stack.

| | Browser JavaScript | Node.js |
|---|---|---|
| `window`, `document` (the page) | ✅ | ❌ |
| `fs` (files), `path`, `os`, `child_process` | ❌ | ✅ |
| `process.env` (environment variables) | ❌ | ✅ |
| `fetch`, `setTimeout`, Promises | ✅ | ✅ |
| `require` / CommonJS modules | ❌ | ✅ |

### Node built-ins this project uses
| Module | Used for | File |
|---|---|---|
| `fs` | read JSON config, lock files, delete report folders | env.config.ts, AccountPool.ts, global-setup.ts, scripts |
| `path` / `node:path` | build file paths portably | env.config.ts, AccountPool.ts, apiFixtures.ts |
| `os` | `homedir()` to expand `~` in `CONFIG_PATH` | env.config.ts |
| `crypto` | `randomBytes`, `randomUUID`, RSA, AES, signing | dataGenerator.ts, CardEncryption.ts, TokenizationCrypto.ts, JwtGeneratorService.ts |
| `child_process` | `execFileSync` to launch the allure CLI | scripts/open-archived-report.js |
| `process` | `env`, `pid`, `kill(pid, 0)`, `exit`, `argv` | many |
| `Buffer` | binary data for crypto (base64/hex) | crypto utils |
| global `fetch` | webhook.site inbox | CallbackInbox.ts |

---

## Lesson 8.2 — What is npm? Packages, dependencies, lock files

- **npm** = Node Package Manager: it downloads libraries ("packages") from the npm registry into `node_modules/`.
- **dependencies** = needed to run. **devDependencies** = needed to develop/test. (For a test-only repo the distinction is mostly a convention.)
- **package-lock.json** records the **exact** version of every package (including sub-dependencies), so every machine installs identical code.
- **Semantic versioning:** `^1.59.1` means "≥1.59.1 and <2.0.0" (minor/patch updates allowed).

| Command | Effect |
|---|---|
| `npm ci` | clean install **exactly** from the lock file (use in CI and on first clone) |
| `npm install` | install, and update the lock file if needed |
| `npm install -D zod` | add a dev dependency |
| `npm outdated` | list available updates |
| `npm update` | update within the `^` ranges |
| `npm run <script>` | run a script from package.json |
| `npx <bin>` | run a binary from `node_modules/.bin` (e.g. `npx playwright test`) |

---

## Lesson 8.3 — `package.json`, line by line

File: [package.json](../../package.json)

```jsonc
{
  "name": "customer-backend-apis",                 // package name
  "version": "1.0.0",
  "description": "Playwright API test suite for customer backend",
  "main": "index.js",                              // unused (not a library), npm default
  "scripts": {
    "clean:results": "rm -rf reports/allure-results",          // delete old raw Allure results
    "test": "npm run clean:results && playwright test",          // run ALL tests
    "test:sanity": "npm run clean:results && playwright test --grep @sanity",
    "test:smoke": "npm run clean:results && playwright test --grep @smoke",
    "test:regression": "npm run clean:results && playwright test --grep @regression",
    "allure:generate": "rm -rf reports/allure-report && allure generate reports/allure-results && node scripts/archive-report.js",
                                                   // build HTML from raw results, then archive a timestamped copy
    "allure:open": "allure open reports/archive",  // serve the archive (lands on the latest)
    "allure:archive:open": "node scripts/open-archived-report.js",   // list/open an older report
    "allure:serve": "npm run allure:generate && allure open reports/archive"
  },
  "repository": { "type": "git", "url": "https://git.example.com/qa-team/customer-backend-apis.git" },
  "keywords": [], "author": "", "license": "ISC",
  "type": "commonjs",                              // .js files use require() by default
  "devDependencies": {
    "@playwright/test": "^1.59.1",                 // runner + HTTP + browser
    "@types/node": "^25.6.2",                      // TS types for fs/crypto/process
    "allure": "^3.12.0",                           // Allure 3 CLI (pure JS, no Java)
    "allure-playwright": "^3.10.0"                 // reporter plugin + allure-js-commons (step, labels)
  },
  "dependencies": {
    "dotenv": "^17.4.2"                            // loads .env into process.env
  }
}
```
Notes:
- `&&` runs the next command only if the previous one succeeded.
- `rm -rf` is a Unix command. On Windows use Git Bash/WSL. 💡 A cross-platform alternative would be `node -e "require('fs').rmSync(...)"`.
- `allure-js-commons` (imported in BaseApiClient/apiFixtures for `step`, `parentSuite`, …) arrives **transitively** with `allure-playwright`. 💡 Listing it explicitly would be more robust.
- `--` passes arguments through npm: `npm run test:smoke -- --workers=2`.

### 💡 Recommended additions (not present)
```jsonc
"typescript": "^5",                     // devDependency
"scripts": {
  "typecheck": "tsc --noEmit",          // catch type errors that Playwright ignores
  "test:negative": "playwright test --grep @negative",
  "report": "playwright show-report reports/html-report"
}
```

---

## Lesson 8.4 — Environment variables and `.env`

An **environment variable** is a named value given to a process by its environment: `VERBOSE=true npx playwright test`. Node reads it as `process.env.VERBOSE` (always a **string** or `undefined`).

A **`.env` file** stores them for local use:
```dotenv
# .env  (git-ignored — never commit)
TEST_ENV=staging
CONFIG_PATH=~/secrets/customer-backend/staging.json
VERBOSE=false
API_CALL_DELAY_MS=200
DELETE_LOCK_USERS=true
```
`dotenv.config()` (first line of env.config.ts) loads it. In the test run output you will see `injected env (0) from .env`, which means dotenv ran and found no variables (no `.env` present).

`.gitignore` excludes `.env` and `.env.*`. ✅ Good. However, see the security note in 8.6.

---

## Lesson 8.5 — `global-setup.ts`, line by line

File: [global-setup.ts](../../global-setup.ts). It has **two jobs**: (1) export small "resolver" functions that pick a value from an env var or a local default, and (2) the default export that Playwright runs once before all tests.

```ts
import { rmSync } from 'fs';
import { sweepExpiredLocks } from './src/utils/AccountPool';

const HEADLESS_LOCAL = true;                         // local default: no browser window
export function resolveHeadless(): boolean {
  return process.env.CI ? true : HEADLESS_LOCAL;     // CI (GitLab sets CI=true) → always headless
}

const VERBOSE_LOCAL = false;
export function resolveVerbose(): boolean {          // env var wins; otherwise the local default
  return process.env.VERBOSE !== undefined ? process.env.VERBOSE === 'true' : VERBOSE_LOCAL;
}

const API_CALL_DELAY_MS_LOCAL = 200;
export function resolveApiCallDelayMs(): number {
  return process.env.API_CALL_DELAY_MS !== undefined
    ? Number(process.env.API_CALL_DELAY_MS)
    : API_CALL_DELAY_MS_LOCAL;
}

const DELETE_LOCK_USERS_LOCAL = true;
export function resolveDeleteLockUsers(): boolean { /* same pattern */ }

export default function globalSetup() {
  rmSync('reports/allure-results', { recursive: true, force: true });  // fresh results even without `npm test`
  if (resolveDeleteLockUsers()) {
    sweepExpiredLocks();       // remove lock files left by crashed runs / previous rate limits
  }
}
```
> ℹ️ The comments say "CI always verbose / 0 ms delay", but the code only forces **headless** for CI. Verbose and delay follow the env vars or the local defaults, and `.gitlab-ci.yml` sets neither. So CI actually runs with `VERBOSE=false` and a 200 ms delay. Trust the code over the comment.

**Who imports it:** `playwright.config.ts` (`resolveHeadless`) and `env.config.ts` (`resolveVerbose`, `resolveApiCallDelayMs`).

---

## Lesson 8.6 — `env.config.ts`, line by line

File: [src/config/env.config.ts](../../src/config/env.config.ts)

```ts
dotenv.config();                                        // 1. load .env into process.env
let config: any;
const env = process.env.TEST_ENV || 'staging';          // 2. which environment
const localPath = path.resolve(__dirname, 'environments', `${env}.json`);

const rawConfigPath = process.env.CONFIG_PATH;          // 3. optional external file
const configPath = rawConfigPath?.startsWith('~')       //    expand ~ (shells do it, Node doesn't)
    ? path.join(require('os').homedir(), rawConfigPath.slice(1))
    : rawConfigPath ? path.resolve(rawConfigPath) : undefined;

if (configPath && fs.existsSync(configPath)) {
    config = JSON.parse(fs.readFileSync(configPath, 'utf-8'));       // 4a. external wins
} else {
    if (configPath) console.warn(`CONFIG_PATH "${rawConfigPath}" not found, falling back ...`);
    config = JSON.parse(fs.readFileSync(localPath, 'utf-8'));        // 4b. repo file
}

export const ENV = {                                    // 5. one typed-ish object for everyone
    baseURL: config.baseURL as string,
    timeout: config.timeout as number,
    apiCallDelayMs: resolveApiCallDelayMs(),
    appAgent: config.app_agent as string,
    verbose: resolveVerbose(),
    paywebBaseURL: config.web?.web_url as string,       // admin API host + keys
    paywebAuthKey: config.web?.authKey as string,
    paywebAuthSecret: config.web?.authSecret as string,
    paywebEndpoints: config.web?.endpoints,
    waveBaseURL: config.wave?.wave_url as string,       // top-up package catalogue host + keys
    waveAuthKey: config.wave?.authKey as string,
    waveAuthSecret: config.wave?.authSecret as string,
    waveEndpoints: config.wave?.endpoints,
    endpoints: config.endpoint ?? config.endpoints,     // accepts either key name
    authPublicKey: config.keys?.auth?.public as string, // biometric RSA key pair
    authPrivateKey: config.keys?.auth?.private as string,
};
```
### Structure of `staging.json` (values not shown)
```
baseURL, timeout, app_agent
web   { web_url, authKey, authSecret, endpoints{ limitProfileMapping, limit, consumedLimit, rulesFinder,
        fundTransfer, findCustomerDetails, changeCustomerStatus, refundTransaction, merchant } }
wave  { wave_url, authKey, authSecret, endpoints{ packages } }
endpoints { addMoney{…, fundSource{versions,resource}}, auth{…}, member{…},
            payment{ makePayment{versions,…}, requestPayment{versions,…}, autoPayment{…, preauth{versions,…}} },
            sendMoney{…}, topUp{…}, transactions{history, detail}, withdraw_money{…} }
keys  { auth { public, private } }
```

### 🔐 Security note (important)
`staging.json`, `test-data/users.json` and `test-data/merchant.json` are **committed** and contain API secrets, private keys and PINs (staging only, but still sensitive). `.gitignore` even has the lines to ignore them **commented out**. The `CONFIG_PATH` mechanism already exists to keep secrets outside the repo.
💡 Recommended: move secrets to CI/CD variables or an external file, commit a `staging.example.json` with placeholders, and rotate the exposed keys. **Never copy these values into documentation, tickets or chat.**

### How to modify safely
- New endpoint: add the path to the JSON under `endpoints.<domain>`, expose it in [endpoints.ts](../../src/config/endpoints.ts), then use it in a service.
- New environment: copy the JSON to `environments/qa.json`, then run `TEST_ENV=qa npx playwright test`.
- Don't rename JSON keys without updating `ENV`/`ENDPOINTS`. Missing keys become `undefined` silently (`config: any`).

---

## Lesson 8.7 — How TypeScript is executed

```mermaid
flowchart LR
    A[npx playwright test] --> B[Load playwright.config.ts<br/>via Playwright's TS loader]
    B --> C[global-setup.ts]
    B --> D[Workers load *.spec.ts]
    D --> E[Transform: strip types,<br/>resolve tsconfig paths,<br/>import JSON]
    E --> F[Node executes JS]
```
- There is **no `tsc` build**, **no `dist/`**, and **no `ts-node`**.
- The two `scripts/*.js` files are plain CommonJS and run with `node`.
- Node version: CI uses the `node:22` Docker image. Locally any modern LTS works.

### ✍️ Exercise
Make the suite run against a copy of the config stored in your home folder, with verbose logs and no delay, for one test.

<details><summary>Solution</summary>

```bash
CONFIG_PATH=~/configs/staging.json VERBOSE=true API_CALL_DELAY_MS=0 \
  npx playwright test tests/topUp/topUp.spec.ts -g "operator status"
```
If the path is wrong, you'll see the `console.warn` fallback message and the repo's staging.json is used.
</details>

### ❓ Knowledge check
1. `npm ci` vs `npm install`?
2. Where is `VERBOSE` turned into a boolean?
3. What does `^1.59.1` allow?

<details><summary>Answers</summary>

1. `ci` installs exactly from the lock file (and deletes `node_modules` first). `install` may update the lock file.
2. `resolveVerbose()` in global-setup.ts (`=== 'true'`).
3. Any 1.x version ≥ 1.59.1.
</details>

➡️ **Next:** [Module 09 — Git & GitHub/GitLab](09-git-and-github.md)
