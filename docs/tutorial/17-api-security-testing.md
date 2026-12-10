# Module 17 — API Security Testing (OWASP API Top 10)

> **Previous:** [Module 16 — Beyond REST](16-beyond-rest-graphql-websockets-webhooks.md) · **Next:** [Module 18 — Performance & Load Testing](18-performance-and-load-testing.md)
>
> Level: **Advanced** · Legend: **✅ Implemented** · **🟡 Partial** · **💡 Recommended (not in the repo)**

[Module 07.16](07-advanced-api-automation.md#716-security-testing-) listed the security checks this suite already has and a few ideas. This module turns those ideas into a method, organised around the **OWASP API Security Top 10 (2023)**, and shows how to write each kind of check as an ordinary Playwright test.

> ⚖️ **Rules of engagement.** Only run security tests against environments you are **authorised** to test (here: staging, with the backend team's agreement). Never against production, other companies' APIs, or real customer accounts. Agree on load-heavy or destructive checks before running them.

| # | Lesson | Status |
|---|---|---|
| 17.1 | Security testing mindset | — |
| 17.2 | API1: Broken Object Level Authorization (BOLA / IDOR) | 💡 |
| 17.3 | API2: Broken Authentication | ✅ partly |
| 17.4 | API3: Broken Object Property Level Authorization | 💡 |
| 17.5 | API4: Unrestricted Resource Consumption | 🟡 rate limits |
| 17.6 | API5: Broken Function Level Authorization | 💡 |
| 17.7 | API6–API10 in brief | 💡 |
| 17.8 | Input handling: injection, oversize and malformed payloads | 💡 |
| 17.9 | Organising security tests in this repo | 💡 |

---

## Lesson 17.1 — Security testing mindset

### 🎯 Objectives
- Switch from "does it work?" to "how could someone misuse it?"

Functional tests ask: *does a valid user get the right answer?* Security tests ask:
- Can a user reach **someone else's** data?
- Can a user do something their **role** shouldn't allow?
- Can a user **skip a step** (PIN, OTP) in a flow?
- Can a user **change a field** they should only be able to read?
- Can a user **overload** the system?

In a payment backend like this one, each "yes" is a serious incident.

---

## Lesson 17.2 — API1: BOLA / IDOR 💡 ⭐
**Broken Object Level Authorization**: the API checks *that* you are logged in, but not *whether this object is yours*. It is the #1 API vulnerability.

### 🧪 Test pattern: two users
```ts
test('user B cannot read user A\'s invoice', { tag: ['@regression', '@negative', '@security'] },
  async ({ sendMoneyService, recipientUser, playwright }) => {
    // 1. User A (the worker's logged-in user) creates an invoice
    const invoice = await sendMoneyService.createInvoice({ /* receiver, amount... */ });
    const invoiceId = invoice.body.data.invoice_id;

    // 2. Log in as user B (a different account) and request A's invoice detail
    const asB = /* a service built with user B's token, e.g. via AuthFlow */;
    const res = await asB.getInvoiceDetail(invoiceId);

    // 3. Expect a refusal, NOT the data
    expect([403, 404]).toContain(res.status);
    expect(JSON.stringify(res.body)).not.toContain(String(invoice.body.data.amount));
});
```
⚠️ The method and field names above are placeholders. Check the real ones in [Module 11](11-real-project-walkthrough.md) and use the account pool for user B, so parallel workers don't collide.

### Where to look for BOLA
Every endpoint with an ID in the path or body: invoice detail, transaction detail, `unauthorizeTrustedMerchant/{id}`, beneficiaries, saved cards/tokens.

---

## Lesson 17.3 — API2: Broken Authentication ✅ partly
✅ **Already covered:** missing/invalid tokens (`WATR401`, `WTU401`), wrong PIN/OTP, PIN lock, OTP retry and resend limits, expired/invalid challenge tokens.

💡 **Add:**
| Check | How |
|---|---|
| Tampered JWT | change one character of the signature part and call any authenticated endpoint → 401 |
| `alg: none` JWT | rebuild the token with header `{"alg":"none"}` and no signature → 401 |
| Token after logout | log out, reuse the old access token → 401 |
| Refresh token used as access token | send the refresh token in `Authorization` → 401 |
| OTP reuse | verify the same OTP twice → the second fails |
| Challenge token from another flow | use a send-money challenge token on top-up verify → rejected |

```ts
const tamper = (jwt: string) => { const [h, p, s] = jwt.split('.'); return `${h}.${p}.${s.slice(0, -1)}${s.endsWith('A') ? 'B' : 'A'}`; };
```

---

## Lesson 17.4 — API3: Broken Object Property Level Authorization 💡
Two sides:
- **Excessive data exposure:** the response includes fields the user shouldn't see (another user's full mobile number, internal flags, PIN hashes).
- **Mass assignment:** the API accepts fields the user shouldn't be able to set.

```ts
// Mass assignment probe: add fields a customer must not control
const res = await sendMoneyService.createInvoice({
  ...validBody,
  fee: 0,                 // try to waive the fee
  status: 'completed',    // try to skip confirmation
  is_verified: true,
});
// Then verify on the real invoice that fee and status were NOT taken from the request.
```
Strict schemas from [Module 14](14-schema-and-contract-testing.md) catch new, unexpected response fields early. That is often how data exposure is discovered.

---

## Lesson 17.5 — API4: Unrestricted Resource Consumption 🟡
✅ The backend rate-limits login (`WTMR429`), and the account pool exists because of it ([07.6](07-advanced-api-automation.md#76-token-management--the-account-pool--)).

💡 Further checks (agree with the team first; they add load):
- Pagination limits: `?per_page=100000` should be capped.
- Payload size: a 10 MB `note` should be rejected with 413 or 422, not stored.
- OTP resend flood: the resend limit is enforced per user **and** per device.

---

## Lesson 17.6 — API5: Broken Function Level Authorization 💡
Can a **customer** token call an **admin** or **merchant** endpoint?
The project has three identities: customer (`Bearer`), merchant (`Application-Key/Secret`) and admin (`auth_key/auth_secret`, see [04.4](04-api-testing-fundamentals.md#lesson-44--headers)).

```ts
const roleMatrix = [
  { endpoint: 'admin: block user',       as: 'customer', expect: [401, 403] },
  { endpoint: 'merchant: refund',        as: 'customer', expect: [401, 403] },
  { endpoint: 'customer: send money',    as: 'merchant', expect: [401, 403] },
];
for (const row of roleMatrix) {
  test(`${row.as} cannot call ${row.endpoint}`, { tag: ['@security', '@negative'] }, async () => { /* ... */ });
}
```
A table like this makes gaps visible: every endpoint × every role.

---

## Lesson 17.7 — API6–API10 in brief 💡
| OWASP item | Meaning | Test idea for a payment API |
|---|---|---|
| **API6** Unrestricted access to sensitive business flows | automating a flow in a harmful way | 50 tiny transfers in a minute to dodge limits; cashback farming |
| **API7** Server-Side Request Forgery | the server fetches a URL you supply | a `callback_url` pointing at `http://169.254.169.254/` or `http://localhost` must be refused |
| **API8** Security misconfiguration | unsafe defaults | stack traces in 500 responses, `Access-Control-Allow-Origin: *`, plain HTTP accepted |
| **API9** Improper inventory management | forgotten old versions | does `/api/v1/...` still work after `/v2` replaced it, and with weaker checks? |
| **API10** Unsafe consumption of APIs | trusting a third party blindly | a bank or MFS response with unexpected fields handled safely |

```ts
test('500 responses do not leak stack traces', async ({ request }) => {
  const res = await request.post('/api/v1/some-endpoint', { data: '{"broken json' , headers: { 'Content-Type': 'application/json' } });
  const text = await res.text();
  expect(text).not.toMatch(/at \w+ \(.*:\d+:\d+\)|Traceback|SQLSTATE|Exception in/);
});
```

---

## Lesson 17.8 — Input handling 💡
Keep a shared list of hostile inputs and run it against every free-text field (`note`, `beneficiary_name`, `reference`):
```ts
// test-data/hostileInputs.ts
export const HOSTILE_STRINGS = [
  "' OR '1'='1",                 // SQL injection
  '"; DROP TABLE users; --',
  '<script>alert(1)</script>',   // stored XSS (shows up later in an admin panel)
  '{{7*7}}', '${7*7}',           // template injection
  '../../etc/passwd',            // path traversal
  'A'.repeat(10_000),            // oversize
  '\u0000', '😀'.repeat(50),     // null byte, multi-byte characters
];
```
**Expected result:** either a clean `422` validation error, or the value is stored and returned **exactly as sent** (escaped, never executed). A 500 is a bug worth reporting.

---

## Lesson 17.9 — Organising security tests here 💡
- Tag them `@security` (plus `@negative`), so they can run as their own CI job: `TEST_TAG=@security`.
- Put cross-cutting ones in `tests/security/` (`bola.spec.ts`, `roles.spec.ts`, `jwt.spec.ts`, `inputs.spec.ts`).
- Put feature-specific ones next to the feature's negative spec.
- When a check finds a real vulnerability, **report it privately** to the backend team first. Don't paste details in a public channel or an MR title.

---

### ✍️ Exercise
Write a test that sends a tampered access token to `getWalletBalance` and expects a 401.

<details><summary>Solution</summary>

```ts
test('tampered JWT is rejected', { tag: ['@regression', '@negative', '@security'] },
  async ({ memberService, auth }) => {
    const [h, p, s] = auth.token.split('.');
    memberService.setToken(`${h}.${p}.${s.slice(0, -2)}xx`);
    const res = await memberService.getWalletBalance();
    expect(res.status).toBe(401);
    memberService.setToken(auth.token);       // restore: the service is shared within the worker
});
```
Check the real property name for the token on the `auth` fixture first ([Module 11.3](11-real-project-walkthrough.md#113-srcfixturesapifixturests)).
</details>

### ❓ Knowledge check
1. What is BOLA, and why is it ranked #1?
2. What is mass assignment?
3. Why must the token be restored at the end of the exercise test?

<details><summary>Answers</summary>

1. The API doesn't check that the requested object belongs to the caller. It's common and easy to exploit: change an ID.
2. The API saves request fields the client should not control, such as `status` or `fee`.
3. Services are shared by all tests in the worker. A broken token would make later tests fail.
</details>

### 📌 Summary
- Think like an attacker: other users' data, other roles' functions, skipped steps, writable fields, overload.
- BOLA and role checks are the highest-value additions to this suite.
- Test only with authorisation, and report findings privately.

➡️ **Next:** [Module 18 — Performance & Load Testing](18-performance-and-load-testing.md)
