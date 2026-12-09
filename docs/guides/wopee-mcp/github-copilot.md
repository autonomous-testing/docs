---
title: Add the Wopee.io MCP server to GitHub Copilot
description: "Set up the Wopee.io MCP server in GitHub Copilot: VS Code (.mcp.json or the Copilot user config, remote server or an API key from an environment variable), Copilot CLI (copilot mcp add) and the cloud agent. Verify, enable the tools."
type: How-to
updated: 9 December 2026
---

# Add the Wopee.io MCP server to GitHub Copilot

Connect GitHub Copilot to your Wopee.io project, so it can generate tests, run them with Wopee.io's testing agent and read the verdicts. This page covers Copilot in **VS Code** (agent mode), **Copilot CLI** and the **Copilot cloud agent**. For Copilot in Visual Studio see [Visual Studio](visual-studio.md); for JetBrains IDEs see [JetBrains](jetbrains.md). What the server does: [Wopee.io MCP server](index.md).

The VS Code steps follow the VS Code documentation for VS Code 1.150 (December 2026), checked on 9 December 2026. The remote server was tested with VS Code on 24 November 2026. The Copilot CLI setup was tested on 27 October 2026 with `wopee-mcp` 1.32.0 and Copilot CLI 1.0.40; on 9 December 2026, Copilot CLI 1.0.104 loaded a workspace `.mcp.json` in the format below and filled in its `${VAR}` references. The cloud agent follows GitHub's documentation.

--8<-- "agent-setup-callout.md"

## VS Code (agent mode)

There are two ways to connect:

- **Remote server** (recommended): Copilot connects to `https://mcp.wopee.io/mcp` and you sign in once in the browser. No API key and no Node.js. Wopee.io cloud only.
- **Local server**: Copilot starts `wopee-mcp` with `npx`, with the API key from an environment variable. Use it for a dedicated or self-hosted Wopee.io instance, or for the visual check tools, which read screenshots from your disk. It needs Node.js 20.18 or newer, and `WOPEE_API_KEY` and `WOPEE_PROJECT_UUID` from **More** › **Settings** › **API Keys** in your project ([how](../api-keys.md)).

