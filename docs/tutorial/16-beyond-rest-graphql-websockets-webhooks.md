# Module 16 — Beyond REST: GraphQL, WebSockets, Webhooks & gRPC

> **Previous:** [Module 15 — Mocking & Test Doubles](15-mocking-and-test-doubles.md) · **Next:** [Module 17 — API Security Testing](17-api-security-testing.md)
>
> Level: **Advanced** · Legend: **✅ Implemented** · **🟡 Partial** · **💡 Recommended (not in the repo)**

This project's backend is REST + JSON. In your career you will meet other API styles. The skills transfer (send, receive, assert), but each style has its own traps.

| # | Lesson | Status in this repo |
|---|---|---|
| 16.1 | API styles compared | — |
| 16.2 | GraphQL testing | 💡 not used here |
| 16.3 | WebSocket testing | 💡 not used here |
| 16.4 | Webhooks and callbacks | ✅ `CallbackInbox.ts` |
| 16.5 | Server-Sent Events (SSE) | 💡 |
| 16.6 | gRPC in brief | 💡 |
| 16.7 | File uploads and multipart | 💡 |

---

## Lesson 16.1 — API styles compared

| Style | Transport | Shape | Who starts the message | Typical use |
|---|---|---|---|---|
| **REST** | HTTP | many URLs, JSON | client | CRUD, mobile backends (this repo) |
| **GraphQL** | HTTP, usually one `POST /graphql` | client chooses fields | client | flexible front-end data |
| **WebSocket** | one long-lived TCP connection | messages both ways | either | chat, live prices, notifications |
| **SSE** | HTTP stream | text events | server | live feeds, progress |
| **Webhook** | HTTP | JSON | **the provider calls you** | payment callbacks |
| **gRPC** | HTTP/2 | binary Protobuf | client (also streams) | service-to-service |

---

## Lesson 16.2 — GraphQL 💡

### 📖 What is it?
One endpoint. The client sends a **query** naming exactly the fields it wants.

### 🧪 Example with Playwright's `request`
```ts
test('fetch a user by id', async ({ request }) => {
  const res = await request.post('https://example.test/graphql', {
    data: {
      query: `query User($id: ID!) { user(id: $id) { id name email } }`,
      variables: { id: '42' },
    },
  });
  expect(res.status()).toBe(200);
  const body = await res.json();
  expect(body.errors, JSON.stringify(body.errors)).toBeUndefined();   // ⭐ the important line
  expect(body.data.user).toMatchObject({ id: '42' });
});
```
### ⚠️ Common mistakes
- **Trusting the status code.** GraphQL usually returns **200 even when the query failed**. Errors arrive in `body.errors`. Always assert on it.
- Building queries with string concatenation. Use `variables`, just as you'd use parameters instead of SQL concatenation.

### What to test
- Field-level authorisation: can user A ask for `user(id: B) { email }`?
- Query depth / cost limits: a deeply nested query should be rejected, not run for a minute.
- Introspection (`{ __schema { types { name } } }`) disabled in production.

---

## Lesson 16.3 — WebSockets 💡

### 📖 What is it?
A connection that stays open. Either side can send a message at any time. The challenge for tests is **waiting** for the right message.

### 🧪 Example with Node 22's built-in `WebSocket`
```ts
function waitForMessage<T>(ws: WebSocket, match: (m: T) => boolean, timeoutMs = 5000): Promise<T> {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => reject(new Error(`No matching message in ${timeoutMs}ms`)), timeoutMs);
    ws.addEventListener('message', ev => {
      const msg = JSON.parse(String(ev.data)) as T;
      if (match(msg)) { clearTimeout(timer); resolve(msg); }
    });
  });
}

test('receives a price update after subscribing', async () => {
  const ws = new WebSocket('wss://example.test/stream');
  await new Promise(r => ws.addEventListener('open', r, { once: true }));
  const update = waitForMessage<{ type: string; symbol: string }>(ws, m => m.type === 'price' && m.symbol === 'BTC');
  ws.send(JSON.stringify({ action: 'subscribe', symbol: 'BTC' }));
  expect((await update).symbol).toBe('BTC');
  ws.close();
});
```
### 🔍 Why start waiting **before** sending?
If the server replies very fast, the message can arrive before the listener exists, and the test waits forever. Register first, then trigger. It's the same idea as `NotificationValidator.beforeCheckNotifications` in this repo: capture the "before" state, then act.

