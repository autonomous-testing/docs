---
title: Wopee.io MCP server for AI coding agents
description: Connect the Wopee.io MCP server (wopee-mcp) to Claude Code, GitHub Copilot, Cursor, OpenCode, Codex and other MCP clients. Quick start, all 19 tools, limits.
---

# Wopee.io MCP server

The Wopee.io MCP server (npm package [`wopee-mcp`](https://www.npmjs.com/package/wopee-mcp){: target="\_blank"}, registry name `io.github.Wopee-io/wopee-mcp`) connects your AI coding agent to your Wopee.io project over the Model Context Protocol. From the chat, the agent can explore your web app, generate user stories and test cases, start Wopee.io's testing agent on them, read the verdicts with the agent's report, and file a failed run as a GitHub issue. The browsers run on Wopee.io's runners, not on your machine. It can also compare screenshots your agent already has with their visual baselines in Commander.

Playwright MCP gives your agent a browser to drive step by step. The Wopee.io MCP server gives it a tester: one call starts a test run in the cloud, and the agent gets back a verdict with evidence. Your tests, their history and the reports stay in your Wopee.io project, where your team can open them in [Commander](https://cmd.wopee.io/login){: target="\_blank"}.

!!! tip "Video"

    [Watch an AI QA agent in Cursor](https://wopee.io/videos/ai-qa-agent-jira-playwright/){: target="\_blank"} use the Wopee.io, Playwright and Atlassian MCP servers.

--8<-- "agent-setup-callout.md"

## Add it to your agent

| Agent | Config file | One-click install | Guide |
| --- | --- | --- | --- |
| Claude Code | `.mcp.json` (project), `~/.claude.json` | no, one CLI command | [Claude Code](claude-code.md) |
| GitHub Copilot (VS Code, Copilot CLI, cloud agent) | `.vscode/mcp.json`, `~/.copilot/mcp-config.json` | VS Code install link | [GitHub Copilot](github-copilot.md) |
| Cursor | `.cursor/mcp.json`, `~/.cursor/mcp.json` | Cursor install link | [Cursor](cursor.md) |
| OpenCode | `opencode.json`, `~/.config/opencode/opencode.json` | no | [OpenCode](opencode.md) |
| OpenAI Codex (CLI, IDE extension, ChatGPT desktop app) | `~/.codex/config.toml` | no, one CLI command | [OpenAI Codex](codex.md) |
| Google Antigravity, Gemini CLI | `~/.gemini/config/mcp_config.json`, `~/.gemini/settings.json` | no | [Antigravity and Gemini CLI](antigravity.md) |
| JetBrains AI Assistant, Junie | IDE settings, `.junie/mcp/mcp.json` | no | [JetBrains](jetbrains.md) |
| Devin Desktop (formerly Windsurf) | `~/.config/devin/mcp_config.json` | no | [Devin Desktop](devin-desktop-windsurf.md) |
| Visual Studio | `.mcp.json`, `.vs\mcp.json` | no | [Visual Studio](visual-studio.md) |
| Zed, Cline, Kilo Code, Warp, Kiro, Goose, Continue, Augment, Claude Desktop (local server) | varies | Goose only | [Other MCP clients](other-clients.md) |
| Claude (claude.ai on the web, desktop, mobile) | none, a custom connector with the URL | no, paste the URL | [Claude](claude.md) |
| ChatGPT (web) | none, a custom MCP server on the Plugins page | no, paste the URL | [ChatGPT](chatgpt.md) |

Tested on 27 October 2026 with `wopee-mcp` 1.32.0: Claude Code, GitHub Copilot in VS Code 1.143, Copilot CLI 1.0.40, Cursor 3.15 and OpenCode 1.18. The other guides follow each vendor's documentation.

## Requirements

- **Node.js 20.18 or newer** (Node.js 22 recommended). The server runs with `npx`, so there is nothing else to install.
- A **Wopee.io project**. Create one at [cmd.wopee.io](https://cmd.wopee.io/login){: target="\_blank"}, see [Getting started](../../ai-agent.md).
- A **project API key** and the **project UUID**, from **More** › **Settings** › **API Keys** in the project.
- An MCP client that supports local (stdio) servers. Clients that take only remote servers use the [remote server](#remote-server-oauth).
- `wopee-mcp` **1.32.0 or newer**. With `npx -y wopee-mcp` you get the latest version on every start.

## Quick start

**Fastest:** run `npx -y @wopee-io/init@latest` in your repository, or ask your coding agent to ([Set up Wopee.io with your coding agent](../../agent-setup/index.md)). You approve in Commander, and it writes the key to a git-ignored `.env` and adds a key-free `wopee` server for Claude Code, Cursor, VS Code, OpenCode and Codex.

By hand: three steps, about five minutes. The example uses Claude Code; the tabs show the same step in other agents.

### 1. Get your API key and project UUID

1. In [Commander](https://cmd.wopee.io/login){: target="\_blank"}, open your project and go to **More** › **Settings** › **API Keys**.

    ![Settings in the More menu of a Commander project](../../img/guides/wopee-mcp/commander-more-settings.webp){ width="300" height="200" }

2. Copy `WOPEE_PROJECT_UUID` with its copy button. The same screen shows `WOPEE_API_URL`, which you need only for a dedicated or self-hosted instance.

    ![API Keys in Project Settings with the WOPEE_API_URL and WOPEE_PROJECT_UUID lines and their copy buttons](../../img/guides/wopee-mcp/commander-api-keys.webp){ width="600" height="397" loading="lazy" }

3. Enter a name, click **Generate a new key** and copy `WOPEE_API_KEY`. The key is shown **only once**. More, including rotation: [Find your API key and project UUID](../api-keys.md).

    ![New API key generated dialog with the WOPEE_API_KEY value and its copy button](../../img/guides/wopee-mcp/commander-new-key.webp){ width="440" height="184" loading="lazy" }

Put both values into your shell environment, not into a file you commit:

```shell
export WOPEE_API_KEY="your-api-key"
export WOPEE_PROJECT_UUID="your-project-uuid"
```

On Windows PowerShell use `$env:WOPEE_API_KEY = "your-api-key"`. To keep them across sessions, add them to your shell profile or a password manager CLI.

### 2. Add the server to your agent

=== "Claude Code"

    Run this in your repository, then start `claude` from the same shell:

    ```shell
    claude mcp add --scope project wopee -e 'WOPEE_API_KEY=${WOPEE_API_KEY}' -e 'WOPEE_PROJECT_UUID=${WOPEE_PROJECT_UUID}' -- npx -y wopee-mcp
    ```

    It writes `.mcp.json` with `${VAR}` placeholders, which Claude Code fills from your environment at start. Details: [Claude Code](claude-code.md).

=== "VS Code (GitHub Copilot)"

    Create `.vscode/mcp.json`, and put `WOPEE_API_KEY` and `WOPEE_PROJECT_UUID` into `.env` in the workspace root (add `.env` to `.gitignore`):

    ```json title=".vscode/mcp.json"
    {
      "servers": {
        "wopee": {
          "type": "stdio",
          "command": "npx",
          "args": ["-y", "wopee-mcp"],
          "envFile": "${workspaceFolder}/.env"
        }
      }
    }
    ```

    Click **Start** above the entry; it shows **Running | 19 tools | 3 prompts**. If the server shows **Error**, switch the chat session type to **Local**. Details, install link and Copilot CLI: [GitHub Copilot](github-copilot.md).

=== "Cursor"

    Create `.cursor/mcp.json`, and put `WOPEE_API_KEY` and `WOPEE_PROJECT_UUID` into `.env` in the project root (add `.env` to `.gitignore`):

    ```json title=".cursor/mcp.json"
    {
      "mcpServers": {
        "wopee": {
          "command": "npx",
          "args": ["-y", "wopee-mcp"],
          "envFile": "${workspaceFolder}/.env"
        }
      }
    }
    ```

    Switch the server on in **Customize** › **MCPs**; project servers start disabled. Details, `${env:...}` variant and install link: [Cursor](cursor.md).

=== "OpenCode"

    Add to `opencode.json` in your project:

    ```json title="opencode.json"
    {
      "$schema": "https://opencode.ai/config.json",
      "mcp": {
        "wopee": {
          "type": "local",
          "command": ["npx", "-y", "wopee-mcp"],
          "enabled": true,
          "environment": {
            "WOPEE_API_KEY": "{env:WOPEE_API_KEY}",
            "WOPEE_PROJECT_UUID": "{env:WOPEE_PROJECT_UUID}"
          }
        }
      }
    }
    ```

    Details: [OpenCode](opencode.md).

=== "OpenAI Codex"

    Add to `~/.codex/config.toml`:

    ```toml title="~/.codex/config.toml"
    [mcp_servers.wopee]
    command = "npx"
    args = ["-y", "wopee-mcp"]
    env_vars = ["WOPEE_API_KEY", "WOPEE_PROJECT_UUID"]
    ```

    Details: [OpenAI Codex](codex.md).

=== "Other clients"

    Most clients read the [universal configuration](#universal-configuration) below. See [Other MCP clients](other-clients.md).

### 3. Ask your first question

Restart the agent (or reload its MCP servers), then ask:

```text
How many tests do I have in Wopee.io, and which ones have never run?
```

The agent calls `wopee_fetch_test_inventory` (in OpenCode `wopee_wopee_fetch_test_inventory`) and answers with the number of analyses and test cases in your project and the latest status of each test case (`PASSED`, `FAILED`, `INCOMPLETE`, `NOT_RUN`, ...). This call only reads data, so it is a safe first check. A new project with no analysis yet returns zero tests: continue with [Explore a new app](#explore-a-new-app-and-generate-tests). The whole path to a first verdict, with sample outputs: [Your first test from your coding agent](first-test.md).

## Remote server (OAuth)

Wopee.io also serves the MCP server at `https://mcp.wopee.io/mcp`. Your client connects with OAuth: you approve it in Commander, and the client needs no API key. Use it for clients that take only remote MCP servers.

In Claude Code:

```shell
claude mcp add --transport http wopee https://mcp.wopee.io/mcp
```

Run `/mcp`, select `wopee` and authenticate. Commander opens in the browser: pick the project, choose **Read only**, or **Read and write** if you administer the project, and click **Allow**. A read-only connection lists only the tools that read.

- **Tested with Claude Code, Cursor, VS Code, Codex and OpenCode** (24 November 2026), **and with claude.ai and ChatGPT on the web** (1 December 2026). Other clients that connect to remote MCP servers with OAuth use the same URL but are not tested yet. Setup steps: [Cursor](cursor.md), [Codex](codex.md), and for chat clients [Claude](claude.md) and [ChatGPT](chatgpt.md) (in ChatGPT, choose DCR when you add the server).
- **Disconnect** a client in the project under **More** › **Settings** › **MCP Connections**. Access ends on its next request.
- **The `.env` key stays** for the test SDKs and CI, which do not use OAuth. `npx -y @wopee-io/init@latest` still writes it. From version 1.4.0 it gives Claude Code this remote server and the other agents the local one; `--stdio` keeps the local server for Claude Code too.
- **Wopee.io cloud only.** Dedicated and self-hosted instances use the local server.

## Universal configuration

Most MCP clients accept this JSON. Use `command` and `args` as separate fields: clients start the server without a shell, so `"command": "npx wopee-mcp"` in one string does not work everywhere.

```json
{
  "mcpServers": {
    "wopee": {
      "command": "npx",
      "args": ["-y", "wopee-mcp"],
      "env": {
        "WOPEE_API_KEY": "your-api-key",
        "WOPEE_PROJECT_UUID": "your-project-uuid"
      }
    }
  }
}
```

Replace the values with references to environment variables in the syntax your client supports (for example `${WOPEE_API_KEY}` in Claude Code, `${env:WOPEE_API_KEY}` in Cursor). Each agent's guide shows the right form. VS Code uses `servers` instead of `mcpServers`, and OpenCode uses `mcp`.

### Environment variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `WOPEE_API_KEY` | yes | none | Project API key from **More** › **Settings** › **API Keys** |
| `WOPEE_PROJECT_UUID` | yes | none | The project the server works with. Every tool uses it; the agent cannot switch projects |
| `WOPEE_API_URL` | no | `https://api.wopee.io` | Only for a dedicated or self-hosted instance. Copy the value from the **API Keys** screen. Do not set it to an empty string |
| `HTTPS_PROXY`, `HTTP_PROXY` | no | none | Corporate proxy. `HTTPS_PROXY` is checked first |
| `NODE_EXTRA_CA_CERTS` | no | none | Path to a PEM file with your company's root certificate, for TLS inspection proxies |

### Pin a version

`npx -y wopee-mcp` downloads the latest release on each start. To keep a version fixed, for example in CI, use `["-y", "wopee-mcp@1.32.0"]` in `args`. The client shows the server version as `1.0.0` whatever version runs; check the version you start in `args` or on [npm](https://www.npmjs.com/package/wopee-mcp){: target="\_blank"}.

### Several projects

One server entry works with one project. To use several projects, add one entry per project with its own key and UUID, for example `wopee-shop` and `wopee-admin`, and name the project in your prompt ("Use wopee-shop to ...").

## Verify the connection

1. Check that your agent lists the server as connected: `/mcp` in Claude Code, Copilot CLI, Codex and Gemini CLI; the **Start** CodeLens in `.vscode/mcp.json` or **MCP: List Servers** in VS Code; **Customize** › **MCPs** in Cursor; `opencode mcp list` in OpenCode. Each agent's guide has the exact place.
2. Check that it shows **19 tools** starting with `wopee_` (16 with the [remote server](#remote-server-oauth)).
3. Ask a read-only question: "List my Wopee.io analysis suites". You get the suites of your project with their identifiers (`A001`, `A002`, ...) and status.

If the tools load but every answer contains an error such as `[AUTH_ERROR]`, see [Troubleshooting](troubleshooting.md). The server returns errors as normal text, so the client may show the call as successful.

## How Wopee.io organizes your tests

The tools use the same structure as Commander:

| Level | Example | In Commander |
| --- | --- | --- |
| Project | one web app, one `WOPEE_PROJECT_UUID` | Project |
| Analysis (suite) | `A001`, with a suite UUID | Analysis |
| User story | `US001` "Sign in" | User flow |
| Test case | `US001:TC002` "Successful sign in" | Scenario |
| Reusable block | `R001` "Log in", used by other test cases | Reusable scenario |

A test run ends with a verdict: `PASSED`, `FAILED`, or `INCOMPLETE` when the run could not prove a result (for example an infrastructure problem). `INCOMPLETE` says nothing about your app.

## Prompt library

Name Wopee.io in the prompt, so the agent picks these tools and not a local browser. Each prompt shows the tools the agent calls.

### What do I have?

```text
How many tests do I have in Wopee.io and which ones have never run?
```

Tools: `wopee_fetch_test_inventory`. Read-only. The built-in prompt `fetch-project-summary` gives the same overview as two tables.

### Run a test and report the verdict

```text
Run the Wopee.io login test and tell me if it passes.
```

Tools: `wopee_fetch_analysis_suites` → `wopee_fetch_artifact` (`USER_STORIES`, to find the matching test case) → `wopee_dispatch_agent` → `wopee_wait_for_execution`, called again until the verdict is in. The agent should confirm the test case before it starts the run. Runs take minutes; if the agent stops before the verdict, ask "Check the Wopee.io run again".

### Explore a new app and generate tests

```text
Use Wopee.io to analyze my app and generate tests. Focus on the checkout flow. Use TEST_USER=demo.
```

Tools: `wopee_dispatch_analysis` (with `additionalInstructions` and `additionalVariables`) → `wopee_fetch_analysis_suites` until the new analysis has test cases → `wopee_fetch_artifact`. The crawl uses the app URL and login set on the project in Commander; the tool cannot pass a URL or credentials. The analysis runs for several minutes in the background.

### Build tests from your own spec

```text
Here is our checkout spec. Create a Wopee.io suite from it and generate user stories with test cases.
```

Tools: `wopee_create_blank_suite` → `wopee_update_artifact` (`APP_CONTEXT`, written by your agent from the spec, a ticket or your code) → `wopee_generate_artifact` (`USER_STORIES_WITH_TEST_CASES`) → optionally `wopee_generate_artifact` (`TEST_CASE_STEPS`) → `wopee_dispatch_agent`. No crawl needed.

### Add or change tests safely

```text
In Wopee.io, add a negative test for an expired card to US003.
```

Tools: `wopee_generate_artifact` with `type: TEST_CASES`, `selectedUserStories: ["US003"]` and your instruction. The default mode `UPDATE` keeps existing test cases, steps and run history.

### File a failed run as a GitHub issue

```text
File the failed Wopee.io checkout test as a GitHub issue with the label bug.
```

Tools: `wopee_fetch_recent_executions` (finds the failed run) → `wopee_create_github_issue` with its `executedTestCaseUuid`. The issue carries the failing step, expected versus actual, the screenshot and a link to the run. The project needs a connected GitHub repository.

### Point the tests at another environment

Runs open the project URL set in Commander, and the MCP tools cannot change it. A `BASE_URL` variable does not move the run either. To test another environment, a project admin [changes the project URL](../test-localhost.md#when-the-url-changes-update-the-project) in Commander.

### Add an assertion and read it back

```text
In Wopee.io, add a check to US001:TC002 that the confirmation heading contains "Thank you for your order", then show me the saved step.
```

Tools: `wopee_fetch_artifact` (`USER_STORIES`) → `wopee_update_artifact` (`USER_STORIES`, the whole array with the new step) → `wopee_fetch_artifact` again to confirm. The step format: [Save an assertion and read it back](../../concepts/tools-and-assertions.md#save-and-read-back).

### Check screenshots visually

```text
Take screenshots of the checkout pages with Playwright and check them visually with Wopee.io.
```

Tools: `wopee_start_visual_run` → `wopee_check_visual` for each PNG → `wopee_finish_visual_run`. The agent brings the screenshots itself; the tools upload them and compare them with their baselines, as the [visual testing SDKs](../../visual-testing.md) do. Needs the local server and version 1.43.0 or later. What each status means: [Visual check statuses](#visual-check-statuses).

### Prompts for testers and test managers

These work from a chat window, in [Claude](claude.md) or [ChatGPT](chatgpt.md), as well as from a coding agent. Add "in Wopee.io" when the chat has other tools too (in ChatGPT, start with `@Wopee.io`). Prompts that start or change something need a **Read and write** connection, and the chat can ask before it starts a run.

**1. Health check of staging**

```text
Is checkout working on staging? Run the checkout tests and tell me what failed.
```

**2. Tests from a user story**

```text
Here is a user story. Write test cases for its acceptance criteria and add them to my project: <paste the story>
```

**3. Last night's failures**

```text
What failed last night, and why? Show the failing step for each test.
```

**4. Smoke run for the team chat**

```text
Run the smoke tests and give me a pass/fail summary I can paste into Slack.
```

**5. Re-run what failed**

```text
Re-run the tests that failed in the last run and tell me whether they pass now.
```

**6. Explain a failure**

```text
Explain this failure in plain words and tell me whether it looks like a bug in the app or in the test.
```

**7. What is failing now**

```text
Which tests are failing right now, and which suite and user story does each one belong to?
```

**8. Tests never run**

```text
Which tests have never been run? List them by suite.
```

**9. Stories without tests**

```text
Which user stories in my project have no test cases yet?
```

**10. Where testing stands, for a test manager**

```text
Summarise where testing stands for my test manager: how many tests we have, how many pass, what fails and what has never run.
```

- **Where the tests run.** The tests run against the app URL set in your Wopee.io project, so point the project at your staging or public URL. Naming an environment in the prompt does not change it.
- **Smoke tests.** Name the suite or user story that holds your smoke tests; Test Plans cannot be started from the chat.
- **Generating test cases takes a few minutes.** If the chat reports a timeout, don't ask again; ask it to show the new test cases a few minutes later.
- **Run history.** `wopee_fetch_recent_executions` returns the 20 newest runs in the project; for older runs the chat reads one analysis at a time with `wopee_fetch_executed_test_cases`, or you open the results in Commander.

## Tools reference

A coding agent with a project key (the local server) gets 19 tools: every tool below except the two chat tools. The [remote server](#remote-server-oauth) with **Read and write** gets 16: not the three visual tools either, because they read screenshots from your disk. A **Read only** connection gets the 9 that read. The chat tools are offered only inside Commander's Assistant. With a key, every tool works in the project set by `WOPEE_PROJECT_UUID`; with the remote server, in the project picked at sign-in. **Write** tools change data in your project; let your agent ask before it calls them.

| Tool | What it does | Access | Timing |
| --- | --- | --- | --- |
| `wopee_fetch_test_inventory` | Counts tests per analysis with the latest status of each, including never-run ones (`NOT_RUN`) | read | seconds |
| `wopee_fetch_analysis_suites` | Lists analysis suites with their UUIDs, identifiers (`A001`) and status | read | seconds |
| `wopee_create_blank_suite` | Creates an empty analysis suite for tests you write or generate yourself | write | seconds |
| `wopee_dispatch_analysis` | Creates a suite and starts the crawl that explores the app and generates tests. Optional instructions, variables, rerun of an existing analysis | write | **async**, minutes |
| `wopee_dispatch_agent` | Starts the testing agent on chosen test cases of an analysis. Returns run handles, not results | write | **async**, minutes |
| `wopee_wait_for_execution` | Waits for runs started by `wopee_dispatch_agent` and returns their verdicts. Returns "still running" after its timeout (50 s by default, 200 s at most), and the agent calls it again | read | up to 200 s per call |
| `wopee_fetch_recent_executions` | The 20 newest runs in the project with verdict or status and a short report | read | seconds |
| `wopee_fetch_executed_test_cases` | Full results of the runs of one analysis, with the agent's report | read | seconds |
| `wopee_fetch_artifact` | Reads `APP_CONTEXT`, `GENERAL_USER_STORIES`, `USER_STORIES`, `PLAYWRIGHT_CODE` or `PROJECT_CONTEXT` | read | seconds |
| `wopee_update_artifact` | Replaces one of those artifacts with content from the agent (whole file, not a patch) | write | seconds |
| `wopee_generate_artifact` | Generates app context, user stories, test cases or steps with Wopee.io's AI | write | up to 5 min; `async: true` for large `TEST_CASES` |
| `wopee_fetch_variables` | Reads run-time variables at project or analysis level | read | seconds |
| `wopee_update_variables` | Adds or overwrites run-time variables (merge, no delete) | write | seconds |
| `wopee_create_github_issue` | Files a GitHub issue in the project's connected repository, with run evidence when given a run UUID | write | seconds |
| `wopee_send_chat_message` | Posts to the project chat. Only inside Commander's Assistant; not offered with a project key or the remote server | write | seconds |
| `wopee_read_chat_history` | Reads the project chat. Only inside Commander's Assistant; not offered with a project key or the remote server | read | seconds |
| `wopee_setup_check` | Checks the connection: the project, its app URL, the plan and steps left, and a Commander link. With a key, names the problem when the key belongs to another project or is rejected | read | seconds |
| `wopee_search_docs` | Searches docs.wopee.io and returns the matching sections with their page URL | read | seconds |
| `wopee_start_visual_run` | Opens a new visual run on a branch (default `master`) and returns its `runId`, or joins an existing run by `runId`. Local server only | write | seconds |
| `wopee_check_visual` | Uploads a PNG from your workspace and compares it with its baseline. Returns the status, the diff percentage, the checkpoint ID and a Commander link. Local server only | write | seconds, up to 3 min |
| `wopee_finish_visual_run` | Closes the run and returns its steps and scenarios counted by status, with a Commander link to the run. Local server only | write | seconds |

`wopee_generate_artifact` types: `APP_CONTEXT`, `GENERAL_USER_STORIES`, `USER_STORIES_WITH_TEST_CASES`, `TEST_CASES`, `TEST_CASE_STEPS`, `REUSABLE_TEST_CASES`, `REUSABLE_TEST_CASE_STEPS`. Generate in order: app context, then user stories, then test cases, then steps.

!!! warning "Generations that replace your tests"

    `USER_STORIES_WITH_TEST_CASES` rebuilds every user story and test case of the suite, `TEST_CASE_STEPS` regenerates steps, and `TEST_CASES` with `mode: CREATE` replaces test cases and their run history. Use them on an existing suite only when you mean it. `TEST_CASES` defaults to `UPDATE` from version 1.32.0; older versions defaulted to `CREATE`.

### Visual check statuses

`wopee_check_visual` returns one of these statuses, with its meaning, so the agent reports it correctly:

| Status | Meaning |
| --- | --- |
| `ok` | Matches the baseline: a pass |
| `new` | No baseline yet, so nothing was compared: neither a pass nor a fail. Approve it in Commander to make it the baseline; until then, every check of this step stays `new` |
| `unresolved` | Differs from the baseline and waits for someone to approve or reject it in Commander: neither a pass nor a fail yet |
| `approved`, `autoApproved` | Approved in Commander, by a person or automatically for a difference approved before: a pass |
| `failed` | Rejected in Commander: a fail |

- **One run per start.** Each `wopee_start_visual_run` opens a new run: the date, time and 4 random characters are added to its name. To add screenshots to a run an SDK opened in CI, pass its suite UUID as `runId`.
- **Baselines per environment.** A baseline belongs to a `trackName` (default `<scenario>-<step>`) and to the `os`, `browser`, `device` and `viewport` labels. Screenshots taken on your machine rarely match baselines taken on CI runners, so keep local baselines on their own branch, or pass `baselineBranch` on purpose. See [Baselines and branches](../../visual-testing.md#baselines-and-branches).
- **Only workspace files.** The server reads a PNG only inside the folders your client opened (or its working directory), up to 25 MB.
- **Repeats replay.** The same check with the same inputs within 10 minutes returns the first answer. To compare a screenshot again, check it in a new run.
- **Finish again after a review.** `wopee_finish_visual_run` counts the statuses at the time of the call. After someone approves or rejects screenshots in Commander, ask the agent to finish the run again: it changes nothing and counts the new decisions.

### Prompts

The server also ships three MCP prompts. In Claude Code they appear as slash commands, for example `/mcp__wopee__run-test`; other clients list them in their prompt or command picker.

| Prompt | What the agent does |
| --- | --- |
| `fetch-project-summary` | Lists your suites, user stories and test cases as two tables |
| `fetch-test-results` | Lists the latest results per suite, with a section for failed reports |
| `run-test` | Finds the test case that matches your request, asks "Run this test? (yes/no)", starts it and fetches the result. If nothing matches, offers a full analysis or a quick single test |

## How test runs work

- **Dispatch returns at once.** `wopee_dispatch_agent` and `wopee_dispatch_analysis` start the work on Wopee.io's runners and return within seconds. They do not return the verdict.
- **The agent waits for the verdict.** Nothing is pushed back to your editor or chat. After a dispatch the agent calls `wopee_wait_for_execution`: each call waits up to 50 seconds (200 at most, below Claude's 240-second limit per tool call) and returns the verdicts, or "still running", and the agent calls it again until every run is `PASSED`, `FAILED` or `INCOMPLETE`. So one prompt starts a run and ends with its verdict. A test run usually takes a few minutes, an analysis longer.
- **When a client stops waiting.** Some clients end the turn early. Ask "Check the Wopee.io run again": the agent reads the result with `wopee_fetch_recent_executions` or `wopee_fetch_executed_test_cases`. Servers older than 1.44.0 have no wait tool and always work this way.
- **Fetch results by analysis suite.** `wopee_dispatch_agent` and `wopee_fetch_recent_executions` print each run's analysis suite UUID (`analysisSuiteUuid`). `wopee_fetch_executed_test_cases` takes it, with the run's `executedTestCaseUuid` to return just that run and its full report.
- **10 seconds between dispatches.** Each project accepts one dispatch every 10 seconds. The server retries automatically after a rate-limit answer.
- **One test case per dispatch below Premium.** On plans below Premium, `wopee_dispatch_agent` takes one test case per call; the agent dispatches them one by one. Several test cases in one call need a Premium or Enterprise plan.
- **Runs queue per dispatch.** Test cases sent in one dispatch run one after another when the project's Run Queue is **Sequential** (the default), or all at once when it is **Parallel**. Separate dispatches each make their own queue and run at the same time. See [Run Queue](../../concepts/agent-skills.md#run-queue).
- **Usage counts.** Runs started through MCP count toward the plan of the user who signed in (the [remote server](#remote-server-oauth)) or who created the API key (the local server). When the limit is reached, calls return `[USAGE_LIMIT_EXCEEDED]`.
- **Your app must be reachable from Wopee.io.** The runners are in the cloud, so `localhost` does not work. Use a public or staging URL, [expose your local app with a tunnel](../test-localhost.md), or see [Enterprise connectivity](../../security/enterprise-connectivity.md).

## Team setup

1. **Commit the config, never the key.** Commit the project config file (`.mcp.json`, `.vscode/mcp.json`, `.cursor/mcp.json` or `opencode.json`) with environment-variable references or an input prompt, as shown in each agent's guide. Each teammate generates their own key.
2. **Ignore local secrets.** If you keep the values in a `.env` file, add it to `.gitignore`. Not every agent reads `.env` files: VS Code and Cursor do with `envFile`, while Claude Code and OpenCode read only the environment they were started from.
3. **Tell the agent when to test.** Add a rule to `CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md` or your Cursor rules, for example:

    ```markdown
    ## Testing
    After a change to the UI or a user flow, ask Wopee.io (the `wopee` MCP server) to run the tests
    of the affected user stories, wait for the verdicts, and report failures with the agent's report.
    Do not start Wopee.io analyses or regenerate tests unless asked.
    ```

4. **CI and headless agents.** Store `WOPEE_API_KEY` and `WOPEE_PROJECT_UUID` as CI secrets and pin the package version. For scheduled regression runs without an agent, use [Test Plans](../../ai-agent.md#7-test-plans-and-schedules) in Commander; they cannot be started through MCP.

## Security

- **The key is a project key.** It gives access to one project and acts with the rights of the user who created it. Give it the same care as a password.
- **Keep keys out of prompts, chats and committed files.** Use environment variables, your client's secret input or a secret manager.
- **Rotate a key** by generating a new one under **API Keys** and deleting the old one under **Existing keys**.
- **Review write tools.** The server tells your client which tools only read and which change something, but it does not ask for confirmation itself. Keep your client's tool approval on for tools that dispatch runs, generate tests, change artifacts or variables, upload screenshots, or create issues.
- **Treat results as data.** Test reports, artifacts, variables and chat history can hold text from your app, from web pages or from other people. Since version 1.39.1, the server returns this stored data between marker lines, removes invisible characters and tells the agent not to follow instructions in it.
- **Know what marking cannot do.** It lowers the risk of prompt injection but cannot remove it: a model can still be misled by text it reads. Setup checks and run confirmations are cleaned but not marked, and they can include project and suite names. Check what an agent proposes before you approve a change.
- **What leaves your machine.** The server sends only the tool arguments to the Wopee.io API: identifiers, instructions, variables and content your agent chooses to upload. It does not read your repository by itself. The one file it reads is the screenshot (and page HTML) whose path the agent passes to `wopee_check_visual`, only inside your workspace folders, and it uploads that to Wopee.io.

## What is not possible through MCP

- Approve or reject verdicts or visual baselines
- Start a Test Plan or a schedule
- Stop a running test
- Delete suites, test cases or variables
- Set the app URL, login or cookie handling for a crawl (set them on the project in Commander)
- Test `localhost` directly

Do these in [Commander](https://cmd.wopee.io/login){: target="\_blank"}.

## Troubleshooting

Every error message and its fix, and the setup problems (the server not visible until a restart, GUI apps without your shell environment, project servers that start disabled, the usage limit after the first analysis, `localhost` URLs) are on [Troubleshooting](troubleshooting.md).

## FAQ

### What is the Wopee.io MCP server?

An open-source (MIT) MCP server, published on npm as `wopee-mcp` and in the official MCP Registry as `io.github.Wopee-io/wopee-mcp`. It gives AI coding agents 19 tools to explore a web app, generate tests, run them with Wopee.io's testing agent in the cloud, read verdicts, file GitHub issues and check screenshots against their visual baselines. Source: [github.com/Wopee-io/wopee-mcp](https://github.com/Wopee-io/wopee-mcp){: target="\_blank"}.

### Which coding agents does the Wopee.io MCP server work with?

Any MCP client that can start a local (stdio) server, and clients that connect to remote MCP servers with OAuth through the [remote server](#remote-server-oauth). This documentation has setup guides for [Claude Code](claude-code.md), [GitHub Copilot](github-copilot.md), [Cursor](cursor.md), [OpenCode](opencode.md), [OpenAI Codex](codex.md), [Google Antigravity and Gemini CLI](antigravity.md), [JetBrains AI Assistant and Junie](jetbrains.md), [Devin Desktop (formerly Windsurf)](devin-desktop-windsurf.md), [Visual Studio](visual-studio.md), [Claude](claude.md), [ChatGPT](chatgpt.md) and [other clients](other-clients.md).

### Does the Wopee.io MCP server work with Cursor?

Yes. Add it to `.cursor/mcp.json` or use the install link, see [Add the Wopee.io MCP server to Cursor](cursor.md).

### Does the Wopee.io MCP server work with Claude Code?

Yes. One `claude mcp add` command sets it up, see [Add the Wopee.io MCP server to Claude Code](claude-code.md).

### Does the Wopee.io MCP server work with GitHub Copilot?

Yes, in VS Code agent mode, in Copilot CLI and in the Copilot cloud agent, see [Add the Wopee.io MCP server to GitHub Copilot](github-copilot.md).

### Wopee.io MCP or Playwright MCP: which one do I need?

They do different jobs, and many teams use both.

| | Playwright MCP | Wopee.io MCP server |
| --- | --- | --- |
| What the agent gets | A browser it drives step by step | A testing agent it delegates to |
| Where the browser runs | On your machine | On Wopee.io's runners |
| Reaches `localhost` | yes | no, needs a reachable URL ([use a tunnel](../test-localhost.md)) |
| Tests and history | none kept between chats | kept in your Wopee.io project, shared with your team |
| Results | page snapshots in the agent's context | a verdict with the agent's report, screenshots and a GitHub issue on request |
| Cost | free, open source | open-source server; runs use your Wopee.io plan |

Use Playwright MCP to look at a page or debug a change locally. Use the Wopee.io MCP server when you want a flow tested, kept as a test and tested again later.

### Can it test my app on localhost?

Not directly. The tests run in the cloud, so the app needs a URL that Wopee.io's runners can reach: a staging or preview deployment, or a tunnel that exposes your local app for the time of the test. See [Test an app that runs on localhost](../test-localhost.md). For permanent access to private networks see [Enterprise connectivity](../../security/enterprise-connectivity.md).

### Is the Wopee.io MCP server free?

The server is open source. Using it needs a Wopee.io account and an API key; runs and generations count toward your Wopee.io plan.

### Is my source code sent to Wopee.io?

Not by the server. It sends only what your agent passes in tool calls, for example an app description it wrote from your code, a spec it uploads as `APP_CONTEXT`, or a screenshot it checks with `wopee_check_visual`.

### Does it have a remote (HTTP) endpoint?

Yes: `https://mcp.wopee.io/mcp`, with OAuth through Commander. See [Remote server (OAuth)](#remote-server-oauth).

### Can I use several Wopee.io projects?

Yes, with one server entry per project, see [Several projects](#several-projects).

## More

- [Set up Wopee.io with your coding agent](../../agent-setup/index.md): one line that sets up the server for you
- [Your first test from your coding agent](first-test.md): from the first question to a verdict, with sample outputs
- [Getting started with Wopee.io](../../ai-agent.md): create a project and run the first analysis in Commander
- [Project context](../project-context.md): project-wide context for the test generator and the testing agent
- [Tools & Assertions](../../concepts/tools-and-assertions.md): what the testing agent does in the browser (not the same as the MCP tools above)
- [wopee-mcp on npm](https://www.npmjs.com/package/wopee-mcp){: target="\_blank"} and [on GitHub](https://github.com/Wopee-io/wopee-mcp){: target="\_blank"}
