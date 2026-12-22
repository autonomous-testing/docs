---
title: Wopee.io MCP server for AI coding agents
description: Connect the Wopee.io MCP server (wopee-mcp) to Claude Code, GitHub Copilot, Cursor, OpenCode, Codex and other MCP clients. Quick start, all 20 tools, limits.
type: How-to
updated: 22 December 2026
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
| GitHub Copilot (VS Code, Copilot CLI, cloud agent) | `.mcp.json`, `~/.copilot/mcp-config.json` | no | [GitHub Copilot](github-copilot.md) |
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
- A **Wopee.io project**. Create one at [cmd.wopee.io](https://cmd.wopee.io/login){: target="\_blank"}, see the [Quickstart](../../ai-agent.md).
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

    Create `.mcp.json` in the workspace root. Copilot fills in the `${VAR:-}` references from the environment VS Code starts with:

    ```json title=".mcp.json"
    {
      "mcpServers": {
        "wopee": {
          "type": "stdio",
          "command": "npx",
          "args": ["-y", "wopee-mcp"],
          "env": {
            "WOPEE_API_KEY": "${WOPEE_API_KEY:-}",
            "WOPEE_PROJECT_UUID": "${WOPEE_PROJECT_UUID:-}"
          },
          "tools": ["*"]
        }
      }
    }
    ```

    Quit VS Code, then start it from the terminal with the variables (`code .`), or add the variables to your shell profile and start VS Code again. In a chat with **Copilot** selected in **Session Target**, check `wopee` in **Chat: Open Customizations** › **MCP Servers**. Details, the remote server and Copilot CLI: [GitHub Copilot](github-copilot.md).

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

The agent calls `wopee_fetch_test_inventory` (in OpenCode `wopee_wopee_fetch_test_inventory`) and answers with the number of analyses and test cases in your project and the latest status of each test case (`PASSED`, `FAILED`, `INCOMPLETE`, `NOT_RUN`, ...). This call only reads data, so it is a safe first check. A new project with no analysis yet returns zero tests: continue with [Explore a new app](prompt-library.md#explore-a-new-app-and-generate-tests). The whole path to a first verdict, with sample outputs: [Your first test from your coding agent](first-test.md).

## Watch it done

<div class="yt-facade"><a href="https://youtu.be/o-UNK8IBczs" data-yt="o-UNK8IBczs" data-title="MCP Server for Testing: Any AI Coding Agent"><img src="https://i.ytimg.com/vi/o-UNK8IBczs/hqdefault.jpg" alt="" width="480" height="360" loading="lazy"><span class="yt-facade__play">Play: the Wopee.io MCP server in an AI coding agent, 5:32</span></a></div>

The Wopee.io MCP server gives an AI coding agent a testing agent: connect it, then test from the chat. 5:32.
{ .wo-video-caption }

## Remote server (OAuth)

Wopee.io also serves the MCP server at `https://mcp.wopee.io/mcp`. Your client connects with OAuth: you approve it in Commander, and the client needs no API key. Use it for clients that take only remote MCP servers.

In Claude Code:

```shell
claude mcp add --transport http wopee https://mcp.wopee.io/mcp
```

Run `/mcp`, select `wopee` and authenticate. Commander opens in the browser: pick the project, choose **Read only**, or **Read and write** if you administer the project, and click **Allow**. A read-only connection lists only the tools that read.

- **Tested with Claude Code, Cursor, VS Code, Codex and OpenCode** (24 November 2026), **and with claude.ai and ChatGPT on the web** (1 December 2026, ChatGPT re-checked on 8 December 2026). Other clients that connect to remote MCP servers with OAuth use the same URL but are not tested yet. Setup steps: [Cursor](cursor.md), [Codex](codex.md), and for chat clients [Claude](claude.md) and [ChatGPT](chatgpt.md).
- **Disconnect** a client in the project under **More** › **Settings** › **MCP Connections**. Access ends on its next request.
- **The `.env` key stays** for the test SDKs and CI, which do not use OAuth. `npx -y @wopee-io/init@latest` still writes it. From version 1.4.0 it gives Claude Code this remote server and the other agents the local one; `--stdio` keeps the local server for Claude Code too.
- **Visual checks work here too.** The agent uploads each screenshot to the Wopee.io API first: [Visual checks over the remote server](tools-reference.md#visual-checks-over-the-remote-server).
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

Replace the values with references to environment variables in the syntax your client supports (for example `${WOPEE_API_KEY}` in Claude Code and GitHub Copilot, `${env:WOPEE_API_KEY}` in Cursor). Each agent's guide shows the right form. OpenCode uses `mcp` instead of `mcpServers`, and VS Code's older `.vscode/mcp.json` uses `servers`.

### Environment variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `WOPEE_API_KEY` | yes | none | Project API key from **More** › **Settings** › **API Keys** |
| `WOPEE_PROJECT_UUID` | yes | none | The project the server works with. Every tool uses it; the agent cannot switch projects |
| `WOPEE_API_URL` | no | `https://api.wopee.io` | Only for a dedicated or self-hosted instance. Copy the value from the **API Keys** screen. Do not set it to an empty string |
| `HTTPS_PROXY`, `HTTP_PROXY` | no | none | Corporate proxy. `HTTPS_PROXY` is checked first |
| `NODE_EXTRA_CA_CERTS` | no | none | Path to a PEM file with your company's root certificate, for TLS inspection proxies |
| `NODE_OPTIONS` | no | none | `--use-system-ca` makes Node.js trust the operating system's certificate store, for TLS inspection proxies without a PEM file. Node.js 22.15 or newer; see [Corporate proxy with TLS inspection](troubleshooting.md#corporate-proxy-with-tls-inspection) |

### Pin a version

`npx -y wopee-mcp` downloads the latest release on each start. To keep a version fixed, for example in CI, use `["-y", "wopee-mcp@1.32.0"]` in `args`. The client shows the server version as `1.0.0` whatever version runs; check the version you start in `args` or on [npm](https://www.npmjs.com/package/wopee-mcp){: target="\_blank"}.

### Several projects

One server entry works with one project. To use several projects, add one entry per project with its own key and UUID, for example `wopee-shop` and `wopee-admin`, and name the project in your prompt ("Use wopee-shop to ...").

## Verify the connection

1. Check that your agent lists the server as connected: `/mcp` in Claude Code, Copilot CLI, Codex and Gemini CLI; **Chat: Open Customizations** › **MCP Servers** or **MCP: List Servers** in VS Code; **Customize** › **MCPs** in Cursor; `opencode mcp list` in OpenCode. Each agent's guide has the exact place.
2. Check that it shows **20 tools** starting with `wopee_` (10 with a **Read only** connection to the [remote server](#remote-server-oauth)).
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

Prompts to paste into your agent, each with the tools it calls: list your tests, run a test and report the verdict, generate tests from an app or a spec, file a failed run as a GitHub issue, check screenshots visually. The page also has ten [prompts for testers and test managers](prompt-library.md#prompts-for-testers-and-test-managers){ #prompts-for-testers-and-test-managers }.

See the [Prompt library](prompt-library.md).

## Tools reference

A coding agent with a project key (the local server) gets 20 tools. The [remote server](#remote-server-oauth) with **Read and write** gets the same 20, and a **Read only** connection gets the 10 that read. The server also ships four MCP prompts.

Every tool with its access and timing: [Tools reference](tools-reference.md). The same page has the [visual check statuses](tools-reference.md#visual-check-statuses){ #visual-check-statuses } and the four [MCP prompts](tools-reference.md#prompts){ #prompts }.

## How test runs work

- **Dispatch returns at once.** `wopee_dispatch_agent` and `wopee_dispatch_analysis` start the work on Wopee.io's runners and return within seconds. They do not return the verdict.
- **The agent waits for the verdict.** Nothing is pushed back to your editor or chat. After a dispatch the agent calls `wopee_wait_for_execution`: each call waits up to 50 seconds by default and returns the verdicts, or "still running", and the agent calls it again until every run is `PASSED`, `FAILED` or `INCOMPLETE`. So one prompt starts a run and ends with its verdict. A test run usually takes a few minutes.
- **An analysis has its own wait.** After `wopee_dispatch_analysis` the agent calls `wopee_wait_for_analysis`. It returns when the tests are ready or the crawl failed. If the crawl waits for a person at a login, a code or a CAPTCHA, it returns at once with the Commander link. It needs `wopee-mcp` 1.51.0 or newer.
- **How long one call can wait.** `timeoutSeconds` goes up to 1200 on the local server from version 1.51.0, and up to 200 on the remote server, below Claude's 240-second limit per tool call. A client that stops after one or two calls does better with one long wait. The local server also reports progress to clients that ask for it.
- **When a client stops waiting.** Some clients end the turn early. Ask "Check the Wopee.io run again": the agent reads the result with `wopee_fetch_recent_executions` or `wopee_fetch_executed_test_cases`. Servers older than 1.44.0 have no wait tool and always work this way.
- **Fetch results by analysis suite.** `wopee_dispatch_agent` and `wopee_fetch_recent_executions` print each run's analysis suite UUID (`analysisSuiteUuid`). `wopee_fetch_executed_test_cases` takes it, with the run's `executedTestCaseUuid` to return just that run and its full report.
- **10 seconds between dispatches.** Each project accepts one dispatch every 10 seconds. The server retries automatically after a rate-limit answer.
- **Runs queue per dispatch.** Test cases sent in one dispatch run one after another when the project's Run Queue is **Sequential** (the default), or all at once when it is **Parallel**. Separate dispatches each make their own queue and run at the same time. See [Order and queue](../run-tests.md#order-and-queue).
- **Usage counts.** Runs started through MCP count toward the plan of the user who signed in (the [remote server](#remote-server-oauth)) or who created the API key (the local server). When the limit is reached, calls return `[USAGE_LIMIT_EXCEEDED]`.
- **Your app must be reachable from Wopee.io.** The runners are in the cloud, so `localhost` does not work. Use a public or staging URL, [expose your local app with a tunnel](../expose-local-app.md), or see [Enterprise connectivity](../../security/enterprise-connectivity.md).

## Team setup

1. **Commit the config, never the key.** Commit the project config file (`.mcp.json`, `.cursor/mcp.json` or `opencode.json`) with environment-variable references, as shown in each agent's guide. Claude Code and GitHub Copilot in VS Code share `.mcp.json`. Each teammate generates their own key.
2. **Ignore local secrets.** If you keep the values in a `.env` file, add it to `.gitignore`. Not every agent reads `.env` files: Cursor does with `envFile`, while Claude Code, GitHub Copilot and OpenCode read only the environment they were started from.
3. **Tell the agent when to test.** Add a rule to `CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md` or your Cursor rules, for example:

    ```markdown
    ## Testing
    After a change to the UI or a user flow, ask Wopee.io (the `wopee` MCP server) to run the tests
    of the affected user stories, wait for the verdicts, and report failures with the agent's report.
    Do not start Wopee.io analyses or regenerate tests unless asked.
    ```

4. **CI and headless agents.** Store `WOPEE_API_KEY` and `WOPEE_PROJECT_UUID` as CI secrets and pin the package version. For scheduled regression runs without an agent, use [Test Plans](../run-tests.md#test-plans) in Commander; they cannot be started through MCP.

## Security

- **The key is a project key.** It gives access to one project and acts with the rights of the user who created it. Give it the same care as a password.
- **Keep keys out of prompts, chats and committed files.** Use environment variables, your client's secret input or a secret manager.
- **Rotate a key** by generating a new one under **API Keys** and deleting the old one under **Existing keys**.
- **Review write tools.** The server tells your client which tools only read and which change something, but it does not ask for confirmation itself. Keep your client's tool approval on for tools that dispatch runs, generate tests, change artifacts or variables, upload screenshots, or create issues.
- **Treat results as data.** Test reports, artifacts, variables and chat history can hold text from your app, from web pages or from other people. Since version 1.39.1, the server returns this stored data between marker lines, removes invisible characters and tells the agent not to follow instructions in it.
- **Know what marking cannot do.** It lowers the risk of prompt injection but cannot remove it: a model can still be misled by text it reads. Setup checks and run confirmations are cleaned but not marked, and they can include project and suite names. Check what an agent proposes before you approve a change.
- **What leaves your machine.** The server sends only the tool arguments to the Wopee.io API: identifiers, instructions, variables and content your agent chooses to upload. It does not read your repository by itself. The one file the local server reads is the screenshot (and page HTML) whose path the agent passes to `wopee_check_visual`, only inside your workspace folders, and it uploads that to Wopee.io. The remote server reads no files: the agent uploads the screenshot itself.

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

An open-source (MIT) MCP server, published on npm as `wopee-mcp` and in the official MCP Registry as `io.github.Wopee-io/wopee-mcp`. It gives AI coding agents 20 tools to explore a web app, generate tests, run them with Wopee.io's testing agent in the cloud, read verdicts, file GitHub issues and check screenshots against their visual baselines. Source: [github.com/Wopee-io/wopee-mcp](https://github.com/Wopee-io/wopee-mcp){: target="\_blank"}.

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
| Reaches `localhost` | yes | no, needs a reachable URL ([use a tunnel](../expose-local-app.md)) |
| Tests and history | none kept between chats | kept in your Wopee.io project, shared with your team |
| Results | page snapshots in the agent's context | a verdict with the agent's report, screenshots and a GitHub issue on request |
| Cost | free, open source | open-source server; runs use your Wopee.io plan |

Use Playwright MCP to look at a page or debug a change locally. Use the Wopee.io MCP server when you want a flow tested, kept as a test and tested again later.

### Can it test my app on localhost?

Not directly. The tests run in the cloud, so the app needs a URL that Wopee.io's runners can reach: a staging or preview deployment, or a tunnel that exposes your local app for the time of the test. See [Expose a local app](../expose-local-app.md). For permanent access to private networks see [Enterprise connectivity](../../security/enterprise-connectivity.md).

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
- [Prompt library](prompt-library.md): prompts to paste, with the tools each one calls
- [Let a coding agent drive Wopee.io](agent-workflows.md): three end-to-end flows with their checkpoints: spec to tests, bug fix to retest, failed tests to issues
- [Issue trackers](issue-trackers/index.md): test a ticket and post the verdict back on it, with the recipe for [Jira](issue-trackers/jira.md)
- [Tools reference](tools-reference.md): every tool, the visual check statuses and the MCP prompts
- [Quickstart](../../ai-agent.md): create a project and run the first analysis in Commander
- [Project context](../project-context.md): project-wide context for the test generator and the testing agent
- [Tools & Assertions](../../concepts/tools-and-assertions.md): what the testing agent does in the browser (not the same as the MCP tools)
- [wopee-mcp on npm](https://www.npmjs.com/package/wopee-mcp){: target="\_blank"} and [on GitHub](https://github.com/Wopee-io/wopee-mcp){: target="\_blank"}
