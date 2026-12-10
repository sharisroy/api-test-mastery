# Module 09 — Git and GitHub (and the GitLab this project actually uses)

> **Previous:** [Module 08](08-nodejs-and-npm.md) · **Next:** [Module 10 — CI/CD](10-cicd-and-github-actions.md)
>
> **Verified repo facts:** the remote is a **self-hosted GitLab** (`https://git.example.com/qa-team/customer-backend-apis.git`). The default/integration branch is **`develop`**. Other remote branches: `transactions`, `report`, `test`. 60 commits so far. GitHub concepts are taught as well, because they map one to one (GitHub *Pull Request* = GitLab *Merge Request*).

---

## Lesson 9.1 — Version control fundamentals

**Version control** records every change to your files so you can see history, undo mistakes and work in parallel with others.
**Git** is the tool on your machine. **GitHub / GitLab** are websites that host Git repositories and add collaboration (reviews, CI, issues).

```mermaid
flowchart LR
    WD[Working directory<br/>your edited files] -->|git add| ST[Staging area]
    ST -->|git commit| LR[Local repository<br/>history]
    LR -->|git push| RM[Remote<br/>GitLab]
    RM -->|git pull / fetch| LR
```

---

## Lesson 9.2 — Everyday commands

| Command | What it does |
|---|---|
| `git clone <url>` | copy a remote repo to your machine |
| `git status` | what changed / what is staged |
| `git diff` | the exact line changes |
| `git add <file>` / `git add -p` | stage changes (interactively with `-p`) |
| `git commit -m "message"` | save a snapshot with a message |
| `git log --oneline` | history |
| `git push` / `git push -u origin <branch>` | upload commits (first push sets upstream) |
| `git pull` | fetch + merge remote changes |
| `git fetch` | download without merging |
| `git switch -c feature/x` | create + switch to a branch |
| `git switch develop` | switch branch |
| `git stash` / `git stash pop` | park and restore uncommitted work |
| `git restore <file>` | discard local changes to a file |

### 🧪 Typical flow for adding a test
```bash
git switch develop
git pull
git switch -c feature/topup-negative-postpaid
# ...edit tests/topUp/topUpNegative.spec.ts...
npx playwright test tests/topUp/topUpNegative.spec.ts
git add tests/topUp/topUpNegative.spec.ts
git commit -m "test(top-up): cover postpaid minimum amount boundary"
git push -u origin feature/topup-negative-postpaid
# → open a Merge Request into develop on GitLab
```

---

## Lesson 9.3 — Branches, merge, rebase, conflicts

- A **branch** is an independent line of work. In this repo, feature work happens on branches like `transactions` and is merged into `develop`.
- **Merge** combines branches with a merge commit (keeps the full history).
- **Rebase** replays your commits on top of the latest `develop` (linear history). Never rebase commits that others already pulled.

```bash
git fetch origin
git rebase origin/develop      # or: git merge origin/develop
```

### Merge conflicts
When two branches change the same lines, Git stops and marks them:
```
<<<<<<< HEAD
expect(res.status, 'Create invoice returns 200').toBe(HTTP.OK);
=======
expect(res.status, 'Create invoice returns 201').toBe(HTTP.CREATED);
>>>>>>> feature/x
```
Fix: edit to the correct final version, delete the markers, `git add <file>`, then `git rebase --continue` (or `git commit` for a merge). VS Code has buttons for "Accept Current / Incoming / Both".

**Conflict hot spots in this repo:** [errorCodes.ts](../../src/constants/errorCodes.ts), [staging.json](../../src/config/environments/staging.json), [apiFixtures.ts](../../src/fixtures/apiFixtures.ts) and [endpoints.ts](../../src/config/endpoints.ts). Many people append to them, so keep additions grouped and small.

---

## Lesson 9.4 — Pull Requests / Merge Requests and code review

A **Pull Request (GitHub)** or **Merge Request (GitLab)** asks to merge your branch, so teammates can review it first.

