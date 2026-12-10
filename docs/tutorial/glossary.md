# Glossary

> Plain-English definitions of the concepts in this course. For code keywords (`async`, `Promise`, `interface`, Playwright APIs…), see [keywords-reference.md](keywords-reference.md).

| Term | Definition |
|---|---|
| **API** | A contract that lets one program request work from another |
| **API automation** | Code that sends API requests and checks the responses automatically |
| **Allure** | A test-report tool. This project uses Allure 3 with the "awesome" plugin |
| **Annotation** | A key/value note attached to a test in the report |
| **Artifact (CI)** | A file the pipeline saves for download (reports) |
| **Assertion** | A check that fails the test if it isn't true (`expect(...)`) |
| **Attachment** | A file/text added to a test result (request/response logs, screenshots) |
| **Authentication** | Proving who you are (PIN + OTP → token) |
| **Authorization** | What you're allowed to do (blocked accounts can't transact) |
| **Base URL** | The common start of every API URL (`https://api-stage...`) |
| **Bearer token** | `Authorization: Bearer <token>`: whoever "bears" the token is authenticated |
| **Boundary value analysis** | Testing at and around the edges of allowed ranges |
| **Branch (Git)** | An independent line of development |
| **Broken test** | (Allure) a test that errored outside an assertion: setup/network problem |
| **Cache (CI)** | Files reused between pipeline runs to save time (`.npm/`) |
| **Callback / webhook** | The server calls *your* URL later with a result |
| **CI/CD** | Continuous Integration / Delivery / Deployment: automated build, test and release |
| **Class** | A blueprint for objects with properties and methods |
| **Client / server** | The requester / the responder |
| **Closure** | A function that remembers variables from where it was created |
| **CommonJS** | Node's original module system (`require`, `module.exports`) |
| **Contract testing** | Verifying that an API still matches what consumers expect |
| **CRUD** | Create, Read, Update, Delete |
| **Data-driven test** | One test logic run over many inputs |
| **Dependency (npm)** | A package your project needs |
| **Destructuring** | Unpacking object/array values into variables |
| **dotenv / .env** | A file of local environment variables loaded at startup |
| **E2E (end-to-end)** | A test of a full user journey plus all its side effects |
| **Endpoint** | One API URL + method |
| **Environment variable** | A named setting given to a process (`VERBOSE=true`) |
| **Equivalence partitioning** | Grouping inputs that should behave the same and testing one from each group |
| **Event loop** | Node's scheduler that resumes async work when it is ready |
| **Fixture** | Setup/teardown-managed dependency injected into tests by name |
| **Flaky test** | A test that sometimes passes and sometimes fails without code changes |
| **Flow (this repo)** | A class that chains service calls into a business journey |
| **Generic** | A type parameter (`<T>`) that makes code reusable across types |
| **Git / GitLab / GitHub** | Version-control tool / hosting platforms |
| **Global setup** | Code run once before all tests (`global-setup.ts`) |
| **Headless** | A browser running without a visible window |
| **Hook** | Code run before/after tests (`beforeAll`, `afterAll`) |
| **HTTP / HTTPS** | The web's request/response protocol / its encrypted version |
| **HTTP method** | GET, POST, PUT, PATCH, DELETE |
| **Idempotency** | Repeating an operation has no extra effect |
| **Inheritance** | A class reusing another class's members (`extends`) |
| **Interface (TS)** | A named description of an object's shape |
| **JSON** | A text data format: `{"key": "value"}` |
| **JWT** | JSON Web Token: `header.payload.signature`, signed |
| **Lock file (npm)** | `package-lock.json`: exact dependency versions |
| **Lock file (pool)** | `test-data/.lock-<mobile>`: marks an account as in use |
| **Merge / Rebase** | Two ways to combine branch histories |
| **Merge Request / Pull Request** | A request to merge a branch after review (GitLab / GitHub name) |
| **Mock** | A fake service that stands in for a real one (not used here) |
| **Negative test** | Checks that invalid input is rejected correctly |
| **Node.js** | A JavaScript runtime outside the browser |
| **npm / npx** | Node package manager / run a package binary |
| **OTP** | One-Time Password (staging rule: the last 6 digits of the mobile number) |
| **Parallelism / worker** | Running tests simultaneously in separate processes |
| **Path / query parameter** | A value inside the URL path / after `?` |
| **Payload / body** | The data sent in a request or received in a response |
| **Pipeline** | An automated sequence of CI jobs |
| **Polling** | Repeatedly checking until a condition becomes true |
| **Positive test** | The happy path works |
| **Promise** | An object representing a future value (see the keywords reference) |
| **Rate limiting** | The server rejecting requests that come too often (429) |
| **Regression testing** | Re-running tests to prove old features still work |
| **Reporter** | A component that outputs test results (list, html, allure) |
| **REST** | A resource-oriented API style over HTTP |
| **Retry** | Automatically re-running a failed test (`retries: 1`) |
| **Runner (CI)** | The machine/container executing pipeline jobs |
| **Sanity / smoke test** | Small, fast checks that the system basically works |
| **Schema validation** | Checking a response's structure and field types |
| **Scope** | Where a variable is visible / how long a fixture lives |
| **Secret** | A sensitive value (key, password, token) that must not be exposed |
| **Service (this repo)** | A class with one method per endpoint |
| **Shard** | One slice of the test suite run on a separate machine |
| **Spec file** | A test file (`*.spec.ts`) |
| **Staging** | A pre-production test environment |
| **Status code** | The 3-digit HTTP result (200, 401, 422…) |
| **Step** | A named sub-part of a test in the report (`test.step`) |
| **Tag** | A label for filtering tests (`@smoke`) |
| **Teardown / cleanup** | Restoring state after a test |
| **Test isolation** | Tests not affecting each other |
| **Timeout** | The maximum allowed time before giving up |
| **Transpile** | Convert TS→JS without type-checking (what Playwright does) |
| **TypeScript** | JavaScript with static types |
| **Validator (this repo)** | A class of reusable assertion methods |
| **YAML** | An indentation-based config format (CI files) |

↩ Back to [TUTORIAL.md](../../TUTORIAL.md)