Copilot chats in VS Code read the server from `.mcp.json` in the workspace root, or from your Copilot user configuration. Both use a top-level `mcpServers` object. Still on `.vscode/mcp.json` with `servers`? See [Older setups](#older-setups).

### Connect the remote server

Create `.mcp.json` in the workspace root:

```json title=".mcp.json"
{
  "mcpServers": {
    "wopee": {
      "type": "http",
      "url": "https://mcp.wopee.io/mcp"
    }
  }
}
```

Then sign in:

1. In the Chat view, select **Copilot** in the **Session Target** dropdown.
2. Run **Chat: Open Customizations** from the Command Palette and select **MCP Servers**.
3. Open the ellipsis (**...**) menu next to `wopee` and select **Authenticate**.
4. Commander opens in the browser. Sign in, pick the project, choose **Read only**, or **Read and write** if you administer the project, and click **Allow**. Running tests needs **Read and write**: a read-only connection lists only the tools that read.

One sign-in connects one project. More about the remote server: [Remote server (OAuth)](index.md#remote-server-oauth).

### Run the server locally with an API key

1. Put the two values into the environment VS Code starts with. On macOS and Linux, add them to your shell profile, for example `~/.zshrc` or `~/.bashrc`:

    ```shell
    export WOPEE_API_KEY="your-api-key"
    export WOPEE_PROJECT_UUID="your-project-uuid"
    ```

    On Windows, set them as user environment variables in PowerShell:

    ```powershell
    setx WOPEE_API_KEY "your-api-key"
    setx WOPEE_PROJECT_UUID "your-project-uuid"
    ```

2. Quit VS Code and start it again. Closing the window is not enough. VS Code reads the variables when it starts. On macOS and Linux it reads your shell profile also when you start it from the Dock or the app menu. On Windows, start it from the Start menu, not from a terminal that was open before `setx`.
3. Create `.mcp.json` in the workspace root:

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

Copilot replaces `${WOPEE_API_KEY:-}` and `${WOPEE_PROJECT_UUID:-}` with the values from the environment VS Code started with. Keep the `:-`: when a variable isn't set, Copilot passes a plain `${WOPEE_API_KEY}` to the server as literal text, which the server then sends as the key. With `:-` the value is empty, and the server falls back to a `.env` file in the folder it runs in and to `~/.config/wopee/credentials.json`. The file holds the references, not the key, so you can commit it; each teammate sets their own variables. Claude Code reads the same `.mcp.json`, so one entry serves both.

- Use `${NAME}`, not `${env:NAME}`. The `${env:...}` form belongs to the older `.vscode/mcp.json`.
- Do not add `envFile` or `inputs`. Copilot chats do not support them, and VS Code does not offer a prompt or a secret store for this file.
- Never write the key itself into `.mcp.json`.

Servers from `.mcp.json` start only in a trusted workspace. In Restricted Mode they do not start.

### Add the server for all your workspaces

To use the server in every workspace, add it to your Copilot user configuration instead. For the local server, first set the two variables and restart VS Code, as in steps 1 and 2 of [Run the server locally with an API key](#run-the-server-locally-with-an-api-key).

1. With **Copilot** selected in the **Session Target** dropdown, run **Chat: Open Customizations**, select **MCP Servers** and select **Add Server** (**+**) in the **User** group. Or run **MCP: Add Server**.
2. For the remote server, choose **HTTP (HTTP or Server-Sent Events)** and enter `https://mcp.wopee.io/mcp`. For the local server, choose **Command (stdio)** and enter `npx -y wopee-mcp`.
3. Enter `wopee` as the server ID.
4. Select **Global**, then **Copilot Global**.
5. Local server only: select `wopee` in **MCP Servers** and add two environment variables, `WOPEE_API_KEY` with the value `${WOPEE_API_KEY:-}` and `WOPEE_PROJECT_UUID` with the value `${WOPEE_PROJECT_UUID:-}`. Enter the references, not the values. Select **Save**.

Copilot CLI reads the same user file.

### VS Code MCP config file location

| Scope | File | Use it for |
| --- | --- | --- |
| Workspace | `.mcp.json` in the workspace root | Sharing the server with your team through git |
| User | `~/.copilot/mcp-config.json`, or `$COPILOT_HOME/mcp-config.json` when `COPILOT_HOME` is set | All your workspaces on this machine, and Copilot CLI |

Both files use `mcpServers`. To open the JSON of a server, select it in **Chat: Open Customizations** › **MCP Servers** and select **Other Properties**.

### Verify the Wopee.io MCP server is connected

1. In the Chat view, select **Copilot** in the **Session Target** dropdown, and **Agent** as the agent.
2. Run **Chat: Open Customizations** and select **MCP Servers**. Check that `wopee` is listed and its toggle is on.
3. If the server does not run, open the ellipsis (**...**) menu next to `wopee` and choose **Start Server**. With the remote server, choose **Authenticate** when VS Code offers it.
4. If the server does not start, choose **Show Output**. The Output view opens with the server's log, which shows why it stopped.

The same actions are in **MCP: List Servers** in the Command Palette: select `wopee`. After you change `.mcp.json`, choose **Stop Server** and then **Start Server**. After you change the environment variables, quit VS Code and start it again.

### Allow the tools

The first time Copilot calls a Wopee.io tool, it asks for approval. To stop the prompts for this chat, open the dropdown next to **Allow in this Session** and choose **Allow Tools from wopee-mcp in this Session**.

![Copilot Chat asks to run the wopee tool Fetch test inventory, with Allow in this Session and Skip](../../img/guides/wopee-mcp/vscode-allow-tool.webp){ width="1100" height="639" loading="lazy" }

Test runs are asynchronous. Copilot may stop polling after about 45 seconds, before the verdict is in. Ask "Check the result now" to continue.

![After "Check the sort test result now", Copilot reports that the sort test passed](../../img/guides/wopee-mcp/vscode-test-passed.webp){ width="1100" height="299" loading="lazy" }
### See and enable the Wopee.io tools

Checked on 9 December 2026 against the VS Code documentation for VS Code 1.150 (December 2026). VS Code moved the tools list in recent releases, so if your screen differs, search the Command Palette for the command names below.

Chats in VS Code run in a harness, which you pick in the **Session Target** dropdown in the chat input. New chats use **Copilot**. **Local** is deprecated and will be removed in February 2027. Pick **Agent** as the agent, so Copilot can start runs and change tests.

In a **Copilot** session:

1. Select **Open Customizations** in the title bar of the Chat view, or run **Chat: Open Customizations** from the Command Palette.
2. Select **MCP Servers**. Check that `wopee` is listed and its toggle is on. If it is off, turn it on.
3. Select **Tools** to see the tool groups the agent can choose from. Select a group to turn it on, or expand it to turn single tools on or off.

In a **Local** session, select **Configure Tools** in the chat input and select the `wopee` server or its tools. If the chat reports **Cannot have more than 128 tools per request**, deselect tools or servers you do not need.

To point Copilot at one tool, type `#` in the chat input and select the tool from the list.

### Ask Copilot to list the Wopee.io tools

If you cannot find the tools in the UI, ask Copilot in the chat. Copilot answers from the tools it is given in this chat:

```text
List the Wopee.io tools you can use in this chat. For each one, give its name and one sentence on what it does. Do not call any tool.
```

With the local server, Copilot lists 19 tools whose names start with `wopee_`, for example `wopee_setup_check`, `wopee_fetch_test_inventory`, `wopee_dispatch_agent` and `wopee_wait_for_execution`. All of them: [Tools reference](tools-reference.md). If Copilot lists none, or only its own browser tools, the Wopee.io tools are not available in this chat: check the server and the tools above, then start a new chat.

A list is not a call. To check that the tools reach your project, ask:

```text
Run wopee_setup_check and tell me which Wopee.io project you are connected to.
```

### Older setups: .vscode/mcp.json and Local { #older-setups }

Earlier versions of this page used `.vscode/mcp.json` with `servers` and `envFile`. VS Code 1.150 calls that file the format of the **Local** harness, which is deprecated and will be removed in February 2027. A **Copilot** chat does not read `.vscode/mcp.json` itself. VS Code forwards its servers to the chat, but without `envFile`, and not at all when a server uses `${input:...}`. The Wopee.io tools are then missing, or the server has no key.

To move a workspace to the current format:

1. Set the two variables and create `.mcp.json` as in [Run the server locally with an API key](#run-the-server-locally-with-an-api-key), or use the [remote server](#connect-the-remote-server).
2. Delete the `wopee` entry from `.vscode/mcp.json`, or the whole file if `wopee` was its only server. Keep `.env` if your test SDKs or CI read it.
3. Start a new Copilot chat and [verify the server](#verify-the-wopeeio-mcp-server-is-connected).

**Chat: Open Customizations** › **Migrations** lists the old entry under **Needs manual review**, because `envFile` does not migrate automatically. The **Install in VS Code** link and `code --add-mcp` write the same older format to your VS Code user profile, so this page no longer uses them. Until February 2027 you can still select **Local** in the **Session Target** dropdown, where `.vscode/mcp.json` works as before, with the **Start** CodeLens above the entry.

## Copilot CLI

### Add with the Copilot CLI

```shell
copilot mcp add wopee --env 'WOPEE_API_KEY=${WOPEE_API_KEY:-}' --env 'WOPEE_PROJECT_UUID=${WOPEE_PROJECT_UUID:-}' -- npx -y wopee-mcp
```

Or run `/mcp add` in a session and fill in the form (Ctrl+S saves).

### Copilot CLI MCP config file location

| Scope | File |
| --- | --- |
| User | `~/.copilot/mcp-config.json` |
| Project | `.mcp.json` (from the current folder up to the repository root) or `.github/mcp.json`; loaded only in trusted folders |

Copilot CLI asks whether you trust a folder the first time you start `copilot` in it. To trust a folder without that prompt, for example before using `-p`, add its path to `trustedFolders` in `~/.copilot/config.json`. In a folder that is not trusted, Copilot CLI skips the project file and prints one warning line, `Skipped workspace MCP servers (.mcp.json) because the folder ... is not trusted`.

Copilot CLI does not read `.vscode/mcp.json`. The user file looks like this:

```json title="~/.copilot/mcp-config.json"
{
  "mcpServers": {
    "wopee": {
      "type": "local",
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

`${VAR}` is replaced from the environment Copilot CLI runs in, so the key stays out of the file.

### Verify in Copilot CLI

Run `/mcp` or `/mcp show wopee` in a session, or `copilot mcp list` in the terminal. `copilot mcp list` also shows a workspace `.mcp.json`, for example the one [Claude Code](claude-code.md) writes.

### Non-interactive mode (copilot -p)

In `-p` mode, Copilot CLI loads a workspace `.mcp.json` only when the folder is trusted: there is no trust prompt in `-p` mode, so trust the folder first (see above). Add `--allow-tool='wopee'` to skip the approval prompts for the server's tools:

```shell
copilot -p "How many tests do I have in Wopee.io?" --allow-tool='wopee'
```

Without trusting the folder, pass the file explicitly with `--additional-mcp-config @.mcp.json`. Tested on 9 December 2026 with Copilot CLI 1.0.124.

## Copilot cloud agent

The Copilot cloud agent (the agent that works on issues and pull requests on github.com) can use the Wopee.io MCP server too.

1. In the repository, open **Settings** › **Copilot** › **MCP servers**.
2. Paste the configuration and click **Save MCP configuration**:

    ```json
    {
      "mcpServers": {
        "wopee": {
          "type": "local",
          "command": "npx",
          "args": ["-y", "wopee-mcp"],
          "tools": ["*"],
          "env": {
            "WOPEE_API_KEY": "$COPILOT_MCP_WOPEE_API_KEY",
            "WOPEE_PROJECT_UUID": "$COPILOT_MCP_WOPEE_PROJECT_UUID"
          }
        }
      }
    }
    ```

3. Add `COPILOT_MCP_WOPEE_API_KEY` and `COPILOT_MCP_WOPEE_PROJECT_UUID` as the repository's agent secrets (or variables, for the UUID). Only secrets whose names start with `COPILOT_MCP_` are passed to MCP servers.

`tools` is required here; `["*"]` allows all tools. To allow only reading, list the read tools, for example `["wopee_fetch_test_inventory", "wopee_fetch_recent_executions", "wopee_fetch_executed_test_cases"]`. The cloud agent uses MCP tools only, so the server's prompts are not available, and it calls tools without asking you first. The cloud agent also has Playwright MCP enabled by default: name Wopee.io in the task so it uses the Wopee.io tools for testing.

## First prompt to try

In Copilot Chat (agent mode) or Copilot CLI:

```text
How many tests do I have in Wopee.io, and which ones have never run?
```

Copilot calls `wopee_fetch_test_inventory` and lists the analyses and test cases in your project with their latest status. More prompts: [Prompt library](prompt-library.md).

## Watch it done

<div class="yt-facade"><a href="https://youtu.be/MfiBBTm3Hj4" data-yt="MfiBBTm3Hj4" data-title="GitHub Copilot MCP for Testing (VS Code Agent Mode)"><img src="https://i.ytimg.com/vi/MfiBBTm3Hj4/hqdefault.jpg" alt="" width="480" height="360" loading="lazy"><span class="yt-facade__play">Play: GitHub Copilot with the Wopee.io MCP server, 5:03</span></a></div>

GitHub Copilot in VS Code agent mode gets the Wopee.io MCP server as its testing agent, from the setup to a test run. 5:03.
{ .wo-video-caption }

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The server does not appear in a Copilot chat in VS Code | Check that `.mcp.json` is in the workspace root, uses `mcpServers` (not `servers`) and is valid JSON, and that the workspace is trusted. Check **Chat: Open Customizations** › **MCP Servers** |
| VS Code shows **Error** next to the server and it does not start | Choose **Show Output** in the server's ellipsis (**...**) menu: the log shows the cause. `spawn npx ENOENT` means VS Code does not find Node.js, see [Troubleshooting](troubleshooting.md#error-messages). Still on `.vscode/mcp.json`? Move to `.mcp.json`: [Older setups](#older-setups) |
| `Wopee.io is not connected: no WOPEE_API_KEY ...` | VS Code was started without the variables. Check that a new terminal has them, then quit VS Code and start it again, or quit it and start it from that terminal with `code .`. With Copilot CLI, export the variables before `copilot` |
| A server with `envFile` or `${input:...}` is missing in a Copilot chat, or has no key | Expected: Copilot chats do not support them. Use `.mcp.json` with `${VAR}` references: [Older setups](#older-setups) |
| Copilot reports the run as started but no verdict | Runs take minutes and Copilot may stop polling after about 45 seconds. Ask "Check the result now" |
| Copilot CLI does not use the Wopee.io tools from `.mcp.json`, or `-p` finds no `wopee` tools | The folder is not trusted: look for `Skipped workspace MCP servers (.mcp.json) because the folder ... is not trusted`. Trust the folder when `copilot` asks, or add it to `trustedFolders` in `~/.copilot/config.json`. In `-p` mode you can also pass the file: `--additional-mcp-config @.mcp.json --allow-tool='wopee'` |
| Copilot does not use the tools | Use **Agent**, name Wopee.io in the prompt, and check that the `wopee` tools are on: [See and enable the Wopee.io tools](#see-and-enable-the-wopeeio-tools). To check what Copilot sees, [ask it to list the Wopee.io tools](#ask-copilot-to-list-the-wopeeio-tools) |
| Copilot CLI ignores `.vscode/mcp.json` | Expected. Use `~/.copilot/mcp-config.json`, `.mcp.json` or `.github/mcp.json` |
| `unable to get local issuer certificate` behind a corporate proxy | Add `"NODE_OPTIONS": "--use-system-ca"` to the `env` of the `wopee` entry (Node.js 22.15 or newer), then restart the server. Details and other Node.js versions: [Corporate proxy with TLS inspection](troubleshooting.md#corporate-proxy-with-tls-inspection) |
| Cloud agent: authentication errors | Check the secret names start with `COPILOT_MCP_` and match the names in the configuration |

All error messages and their fixes: [Troubleshooting](troubleshooting.md).

## FAQ

### How do I add an MCP server to GitHub Copilot in VS Code?

Add it to `.mcp.json` in the workspace root under `mcpServers`, or to your Copilot user configuration with **MCP: Add Server** and **Global** › **Copilot Global**. Then check it in **Chat: Open Customizations** › **MCP Servers** and use a Copilot chat with **Agent**.

### Where is the GitHub Copilot MCP config file?

In VS Code and Copilot CLI: `.mcp.json` in the workspace or repository, and `~/.copilot/mcp-config.json` for your user. Copilot CLI also reads `.github/mcp.json`. VS Code's `.vscode/mcp.json` is the older format of the deprecated Local harness. For the cloud agent: the repository's **Settings** › **Copilot** › **MCP servers**.

### Can GitHub Copilot run end-to-end tests with MCP?

Yes. With the Wopee.io MCP server, Copilot starts Wopee.io's testing agent on your test cases, waits for the verdicts and reads the agent's report. The browsers run in the cloud.

## Next

- [Prompt library](prompt-library.md): prompts to paste, with the tools each one calls
- [Tools reference](tools-reference.md): every tool and what it does
- [Troubleshooting](troubleshooting.md): every error message and its fix
- [Your first test from your coding agent](first-test.md): from the first question to a verdict