💡 For WebSockets opened **by a browser page**, Playwright offers `page.on('websocket', ...)` to observe them and `page.routeWebSocket(...)` to mock them.

---

## Lesson 16.4 — Webhooks and callbacks ✅

### 📖 What is it?
With a webhook, **the provider calls you**: "payment 123 finished". Testing it means you need a public URL that can receive the call, and a way for the test to wait for it.

### 🏗️ In this project
The auto-payment flow does exactly this with [CallbackInbox.ts](../../src/utils/CallbackInbox.ts): it uses a public inbox URL as the callback, then polls the inbox until the callback arrives. See [Module 11.13](11-real-project-walkthrough.md#1113-auto-payment-tokenization-direct-debit-preauth).

```mermaid
sequenceDiagram
  participant T as Test
  participant B as Backend
  participant I as Public inbox
  T->>B: start payment (callback_url = inbox URL)
  B-->>T: 200 accepted
  B->>I: POST callback {status, signature}
  loop expect.poll
    T->>I: any new callback?
  end
  T->>T: verify signature + fields
```
### What to test on webhooks
- ✅ It arrives, with the right fields.
- ✅ The **signature** is valid (otherwise anyone could fake "payment succeeded").
- 💡 Idempotency: if the provider sends the same callback twice, the receiver doesn't credit twice.
- 💡 Retries: if your endpoint returns 500, the provider tries again later.

---

## Lesson 16.5 — Server-Sent Events 💡
SSE is a one-way stream of text lines over HTTP (`Content-Type: text/event-stream`):
```
event: progress
data: {"percent": 40}

```
```ts
const res = await fetch('https://example.test/jobs/1/events');
const reader = res.body!.pipeThrough(new TextDecoderStream()).getReader();
let buffer = '';
while (!buffer.includes('"percent": 100')) {
  const { value, done } = await reader.read();
  if (done) throw new Error('stream ended early');
  buffer += value;
}
```
Use Node's `fetch` here: Playwright's `request` waits for the whole body, and an SSE stream may never end.

---

## Lesson 16.6 — gRPC in brief 💡
- Contracts live in `.proto` files; types and clients are generated from them.
- Payloads are binary, so you can't just `console.log` them. Use `grpcurl` to explore by hand: `grpcurl -plaintext localhost:50051 list`.
- In Node, use `@grpc/grpc-js` with `@grpc/proto-loader`.
- Errors use gRPC status codes (`NOT_FOUND`, `PERMISSION_DENIED`, `DEADLINE_EXCEEDED`), not HTTP codes.
- The same test design applies: positive, negative, boundary, auth, and deadlines (timeouts).

---

## Lesson 16.7 — File uploads and multipart 💡
Many REST APIs accept documents (KYC photos, CSV imports). Playwright's `request` supports `multipart`:
```ts
const res = await request.post('/api/v1/documents', {
  multipart: {
    type: 'nid_front',
    file: { name: 'nid.jpg', mimeType: 'image/jpeg', buffer: fs.readFileSync('test-data/nid.jpg') },
  },
});
```
Test ideas: wrong MIME type, a `.exe` renamed to `.jpg`, a 0-byte file, a file just over the size limit, a duplicate upload.

---

### ✍️ Exercise
A GraphQL API returns `200` with `{"data": null, "errors": [{"message": "Not authorised"}]}`. Write an assertion helper `expectGraphQLError(body, messagePart)`.

<details><summary>Solution</summary>

```ts
export function expectGraphQLError(body: { data?: unknown; errors?: { message: string }[] }, messagePart: string) {
  expect(body.errors, 'GraphQL errors array is present').toBeDefined();
  expect(body.errors!.map(e => e.message).join(' | ')).toContain(messagePart);
}
```
</details>

### ❓ Knowledge check
1. Why isn't `status === 200` enough for GraphQL?
2. In a WebSocket test, why register the listener before sending?
3. What must you check on every webhook, apart from its fields?

<details><summary>Answers</summary>

1. GraphQL reports most errors inside a 200 response, in `errors`.
2. A fast reply could arrive before the listener exists and be missed.
3. Its signature, so a forged callback is rejected.
</details>

### 📌 Summary
- Same craft, different transport: send, wait, assert.
- GraphQL: check `errors`. WebSockets/SSE: wait correctly. Webhooks: verify signatures and idempotency.

➡️ **Next:** [Module 17 — API Security Testing](17-api-security-testing.md)
