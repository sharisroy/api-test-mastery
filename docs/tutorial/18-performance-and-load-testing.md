# Module 18 — Performance & Load Testing

> **Previous:** [Module 17 — API Security Testing](17-api-security-testing.md) · **Next:** [Module 19 — Practice Workbook & Interview Prep](19-practice-workbook-and-interview-prep.md)
>
> Level: **Advanced** · Legend: **✅ Implemented** · **🟡 Partial** · **💡 Recommended (not in the repo)**

[Module 07.15](07-advanced-api-automation.md#715-performance-testing-) said functional suites are the wrong tool for load. This module explains the right tools: the vocabulary, how to measure latency inside the existing suite, and how to write a real load test with **k6**.

> ⚖️ Load tests can slow down or break a shared staging environment for everyone. Always agree on a time window and target numbers with the backend team before running one.

| # | Lesson | Status |
|---|---|---|
| 18.1 | Performance vocabulary | — |
| 18.2 | Types of performance test | — |
| 18.3 | Measuring latency inside the functional suite | 💡 |
| 18.4 | Your first k6 script | 💡 |
| 18.5 | Load profiles, thresholds and checks | 💡 |
| 18.6 | Realistic scenarios: auth, data and think time | 💡 |
| 18.7 | Reading the results | — |
| 18.8 | Performance tests in CI | 💡 |

---

## Lesson 18.1 — Vocabulary

| Term | Meaning |
|---|---|
| **Latency / response time** | time from sending a request to receiving the response |
| **Throughput** | requests handled per second (RPS) |
| **Virtual user (VU)** | a simulated client running a script in a loop |
| **Percentile (p95)** | 95% of requests were faster than this value |
| **Error rate** | share of failed requests |
| **Think time** | pause between a real user's actions |
| **SLO** | the target, e.g. "p95 < 800 ms and errors < 1%" |

### ⚠️ Why not the average?
Ten requests: nine take 100 ms, one takes 5 s. The average is 590 ms, which describes none of them. p95 and p99 show what your slowest users actually experience.

---

## Lesson 18.2 — Types of performance test

| Type | Question | Shape |
|---|---|---|
| **Smoke** | does the script work at all? | 1–2 VUs, 1 minute |
| **Load** | does it meet the SLO at normal traffic? | ramp to expected VUs, hold |
| **Stress** | where does it break? | keep ramping until errors climb |
| **Spike** | can it survive a sudden burst (salary day)? | jump from low to very high instantly |
| **Soak / endurance** | does it degrade over hours (memory leaks)? | moderate load for hours |

---

## Lesson 18.3 — Latency inside the functional suite 💡
A cheap first step. It won't tell you about load, but it does catch an endpoint that suddenly takes 4 s.

### Option A: a guard in one test
```ts
const t0 = performance.now();
const res = await memberService.findReceiver(recipientUser.mobile);
const ms = performance.now() - t0;
expect(res.status).toBe(200);
expect(ms, `findReceiver took ${ms.toFixed(0)}ms`).toBeLessThan(1500);   // generous on purpose
```
### Option B: record every call in `BaseApiClient` (no failures)
[Module 11.1](11-real-project-walkthrough.md#111-srccorebaseapiclientts) shows where to measure inside `perform()`. Attach the timing as an annotation so it appears in reports:
```ts
test.info().annotations.push({ type: 'latency', description: `${method} ${path} ${ms}ms` });
```
### ⚠️ Common mistakes
- Tight limits (`< 200 ms`) on a shared staging server → flaky tests. Use limits about 3× the normal value.
- Forgetting `API_CALL_DELAY_MS`. It runs in `beforeRequest()` **before** the call; start the timer after it.

---

## Lesson 18.4 — Your first k6 script 💡
**k6** runs load-test scripts written in JavaScript. It is a separate binary (not an npm package), so it lives in its own folder.
```bash
brew install k6          # macOS; see k6 docs for Linux/Windows
```
```js
// perf/smoke.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = { vus: 2, duration: '1m' };

const BASE = __ENV.BASE_URL;                 // pass with: k6 run -e BASE_URL=https://... perf/smoke.js

export default function () {
  const res = http.get(`${BASE}/health`);
  check(res, {
    'status is 200': r => r.status === 200,
    'under 500ms':   r => r.timings.duration < 500,
  });
  sleep(1);                                  // think time
}
```
```bash
k6 run -e BASE_URL=https://staging.example perf/smoke.js
```
### 🔍 Line by line
- `export const options`: how many VUs, for how long.
- `export default function`: what **one** VU does in **one** iteration; k6 repeats it.
- `check` records pass/fail **without stopping** the test (unlike `expect`).
- `__ENV` reads `-e` variables, the k6 version of `process.env`.

⚠️ k6 is **not Node.js**. `fs`, `require` and npm packages don't work inside k6 scripts. Use k6's own modules (`k6/http`, `k6/crypto`, `k6/data`).

---

## Lesson 18.5 — Load profiles, thresholds and checks 💡
```js
export const options = {
  stages: [
    { duration: '2m', target: 20 },    // ramp up to 20 VUs
    { duration: '5m', target: 20 },    // hold
    { duration: '1m', target: 0 },     // ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<800', 'p(99)<1500'],   // SLO on latency
    http_req_failed:   ['rate<0.01'],                 // < 1% errors
    checks:            ['rate>0.99'],
  },
};
```
**Thresholds** turn the run into pass/fail: k6 exits non-zero when one is broken, which is what CI needs.

Tag requests to get per-endpoint numbers:
```js
http.get(`${BASE}/api/v1/balance`, { headers, tags: { name: 'balance' } });
// thresholds: { 'http_req_duration{name:balance}': ['p(95)<300'] }
```

---

## Lesson 18.6 — Realistic scenarios 💡
### Log in once per VU, not per iteration
```js
export function setup() {           // runs once, before all VUs
  return { tokens: loginMany(20) }; // e.g. 20 test accounts → 20 tokens
}
export default function (data) {
  const token = data.tokens[(__VU - 1) % data.tokens.length];   // __VU = 1-based VU number
  http.get(`${BASE}/api/v1/balance`, { headers: { Authorization: `Bearer ${token}` } });
}
```
This is the same reason the functional suite uses worker-scoped login and an account pool: the login rate limit (`WTMR429`). Ask the backend team for dedicated load-test accounts, or a relaxed limit in the test window.

### Test data
- Use `SharedArray` from `k6/data` to load a CSV/JSON of accounts once and share it across VUs.
- Avoid the backend's "same amount within 5 min" duplicate check by randomising amounts, as `randomAmount()` does in the suite.

### Read-heavy vs write-heavy
Start with **read** endpoints (balance, history, find receiver). Money-moving endpoints need OTP handling, and they drain test balances. Agree on them separately.

---

## Lesson 18.7 — Reading the results
k6 prints a summary like:
```
http_req_duration..: avg=212ms  p(90)=380ms  p(95)=455ms  p(99)=1.2s  max=3.4s
http_req_failed....: 0.42%  ✓ 21  ✗ 4979
✓ checks...........: 99.58%
```
How to interpret it:
1. **Thresholds first.** Did it pass the SLO?
2. **p99 vs p95.** A big gap means occasional very slow requests (GC pauses, cold caches, a slow downstream bank).
3. **Errors over time.** Errors that start only at high VU counts mean you've found the capacity limit.
4. **Load generator health.** If your own machine is at 100% CPU, the numbers describe your laptop, not the server.

---

## Lesson 18.8 — Performance tests in CI 💡
- Run a **smoke** perf test (1–2 VUs, 1 minute) on demand or nightly, never on every commit.
- Run full load tests manually, in an agreed window.
- Store k6's JSON summary (`k6 run --summary-export=perf/summary.json ...`) as a CI artifact and compare runs over time.

```yaml
perf-smoke:
  stage: test
  image: grafana/k6:latest      # pin a specific version in real use
  when: manual
  script:
    - k6 run -e BASE_URL=$BASE_URL perf/smoke.js --summary-export=summary.json
  artifacts:
    paths: [summary.json]
```

---

### ✍️ Exercise
Write a k6 script that ramps to 10 VUs over 1 minute, holds for 2 minutes, calls `GET /api/v1/balance` with a token from `-e TOKEN=...`, and fails if p95 > 600 ms or errors > 1%.

<details><summary>Solution</summary>

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [{ duration: '1m', target: 10 }, { duration: '2m', target: 10 }, { duration: '30s', target: 0 }],
  thresholds: { http_req_duration: ['p(95)<600'], http_req_failed: ['rate<0.01'] },
};

export default function () {
  const res = http.get(`${__ENV.BASE_URL}/api/v1/balance`, {
    headers: { Authorization: `Bearer ${__ENV.TOKEN}` }, tags: { name: 'balance' },
  });
  check(res, { '200': r => r.status === 200 });
  sleep(1);
}
```
Check the real balance path in [endpoints.ts](../../src/config/endpoints.ts), and the required headers (`X-Device-Id`, `App-Agent`) in [04.4](04-api-testing-fundamentals.md#lesson-44--headers).
</details>

### ❓ Knowledge check
1. Why use p95 instead of the average?
2. What is the difference between a `check` and a `threshold` in k6?
3. Why log in once per VU in `setup()`?

<details><summary>Answers</summary>

1. The average hides slow outliers. p95 describes what most users experience at worst.
2. A check records pass/fail per request; a threshold decides whether the whole run passes.
3. To avoid the login rate limit and to measure the endpoints under test, not login.
</details>

### 📌 Summary
- Latency guards in functional tests catch obvious regressions cheaply.
- Real load testing needs a dedicated tool (k6), SLOs as thresholds, and an agreed window.
- Read percentiles and error trends, and check your load generator too.

➡️ **Next:** [Module 19 — Practice Workbook & Interview Prep](19-practice-workbook-and-interview-prep.md)
