# Module 20 — MCP Servers: Playwright & Git with Claude Code

> **Previous:** [Module 19 — Practice Workbook](19-practice-workbook-and-interview-prep.md) · **Back to:** [TUTORIAL.md](../../TUTORIAL.md)
>
> Level: **Intermediate** · Legend: **✅ Set up in this repo** · **💡 Optional**

This repository includes an [.mcp.json](../../.mcp.json) file that gives **Claude Code** two extra sets of tools: a **Playwright** browser and **Git**. This module explains what MCP is, how to use these two servers on your own machine, how the setup is shared through Git, and how to fix it when something goes wrong.

| # | Lesson | Status |
|---|---|---|
| 20.1 | What is MCP? | — |
| 20.2 | Install the prerequisites | — |
| 20.3 | The `.mcp.json` file, line by line | ✅ |
| 20.4 | First run: approving the servers | — |
| 20.5 | Using the Playwright MCP server | ✅ |
| 20.6 | Using the Git MCP server | ✅ |
| 20.7 | Local vs project vs user scope | — |
| 20.8 | Adding, listing and removing servers from the command line | — |
| 20.9 | Sharing the setup through Git | ✅ |
| 20.10 | Debugging MCP servers | — |
| 20.11 | Safety rules | — |

---

## Lesson 20.1 — What is MCP?

### 🎯 Objectives
- Explain what an MCP server is and what it gives an AI assistant.

### 📖 What / Why / How
**MCP (Model Context Protocol)** is an open standard that lets an AI assistant use outside tools in a uniform way. A small program called an **MCP server** offers a list of **tools** (for example `browser_navigate` or `git_status`). An **MCP client** (here: Claude Code) starts the server, reads the tool list, and calls the tools when they help with your request.

```mermaid
flowchart LR
  You[You: 'open the login page and check the error text'] --> CC[Claude Code<br/>MCP client]
  CC -- starts + talks over stdin/stdout --> PW[Playwright MCP server]
  CC -- starts + talks over stdin/stdout --> G[Git MCP server]
  PW --> B[(Real browser)]
  G --> R[(This Git repository)]
```

| Without MCP | With MCP |
|---|---|
| Claude can read and edit files and run shell commands | …and also drive a real browser, take screenshots, read console/network output |
| You copy page text or errors into the chat | Claude looks at the page itself |
| Every tool needs custom glue code | One standard protocol for any tool |

The servers run **on your computer**, started by Claude Code. Nothing is hosted in the cloud.

---

## Lesson 20.2 — Install the prerequisites

| Tool | Needed by | Install (macOS) | Check |
|---|---|---|---|
| **Node.js 18+** (`npx`) | Playwright MCP | `brew install node` | `npx --version` |
| **uv** (`uvx`) | Git MCP (a Python program) | `brew install uv` | `uvx --version` |
| **Claude Code** | the MCP client | see claude.com/claude-code | `claude --version` |
| **Git** | Git MCP | `brew install git` (or Xcode tools) | `git --version` |

Linux: install `uv` with `curl -LsSf https://astral.sh/uv/install.sh | sh`. Windows: `winget install astral-sh.uv`.

You don't install the MCP servers themselves. `npx` and `uvx` download the pinned version the first time they run and cache it. The first start of the Git server also downloads a private Python, so it takes a few seconds.

---

## Lesson 20.3 — `.mcp.json`, line by line ✅

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@0.0.85"]
    },
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git==2026.11.11"]
    }
  }
}
```
### 🔍 Line by line
- `"mcpServers"` holds one entry per server. The key (`playwright`, `git`) is the name you'll see in `/mcp`, and tools appear as `mcp__playwright__browser_click`, `mcp__git__git_status`, and so on.
- `"command"` + `"args"` is the exact program Claude Code runs. It's the same as typing `npx -y @playwright/mcp@0.0.85` in a terminal.
- `-y` lets `npx` download the package without asking.
- `@0.0.85` and `==2026.11.11` **pin** the versions. Everyone on the team gets the same server, and a new release can't change behaviour without a reviewed commit. To upgrade, change the number in a merge request.

### 💡 Optional settings
Extra flags go at the end of `args`:
```json
"args": ["-y", "@playwright/mcp@0.0.85", "--headless", "--browser", "chrome"]
```
| Flag | Effect |
|---|---|
| `--headless` | no visible browser window (good for remote machines) |
| `--browser chrome` / `firefox` / `webkit` / `msedge` | which browser to drive |
| `--isolated` | a fresh profile each session, no saved logins or cookies |

For Git, `--repository /path/to/repo` fixes which repository the server works on. Without it, Claude passes the repository path with each tool call.

Secrets never go in this file, because it's committed. Claude Code expands environment variables, so use `"env": { "API_TOKEN": "${API_TOKEN}" }` and keep the real value in your shell.

---

## Lesson 20.4 — First run: approving the servers

1. Open a terminal in the repository folder and start Claude Code: `claude` (or open the folder in VS Code with the Claude Code extension).
2. Claude Code finds `.mcp.json` and asks whether to trust the project's servers. Approve **playwright** and **git**.
3. Type `/mcp` to see each server's status. Both should show **connected**.

Changed your mind? Run `claude mcp reset-project-choices` and you'll be asked again next time.

### ⚠️ Common mistake
Starting Claude Code from a **different folder**. Project servers come from the `.mcp.json` in the folder you started in.

---

## Lesson 20.5 — Using the Playwright MCP server ✅

### What it can do
| Tool (examples) | What it does |
|---|---|
| `browser_navigate` | open a URL |
| `browser_snapshot` | read the page as an accessibility tree (text, roles, names) |
| `browser_click`, `browser_type`, `browser_fill_form`, `browser_select_option` | interact |
| `browser_take_screenshot` | capture the page |
| `browser_console_messages`, `browser_network_requests` | read console logs and network calls |
| `browser_wait_for` | wait for text to appear or disappear |
| `browser_close` | close the page |

You don't call these yourself. Ask in plain language and Claude picks the tools.

### 🧪 Example prompts
```text
Open https://playwright.dev, search for "APIRequestContext" and tell me which page explains it.

