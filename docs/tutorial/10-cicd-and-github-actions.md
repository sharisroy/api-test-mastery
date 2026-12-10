# Module 10 — CI/CD: GitLab CI (implemented) and GitHub Actions (supplementary)

> **Previous:** [Module 09](09-git-and-github.md) · **Next:** [Module 11 — Real Project Walkthrough](11-real-project-walkthrough.md)
>
> ⚠️ **Verified:** this repository has **no `.github/workflows/`**, so **GitHub Actions is not used**. CI runs on **GitLab CI** via [.gitlab-ci.yml](../../.gitlab-ci.yml). This module teaches the real GitLab pipeline line by line, then shows the **equivalent** GitHub Actions workflow as extra knowledge.

---

## Lesson 10.1 — What is CI/CD?

| Term | Meaning | For a test repo |
|---|---|---|
| **Continuous Integration (CI)** | every change is automatically built and tested | run the suite when code changes |
| **Continuous Delivery** | every passing change is *ready* to release (one click) | publish reports, tag versions |
| **Continuous Deployment** | every passing change is released automatically | n/a (we don't deploy an app) |

A **pipeline** is the automated sequence: *trigger → install → test → report*. It is defined in **YAML**.

---

## Lesson 10.2 — YAML in 5 minutes

```yaml
key: value              # a mapping
number: 20
text: "@sanity"         # quote strings that start with special characters like @
list:
  - item one            # a list (sequence)
  - item two
nested:
  child: value          # indentation = nesting (spaces only, NO tabs)
empty_key:              # a key with no value = null
# comment
```
⚠️ Most CI failures for beginners are **indentation** mistakes.

---

## Lesson 10.3 — `.gitlab-ci.yml`, line by line

```yaml
stages:                       # ordered phases of the pipeline
  - test                      # only one stage

variables:                    # pipeline-wide environment variables
  TEST_TAG: "@sanity"         # default tag filter (override when running the pipeline)
  WORKERS: 20                 # default parallel workers

run-tests:                    # a JOB (any name)
  stage: test                 # belongs to the "test" stage
  image: node:22              # Docker image the job runs in (Debian + Node 22)
  rules:
    - when: manual            # the job never starts by itself: someone clicks ▶ Run
  cache:                      # reuse files between pipelines
    key:
      files:
        - package-lock.json   # cache is invalidated when the lock file changes
    paths:
      - .npm/                 # npm's download cache (not node_modules)
  before_script:              # empty (null), nothing runs here
  script:                     # the main commands; any non-zero exit code fails the job
    - echo "<internal-ip> api-stage.example.com" >> /etc/hosts   # force DNS for the private staging host
    - cat /etc/hosts | grep api-stage                               # print it for debugging
    - npm ci --cache .npm --prefer-offline                          # exact install using the cache
    - nslookup api-stage.example.com || true                      # DNS debug; `|| true` = never fail here
    - npx playwright test --grep "$TEST_TAG" --workers="$WORKERS"   # RUN THE TESTS
  after_script:               # always runs after script (even on failure), in a fresh shell
    - npm run allure:generate || true                               # build the Allure HTML; never fail the job
  artifacts:                  # files saved and downloadable from the job page
    when: always              # keep them on success AND failure
    expire_in: 1 week
    paths:
      - reports/allure-report/
      - reports/html-report/
```
*(The real file contains an internal IP address. It is masked here as `<internal-ip>`.)*

### Things worth noticing
- **Trigger:** `when: manual` only. No automatic run on push or merge request. 💡 Consider a scheduled nightly regression plus an automatic smoke job on merge requests.
- **Browsers:** `npx playwright install chrome` is **not** run. The `node:22` image has no Chrome, so the browser tests (`page` fixture: Add Money, Request Payment WEB) will fail in CI unless the image has Chrome. They are **not tagged `@sanity`**, so the default sanity run avoids them. 💡 Use the `mcr.microsoft.com/playwright:v1.59.1-jammy` image (and install the chrome channel) or switch the config to bundled Chromium for CI.
- **`CI` variable:** GitLab sets `CI=true` automatically, so `resolveHeadless()` returns `true`.
- **Workers 20** means up to 20 parallel logins, so the 60-account pool matters here.
- **Secrets:** none are injected from GitLab variables, because the config is committed (see Module 08). 💡 Store a config file as a GitLab **File variable** and set `CONFIG_PATH: $STAGING_CONFIG`.
- **Report archive:** `reports/archive/` is produced by `allure:generate` but **not** listed in `artifacts`, so only the latest report is kept per job.

### How to run a custom pipeline
GitLab → **Build → Pipelines → Run pipeline** → add variables, for example `TEST_TAG=@regression` and `WORKERS=8` → **Run** → click ▶ on `run-tests`.

---

## Lesson 10.4 — From `git push` to test results

```mermaid
sequenceDiagram
    participant Dev as You
    participant GL as GitLab
    participant R as GitLab Runner (Docker node:22)
    participant API as Staging API
    Dev->>GL: git push (branch / MR)
    GL->>GL: pipeline created, run-tests waits (manual)
    Dev->>GL: Run pipeline (TEST_TAG, WORKERS) → ▶ run-tests
    GL->>R: start job container
    R->>R: hosts entry, npm ci (with .npm cache)
    R->>R: playwright test: globalSetup → 20 workers → pooled logins
    R->>API: HTTPS requests
    API-->>R: responses
    R->>R: after_script: allure generate + archive
    R->>GL: upload artifacts (allure-report, html-report), job ✅/❌
    Dev->>GL: Job page → Browse/Download artifacts → open index.html
```

---

## Lesson 10.5 — Core CI concepts mapped to this pipeline

| Concept | GitLab keyword | In this repo |
|---|---|---|
| Events / triggers | `rules`, `only/except`, schedules | manual only |
| Jobs | top-level job name | `run-tests` |
| Steps | lines of `script` | 5 commands |
| Runner | the machine/container running the job | Docker `node:22` |
| Env variables | `variables:` | `TEST_TAG`, `WORKERS` |
| Secrets | masked/protected CI/CD variables | 💡 not used |
| Dependency install | `npm ci` + `cache` | ✅ |
| Parallel jobs | `parallel: N` + `--shard` | 💡 one job, parallel workers inside |
| Test reports | `artifacts`, `artifacts:reports:junit` | HTML + Allure as artifacts; 💡 JUnit for the MR widget |
| Failure handling | job exit code, `allow_failure`, `retry` | Playwright `retries: 1`; `|| true` on reporting |
| Notifications | GitLab email/Slack integration | default GitLab notifications only |

### 💡 Example improvements (not in the repo)
```yaml
run-smoke-on-mr:
  stage: test
  image: mcr.microsoft.com/playwright:v1.59.1-jammy
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  script:
    - npm ci
    - npx playwright test --grep @smoke --reporter=line,junit
  variables:
    PLAYWRIGHT_JUNIT_OUTPUT_NAME: junit.xml
  artifacts:
    when: always
    reports:
      junit: junit.xml           # shows failed tests in the MR widget

regression-sharded:
  parallel: 4                    # 4 jobs at once
  script:
    - npx playwright test --grep @regression --shard=$CI_NODE_INDEX/$CI_NODE_TOTAL
```

---

## Lesson 10.6 — Debugging a failed pipeline

| Symptom in the job log | Meaning | Fix |
|---|---|---|
| Many tests **skipped** "Connection timeout" | staging unreachable from the runner | check the hosts IP, runner network |
| `ENOTFOUND api-stage...` | DNS | the hosts line / network |
| `Chromium distribution 'chrome' is not found` | browser test in an image without Chrome | the Playwright image / tag filter |
| `AccountPool: every account is either in use or rate-limited` | too many workers vs pool / 429s | lower `WORKERS`, add accounts |
| Category "Rate limited (429)" large in Allure | backend throttling | lower workers, raise `API_CALL_DELAY_MS` |
| YAML error before the job starts | syntax | GitLab **CI Lint** tool |

Always download the **html-report** artifact first. Every request/response is attached to each test.

---

## Lesson 10.7 — GitHub Actions equivalent (supplementary, NOT in this repo)

If the project ever moves to GitHub, this workflow reproduces the GitLab job:
```yaml
# .github/workflows/api-tests.yml  (example only)
name: API tests
on:
  workflow_dispatch:                  # manual button, same as GitLab when: manual
    inputs:
      tag:     { description: 'grep tag', default: '@sanity' }
      workers: { description: 'workers',  default: '20' }
jobs:
  run-tests:
    runs-on: ubuntu-latest            # the runner
    steps:
      - uses: actions/checkout@v4                         # get the code
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }            # Node + npm cache
      - run: npm ci
      - run: npx playwright install --with-deps chrome
      - run: echo "${{ secrets.STAGING_HOSTS_LINE }}" | sudo tee -a /etc/hosts
      - run: npx playwright test --grep "${{ inputs.tag }}" --workers=${{ inputs.workers }}
        env:
          CONFIG_PATH: ${{ runner.temp }}/staging.json    # written from a secret in an earlier step
      - if: always()
        run: npm run allure:generate || true
      - if: always()
        uses: actions/upload-artifact@v4
        with:
          name: reports
          path: |
            reports/allure-report/
            reports/html-report/
          retention-days: 7
```
| GitLab | GitHub Actions |
|---|---|
| `stages` / job | `jobs` |
| `image:` | `runs-on:` (+ optional `container:`) |
| `script:` lines | `steps:` with `run:` |
| `rules: when: manual` | `on: workflow_dispatch` |
| `variables:` | `env:` / `inputs` |
| CI/CD variables (masked) | `secrets.*` |
| `cache:` | `actions/cache` or `setup-node` `cache:` |
| `artifacts:` | `actions/upload-artifact` |
| `after_script` | a step with `if: always()` |

### ✍️ Exercise
Change the GitLab pipeline (in a branch!) so that it runs automatically every night at 01:00 with `@regression`.

<details><summary>Solution</summary>

1. GitLab → **Build → Pipeline schedules → New schedule**: cron `0 1 * * *`, variable `TEST_TAG=@regression`.
2. Let scheduled pipelines run the job automatically:
```yaml
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"
      when: always
    - when: manual
```
</details>

### ❓ Knowledge check
1. Why does `after_script` use `|| true`?
2. Why are artifacts `when: always`?
3. What is the GitHub Actions equivalent of `when: manual`?

<details><summary>Answers</summary>

1. So a report-generation problem never hides or changes the test result.
2. Reports matter most when tests fail.
3. `on: workflow_dispatch`.
</details>

➡️ **Next:** [Module 11 — Real Project Walkthrough](11-real-project-walkthrough.md)
