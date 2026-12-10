# Module 14 — Schema & Contract Testing (Deep Dive)

> **Previous:** [Module 13 — Code Quality](13-code-quality-and-static-analysis.md) · **Next:** [Module 15 — Mocking & Test Doubles](15-mocking-and-test-doubles.md)
>
> Level: **Intermediate → Advanced** · Legend: **✅ Implemented** · **🟡 Partial** · **💡 Recommended (not in the repo)**

[Module 07.7](07-advanced-api-automation.md#77-schema-validation-) introduced schema validation and [07.8](07-advanced-api-automation.md#78-contract-testing-) contract testing in a few paragraphs. This module goes deeper: how to write schemas, where to put them in the project's layers, and how contracts protect you when the backend changes.

| # | Lesson | Status |
|---|---|---|
| 14.1 | Compile-time types vs runtime validation | 🟡 types only |
| 14.2 | JSON Schema basics | 💡 |
| 14.3 | Validating with Ajv | 💡 |
| 14.4 | Validating with Zod (one source for type + check) | 💡 |
| 14.5 | Where schemas live in this architecture | 💡 |
| 14.6 | Strict vs loose schemas: catching drift | 💡 |
| 14.7 | OpenAPI: validating against the backend's spec | 💡 |
| 14.8 | Consumer-driven contracts with Pact | 💡 |
| 14.9 | Snapshot-style shape checks | 💡 |

---

## Lesson 14.1 — Compile-time types vs runtime validation

### 🎯 Objectives
- Explain why a TypeScript `interface` cannot catch a backend change.
- Describe what a runtime schema adds.

### 📖 What / Why
```ts
const res = await memberService.findReceiver('01XXXXXXXXX');
res.body.data.user_slug;   // TypeScript says "string". At runtime it could be undefined.
```
An interface is a **promise you make to the compiler**. Nobody checks it against the real JSON. If the backend renames `user_slug` to `slug`, TypeScript stays happy and the test fails later with a confusing message, or not at all.

A **runtime schema** checks the actual response body, every field, on every call.

| | Interface | Runtime schema |
|---|---|---|
| Checked when | while you edit (if `tsc` runs) | while the test runs |
| Sees real data | ❌ | ✅ |
| Catches a renamed field | ❌ | ✅ |
| Cost | free | a few lines per endpoint |

---

## Lesson 14.2 — JSON Schema basics 💡

**JSON Schema** is a standard JSON format that describes other JSON.
```json
{
  "type": "object",
  "required": ["name", "mobile", "user_slug"],
  "additionalProperties": false,
  "properties": {
    "name":      { "type": "string", "minLength": 1 },
    "mobile":    { "type": "string", "pattern": "^01\\d{9}$" },
    "user_slug": { "type": "string" },
    "balance":   { "type": "number", "minimum": 0 },
    "status":    { "enum": ["active", "inactive", "blocked"] },
    "created_at":{ "type": "string", "format": "date-time" },
    "tags":      { "type": "array", "items": { "type": "string" } },
    "avatar":    { "type": ["string", "null"] }
  }
}
```
| Keyword | Meaning |
|---|---|
| `type` | `string`, `number`, `integer`, `boolean`, `object`, `array`, `null` (or a list) |
| `required` | fields that must be present |
| `additionalProperties: false` | fail on unknown fields |
| `enum` | allowed values |
| `pattern` | regex for strings |
| `format` | `date-time`, `email`, `uuid`, `uri`… (needs `ajv-formats`) |
| `minimum` / `maximum`, `minLength` / `maxLength` | ranges |
| `items` | schema for each array element |
| `$ref` | reuse another schema |

---

## Lesson 14.3 — Validating with Ajv 💡

### 🧪 Example
```bash
npm i -D ajv ajv-formats
```
```ts
// src/schemas/ajv.ts
import Ajv from 'ajv';
import addFormats from 'ajv-formats';

export const ajv = new Ajv({ allErrors: true, strict: false });  // allErrors: report every problem, not just the first
addFormats(ajv);
```
```ts
// src/validators/SchemaValidator.ts
import { expect } from '@playwright/test';
import type { AnySchema } from 'ajv';
import { ajv } from '../schemas/ajv';

export function expectMatchesSchema(body: unknown, schema: AnySchema, label = 'response') {
  const validate = ajv.compile(schema);          // Ajv caches compiled schemas
  const ok = validate(body);
  expect(ok, `${label} matches schema:\n${ajv.errorsText(validate.errors, { separator: '\n' })}`).toBe(true);
}
```
### 🔍 Reading Ajv errors
```
data/mobile must match pattern "^01\d{9}$"
data must NOT have additional properties (slug)
```
`data/mobile` is a JSON Pointer to the bad field. The second line is the exact rename case from Lesson 14.1.

---

## Lesson 14.4 — Validating with Zod 💡

Zod schemas are TypeScript code, and the type is **derived** from the schema, so they can never disagree.
```ts
// src/schemas/member.schema.ts
import { z } from 'zod';

export const ReceiverSchema = z.object({
  name: z.string().min(1),
  mobile: z.string().regex(/^01\d{9}$/),
  user_slug: z.string().min(1),
  account_status: z.enum(['active', 'inactive', 'blocked']),
  avatar: z.string().url().nullable(),
}).strict();

export const Envelope = <T extends z.ZodTypeAny>(data: T) =>
  z.object({ code: z.string(), message: z.string().optional(), data });   // the project's { data } envelope

export type Receiver = z.infer<typeof ReceiverSchema>;
```
```ts
const parsed = Envelope(ReceiverSchema).safeParse(res.body);
expect(parsed.success, JSON.stringify(parsed.error?.issues, null, 2)).toBe(true);
```
### Ajv or Zod?
| Pick **Ajv** when | Pick **Zod** when |
|---|---|
| the backend already publishes JSON Schema / OpenAPI | you write schemas by hand |
| you share schemas with non-TS tools | you want `z.infer` to replace hand-written interfaces |

⚠️ Check the generic `Envelope` above against real responses. Field names like `code` and `message` are an example; copy the real envelope from [ApiResponse.ts](../../src/models/ApiResponse.ts) before using it.

---

## Lesson 14.5 — Where schemas live in this architecture 💡
The project's layers (see [Module 06](06-project-architecture.md)) are spec → fixture → flow → service → core, with validators beside them. Schemas belong next to the **types**, and the check belongs in **validators**:

```mermaid
flowchart LR
  S[spec] --> F[flow / service]
  F --> C[BaseApiClient]
  S --> V[Validator]
  V --> SC[(src/schemas/*.schema.ts)]
  SC -. z.infer .-> T[(src/types/*.type.ts)]
```
- One schema file per domain (`member.schema.ts`, `sendMoney.schema.ts`), mirroring `src/types/`.
- Validators call `expectMatchesSchema` in their `assert...Success` methods, so every existing test gets schema checks for free.
- Don't validate inside `BaseApiClient`. It doesn't know which schema belongs to which call, and negative tests expect error bodies.

---

## Lesson 14.6 — Strict vs loose schemas: catching drift 💡
| Mode | Unknown field | Use for |
|---|---|---|
| **Strict** (`additionalProperties: false`, `.strict()`) | fails | your own team's API, where any change should be reviewed |
| **Loose** (default) | allowed | third-party APIs, or fields that change often |
| **Passthrough + warn** | logs a warning | the middle ground |

```ts
const extra = Object.keys(body).filter(k => !(k in ReceiverSchema.shape));
if (extra.length) test.info().annotations.push({ type: 'schema-drift', description: extra.join(', ') });
```
The annotation shows up in the HTML report without failing the test, so new fields are noticed.

---

## Lesson 14.7 — OpenAPI 💡
If the backend publishes an **OpenAPI** (Swagger) document, you don't have to write schemas by hand:
1. Get `openapi.yaml` from the backend team.
2. Generate TypeScript types: `npx openapi-typescript openapi.yaml -o src/types/generated/api.d.ts`.
3. Validate responses against the spec's response schema (pull `components.schemas.X` into Ajv, or use a library such as `openapi-response-validator`).

Benefit: when the spec changes, regenerating the types makes `tsc` point at every test that needs updating.

---

## Lesson 14.8 — Consumer-driven contracts with Pact 💡

### 📖 What is it?
In **consumer-driven contract testing**, the consumer (a mobile app, or this test suite) records the requests it makes and the responses it expects. The provider (the backend) replays that file in its own pipeline. The backend build fails **before** it breaks a client.

```mermaid
sequenceDiagram
  participant C as Consumer tests
  participant B as Pact Broker
  participant P as Provider CI
  C->>C: run against Pact mock, write pact.json
  C->>B: publish pact
  P->>B: fetch pacts for my API
  P->>P: replay requests against the real provider
  P->>B: publish verification result
  Note over C,P: "can-i-deploy" checks both sides before release
```
### When it fits
- ✅ Several teams own different services and release independently.
- ❌ One team owns both sides and already runs end-to-end tests (like here). The API tests in this repo already act as a contract.

---

## Lesson 14.9 — Snapshot-style shape checks 💡
A quick way to start with zero schema writing: compare the *shape* (keys and types, not values) with a stored snapshot.
```ts
const shape = (v: unknown): unknown =>
  Array.isArray(v) ? [v.length ? shape(v[0]) : 'empty'] :
  v && typeof v === 'object' ? Object.fromEntries(Object.entries(v).sort().map(([k, x]) => [k, shape(x)])) :
  v === null ? 'null' : typeof v;

expect(JSON.stringify(shape(res.body), null, 2)).toMatchSnapshot('find-receiver.shape.json');
```
The first run writes the snapshot; later runs fail if the shape changes. Update deliberately with `npx playwright test --update-snapshots`.

---

### ✍️ Exercise
Write a Zod schema for the wallet balance response (`getWalletBalance`, which uses `getAs`, so there is **no** `data` envelope). Make it strict and plug it into a test.

<details><summary>Solution</summary>

```ts
// Check the real fields first: print res.body once with VERBOSE=true.
const BalanceSchema = z.object({ balance: z.number().nonnegative() }).strict();

test('balance matches schema', { tag: ['@regression'] }, async ({ memberService }) => {
  const res = await memberService.getWalletBalance();
  expect(res.status).toBe(200);
  const parsed = BalanceSchema.safeParse(res.body);
  expect(parsed.success, JSON.stringify(parsed.error?.issues)).toBe(true);
});
```
If it fails with "Unrecognized key", the real response has more fields. Add them, or decide that the schema should be loose.
</details>

### ❓ Knowledge check
1. Why can't an interface detect a renamed field?
2. What does `additionalProperties: false` do?
3. When is Pact a poor fit?

<details><summary>Answers</summary>

1. Interfaces are erased before the code runs. Nothing compares them to the real JSON.
2. It makes validation fail when the object has fields the schema doesn't list.
3. When one team owns both consumer and provider and already has end-to-end API tests.
</details>

### 📌 Summary
- Types help you write code. Schemas check the real data.
- Put schemas next to types and call them from validators.
- Strictness is a choice: strict for your own APIs, loose for others.
- OpenAPI and Pact scale schema checks across teams.

➡️ **Next:** [Module 15 — Mocking & Test Doubles](15-mocking-and-test-doubles.md)