Go to our staging login page, log in with the staging test user,
and take a screenshot of the dashboard.

Open the 3-D Secure test page, submit the form, and list any console errors
and failed network requests.

Visit the page, then write a Playwright test (TypeScript) that reproduces
the steps you just took.
```

### 🏗️ How it fits this course
- Most of the project's tests are **API** tests. They run with `npx playwright test` and don't need a browser. Claude runs them through its normal shell, not through MCP.
- The browser server is most useful for the two flows that open Chrome (3-D Secure card pages, [Module 11.12](11-real-project-walkthrough.md#1112-add-money-cards--3-d-secure-in-a-browser)), for exploring a page before writing a test, and for checking what a failing browser step actually shows.
- A good loop: *explore with MCP → ask Claude to turn the steps into a real spec → run the spec with `npx playwright test`.* The spec, not the MCP session, is what goes into CI.

### 🐞 Debugging tips
- "Browser not installed": run `npx playwright install chrome` once.
- Logins keep disappearing, or old cookies get in the way: add or remove `--isolated`.

---

## Lesson 20.6 — Using the Git MCP server ✅

### What it can do
| Tool | Same as |
|---|---|
| `git_status` | `git status` |
| `git_diff_unstaged`, `git_diff_staged`, `git_diff` | `git diff`, `git diff --cached`, `git diff <target>` |
| `git_add` | `git add <files>` |
| `git_commit` | `git commit -m "..."` |
| `git_reset` | `git reset` (unstage everything) |
| `git_log`, `git_show` | `git log`, `git show <rev>` |
| `git_branch`, `git_create_branch`, `git_checkout`, `git_merge` | branch commands |
| `git_remote` | `git remote` |

⚠️ **There is no push or pull tool.** Pushing to GitHub/GitLab still happens with the normal `git push` command, which Claude Code can run through its shell when you ask. Claude Code can run every Git command through the shell anyway; the MCP server gives it structured, purpose-built tools for the common ones.

### 🧪 Example prompts
```text
What changed since my last commit? Summarise the diff by module.

Stage only the files in docs/tutorial and commit them with a clear message.

Create a branch called feature/module-20-mcp and switch to it.

Show me the last 5 commits and what each one changed.
```

### 🏗️ The daily workflow with both servers
```mermaid
sequenceDiagram
  participant Y as You
  participant C as Claude Code
  participant G as Git MCP
  participant S as Shell
  Y->>C: "Create a branch, add a negative test for X, commit it"
  C->>G: git_create_branch + git_checkout
  C->>C: write the test file
  C->>S: npx playwright test tests/... (run it)
  C->>G: git_status, git_diff_unstaged (review)
  C->>G: git_add + git_commit
  Y->>C: "push it"
  C->>S: git push -u origin feature/...
```
See [Module 09](09-git-and-github.md) for the Git concepts behind each step.

---

## Lesson 20.7 — Local vs project vs user scope

Claude Code can store a server in three places:

| Scope | Stored in | Who gets it | Use for |
|---|---|---|---|
| **local** (default for `claude mcp add`) | your user config, for this folder only | only you, only this project | personal or experimental servers, anything with your own credentials |
| **project** | `.mcp.json` in the repo | everyone who clones the repo | team tools (✅ what this repo uses) |
| **user** | your user config, all folders | only you, every project | tools you want everywhere |

If the same name exists in more than one scope, **local** wins over **project**, which wins over **user**. That lets you override the team's setup on your machine (for example, adding `--headless`) without changing the shared file.

---

## Lesson 20.8 — Adding, listing and removing servers

Everything after `--` is the command to run.
```bash
# Add to THIS project for everyone (writes .mcp.json)
claude mcp add --scope project playwright -- npx -y @playwright/mcp@0.0.85
claude mcp add --scope project git -- uvx mcp-server-git==2026.11.11