**Reviewer checklist for this project** (based on [TESTING_GUIDE.md](../../TESTING_GUIDE.md) "Checklist Before Opening a PR"):
- Uses fixtures/flows instead of hand-rolled login.
- No hard-coded URLs (use `ENDPOINTS`), status numbers (use `HTTP`) or error strings (use `ERROR_CODES` / `VALIDATION_MESSAGES`).
- Every assertion has a message.
- Shared state is restored in `finally`.
- Tags set (`@regression`, plus `@negative`/`@smoke`/`@sanity`/`@e2e` as appropriate).
- No secrets added.
- Ran locally (attach the report summary).

---

## Lesson 9.5 — `.gitignore`, line by line

File: [.gitignore](../../.gitignore)

| Pattern | Why ignored |
|---|---|
| `node_modules/` | re-creatable with `npm ci`, huge |
| `dist/`, `build/` | build output (none produced here) |
| `test-results/`, `reports/`, `playwright-report/` | generated per run |
| `.env`, `.env.*` | local secrets |
| `# src/config/environments/*.json` | **commented out**, so config IS committed (see the security note in Module 08) |
| `# test-data/users.json` | **commented out**, so users ARE committed |
| `test-data/.lock-*` | runtime account-pool lock files |
| `.DS_Store`, `.vscode/`, `.idea/`, `*.swp`, `*.swo` | OS/editor clutter |
| `.claude/...` | local assistant settings |
| `*.log`, `npm-debug.log*` | logs |

**Check:** `git check-ignore -v test-data/.lock-017XXXXXXXX` tells you which rule ignores a path.

---

## Lesson 9.6 — Authentication to the remote: HTTPS vs SSH

- **HTTPS:** `git clone https://...`. Git asks for a username plus a **personal access token** (not your password).
- **SSH:** a key pair. The public key is uploaded to GitLab/GitHub, the private key stays on your machine.
```bash
ssh-keygen -t ed25519 -C "your-work-email"
cat ~/.ssh/id_ed25519.pub        # paste into GitLab → Preferences → SSH Keys
git remote set-url origin git@git.example.com:qa-team/customer-backend-apis.git
ssh -T git@git.example.com     # test
```
(The SSH host and port depend on how the company GitLab is configured. Ask your admin.)

---

## Lesson 9.7 — Workflows and best practices

**Repo workflow (observed):** feature branch → `develop`. `develop` is `origin/HEAD`.

```mermaid
gitGraph
    commit id: "init"
    branch transactions
    checkout transactions
    commit id: "add bank+mfs tests"
    commit id: "update validator"
    checkout main
    merge transactions
```
*(Here `main` stands for this repo's `develop` branch.)*

| Practice | Repo today | Recommendation |
|---|---|---|
| Small, focused commits | 🟡 | one feature/fix per commit |
| Clear messages | 🟡 informal (`"refector all test files"`) | 💡 Conventional Commits: `test(send-money): add theme cases` |
| Protected `develop` + required review | unknown | 💡 enable in GitLab settings |
| CI on every MR | 🟡 CI is **manual-only** (see Module 10) | 💡 add an MR-triggered smoke job |
| No secrets in Git | ❌ secrets committed | 💡 see Module 08 |

### ✍️ Exercise
You accidentally staged `reports/` (it shouldn't be, but suppose `.gitignore` was broken). Unstage it without losing files.

<details><summary>Solution</summary>

```bash
git restore --staged reports/
```
The files remain on disk. Then fix `.gitignore`.
</details>

### ❓ Knowledge check
1. GitLab's name for a Pull Request?
2. Which branch do features merge into in this repo?
3. Why are `.lock-*` files ignored?

<details><summary>Answers</summary>

1. Merge Request.
2. `develop`.
3. They are temporary runtime locks created by AccountPool during a run.
</details>

➡️ **Next:** [Module 10 — CI/CD (GitLab CI as implemented, GitHub Actions as supplementary)](10-cicd-and-github-actions.md)