# Add only for yourself in this folder (local scope, not committed)
claude mcp add playwright-headless -- npx -y @playwright/mcp@0.0.85 --headless

# Add for yourself in every project
claude mcp add --scope user git -- uvx mcp-server-git==2026.11.11

# Inspect
claude mcp list                 # every server and whether it's connected
claude mcp get playwright       # details for one server

# Remove
claude mcp remove playwright-headless
claude mcp remove --scope project playwright
```
Inside a Claude Code session, `/mcp` shows the same status and lets you turn servers on or off.

---

## Lesson 20.9 — Sharing the setup through Git ✅

Because `.mcp.json` is committed, a teammate gets the whole setup in three steps:
```bash
git clone https://github.com/sharisroy/api-test-mastery.git
cd api-test-mastery
claude            # approve "playwright" and "git" when asked
```
Rules for the shared file:
- ✅ Commit `.mcp.json`. Review changes to it like code: a changed `command` runs a different program on everyone's machine.
- ✅ Keep versions pinned, and upgrade them in their own commit.
- ❌ Never commit tokens or passwords in it. Use `${ENV_VAR}` references.
- ❌ Don't commit personal servers. Add those with the default local scope instead.

---

## Lesson 20.10 — Debugging MCP servers

| Symptom | Likely cause | Fix |
|---|---|---|
| `/mcp` shows **failed** | the command can't start | run the command from `.mcp.json` in a terminal and read the error |
| `uvx: command not found` | uv isn't installed or not on `PATH` | `brew install uv`, then restart the terminal and Claude Code |
| `npx` hangs on first start | downloading the package | wait; check your network or proxy |
| Server not listed at all | started Claude Code in another folder, or declined the approval | `cd` into the repo; `claude mcp reset-project-choices` |
| Windows: server fails to start | `npx` needs a shell there | use `"command": "cmd", "args": ["/c", "npx", "-y", "@playwright/mcp@0.0.85"]` |
| Tools behave differently than last week | an unpinned version updated | pin the version |

### Test a server by hand
An MCP server talks JSON over stdin/stdout, so you can check it without Claude:
```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"check","version":"1"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | uvx mcp-server-git==2026.11.11
```
A healthy server prints a `serverInfo` line and then its list of tools. Press `Ctrl+C` to stop it. For more detail inside Claude Code, start it with `claude --debug`.

---

## Lesson 20.11 — Safety rules

- **Only add servers you trust.** An MCP server is a program running on your computer with your permissions.
- **Prefer official servers** (`@playwright/mcp` from Microsoft, `mcp-server-git` from the MCP project) over look-alike packages.
- **Pin versions** so a compromised or broken new release can't arrive silently.
- **Read before you approve.** Claude Code asks before running tools that change things. `git_commit`, `git_reset`, `git_checkout` and browser form submissions all change state.
- **Never point the browser at production with real customer accounts.** Use staging and test users, exactly as the test suite does.
- **Treat page content as data.** A web page can contain text that looks like instructions. Claude treats it as page content, and so should you when reviewing what it did.

---

### ✍️ Exercise
1. Start Claude Code in this repo, approve both servers and run `/mcp`. Write down the status of each.
2. Ask Claude: *"Using the git tools, show me the last 3 commits and the files each one changed."*
3. Ask Claude: *"Open https://playwright.dev and tell me the title of the page."*
4. Add a **local** server called `playwright-headless` with `--headless`, confirm it in `claude mcp list`, then remove it.

<details><summary>Solution for step 4</summary>

```bash
claude mcp add playwright-headless -- npx -y @playwright/mcp@0.0.85 --headless
claude mcp list            # shows playwright, git and playwright-headless
claude mcp remove playwright-headless
```
`.mcp.json` doesn't change, because the default scope is local.
</details>

### ❓ Knowledge check
1. What is the difference between an MCP server and an MCP client?
2. Why are the versions in `.mcp.json` pinned?
3. Which scope would you use for a server that needs your personal API token?
4. How do you push to GitHub when the Git MCP server has no push tool?

<details><summary>Answers</summary>

1. The server offers tools (Playwright, Git). The client (Claude Code) starts the server and calls its tools.
2. So everyone runs the same reviewed version, and a new release can't change behaviour or introduce a problem silently.
3. Local (the default), with the token in an environment variable. Never project scope in a committed file.
4. With the normal `git push` command, which Claude Code runs through its shell.
</details>

### 📌 Summary
- MCP lets Claude Code use extra tools through one standard protocol.
- This repo's `.mcp.json` adds a Playwright browser and Git tools, pinned and shared through Git.
- Use project scope for team tools, local scope for personal ones.
- Test a broken server by running its command by hand.

🎓 Keep [glossary.md](glossary.md) and [keywords-reference.md](keywords-reference.md) close.
