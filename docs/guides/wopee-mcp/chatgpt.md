---
title: Test your web app from ChatGPT with the Wopee.io MCP server
description: "Add Wopee.io to ChatGPT as a custom MCP server from the Plugins page: plans, Dynamic Client Registration (DCR) sign-in, icon, Read only or Read and write, when ChatGPT asks before a run, first prompts, disconnect."
type: How-to
updated: 8 December 2026
---

# Test your web app from ChatGPT

Add Wopee.io to ChatGPT as a custom MCP server, then ask in plain words: "Is checkout working on staging?", "Write tests for this user story", "What failed last night, and why?". Wopee.io's testing agent runs the tests in the cloud, and the verdict comes back into the chat. You choose whether ChatGPT asks before it starts a run. You need no IDE or repository, and the sign-in creates no API key. What the server does: [Wopee.io MCP server](index.md).

!!! note "Checked on ChatGPT Plus; choose DCR when you add the server"

    The web steps were checked against `https://mcp.wopee.io/mcp` on ChatGPT Plus on 1 December 2026, from sign-in to a run and its verdict. Until we support ChatGPT's default sign-in method, set **Registration method** to **Dynamic Client Registration (DCR)** when you add the server (step 5 below). Steps marked *(to verify)* follow OpenAI's documentation and have not been checked on a real account yet.

For the ChatGPT desktop app with Codex, see [OpenAI Codex](codex.md): it uses the Codex configuration and the local server.

## What you need

- A Wopee.io account on any plan (the free plan never expires) and a project. [Create a project](../../ai-agent.md) in [Commander](https://cmd.wopee.io/login){: target="\_blank"} if you have none yet.
- Your app on a public or staging URL. Wopee.io runs in the cloud, so `localhost` does not work ([options](../test-localhost.md)).
- A ChatGPT plan that allows custom MCP servers. **Plus** works, including running tests (checked on 1 December 2026). OpenAI documents full MCP support, with write actions, for **Business** and **Enterprise/Edu**, and read/fetch actions for **Pro**. Go and Free are not checked. *(to verify)*
- On Business and Enterprise/Edu, an admin turns on **Create plugins with MCPs** in the workspace settings. On Business, admins and owners create the plugin; Enterprise/Edu can allow selected members. *(to verify)*

## Add the server

Adding a custom MCP server works on the web only, not in the mobile apps.

1. Open **Plugins** ([chatgpt.com/plugins](https://chatgpt.com/plugins){: target="\_blank"}).
2. Select **Add**, then **Add custom MCP server**.
3. Optional: under **Icon**, upload the [Wopee.io icon](https://wopee.io/img/icon-512.png){: target="\_blank"} (PNG, 512 x 512 px, 9 KB). ChatGPT does not take the icon from the server; without one it shows a generic icon.
4. Name it `Wopee.io`, keep **Server URL** selected and paste the URL:

    ```text
    https://mcp.wopee.io/mcp
    ```

5. Keep **Authentication** on **OAuth**. Open **Advanced OAuth settings** and set **Registration method** to **Dynamic Client Registration (DCR)**. ChatGPT fills in the endpoints it found on the server; leave them as they are. The default, **Client Identifier Metadata Document (CIMD)**, does not work with Wopee.io yet.
6. Select **I understand and want to continue**, then **Create as a plugin**.
7. In the dialog that follows, select **Connect Wopee.io**. Commander opens.

To use it in a conversation, open the plugin under **Plugins** and select **Try in chat**, or type `@` in the prompt box and pick **Wopee.io** *(to verify: the `@` mention, and whether the plugin also works in the desktop and mobile apps)*.

## Sign in and pick the project

When you connect, Commander opens:

1. Sign in to Wopee.io.
2. Pick the project the plugin works in. The list shows the projects you are a member of; type part of the name or the project UUID to find one.
3. Choose **Read only** or **Read and write**, then **Allow**.

Commander shows a warning that the app registered itself, so anyone could have chosen its name. That is how DCR works: continue if you started the connection from ChatGPT just now.

**Running tests needs Read and write.** A Read only connection reads tests and results, and Wopee.io refuses runs and changes. If you switch from Read and write to Read only, ChatGPT may still offer the run tool; Wopee.io refuses the call and ChatGPT asks you to reconnect. You can choose **Read and write** if you administer the project. To switch later, disconnect and connect again.

## Choose when ChatGPT asks

Wopee.io marks every tool as read or write, and none of its tools deletes anything. A new plugin starts with the permission **Allow low-risk**, and with it ChatGPT started a run (`wopee_dispatch_agent`) without asking. To be asked before runs, open **Settings** › **Plugins** › **Wopee.io** › **Permission** and choose **Allow read-only tools**: reads run without asking, and before a run ChatGPT asks "Allow ChatGPT to use Wopee.io?" with **Allow once**, **Always allow** or **Deny**. **Always ask** also asks before every read, and **Allow all tools** never asks.

## First prompts to try

Type `@`, pick **Wopee.io**, then paste the rest of the prompt. ChatGPT uses an app only in the message that mentions it.

```text
@Wopee.io How many tests do I have, and which ones have never run?
```

```text
@Wopee.io Is checkout working on staging? Run the checkout tests and tell me what failed.
```

```text
@Wopee.io What failed last night, and why? Show the failing step for each test.
```

Tests run against the app URL set in your Wopee.io project. Naming "staging" in the prompt does not change it; to test another environment, [change the project URL](../expose-local-app.md#when-the-url-changes-update-the-project) in Commander.

A run takes a few minutes. ChatGPT starts it, then waits for the verdict with **Wait for run results** (`wopee_wait_for_execution`), so the same conversation ends with the result. If ChatGPT stops before the verdict, ask "@Wopee.io Check the run again" (type `@` and pick **Wopee.io**). More prompts: [Prompts for testers and test managers](prompt-library.md#prompts-for-testers-and-test-managers).

## Disconnect

- In ChatGPT: **Settings** › **Plugins**, open **Wopee.io**, then **Uninstall**.
- In Commander: in the project, **More** › **Settings** › **MCP Connections**. Access ends on the plugin's next request.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Sign-in fails, or stops on a page from api.wopee.io that shows "invalid_client" or "Invalid client_id" | The plugin uses ChatGPT's default registration method (CIMD). Remove the plugin, add it again and set **Registration method** to **Dynamic Client Registration (DCR)** under **Advanced OAuth settings** |
| The plugin shows a generic icon | Upload the [Wopee.io icon](https://wopee.io/img/icon-512.png){: target="\_blank"} under **Icon** when you add the server |
| ChatGPT starts runs without asking | The plugin's permission is **Allow low-risk**. Choose a stricter one under **Settings** › **Plugins** › **Wopee.io** |
| **Add custom MCP server** is missing | Your plan or workspace does not allow custom MCP servers, an admin has not turned on **Create plugins with MCPs**, you are a Business member (only admins and owners add servers), or you are in the mobile app (web only) |
| ChatGPT can read results but cannot run tests | The connection is **Read only**, or your plan allows read/fetch actions only (Pro). Reconnect with **Read and write** on a plan with write actions |
| The run fails to load the app | The app URL is `localhost` or a private address. Use a staging or public URL, see [Test an app that runs on localhost](../test-localhost.md) |
| ChatGPT reports a started run but no verdict | Runs take minutes and ChatGPT may stop waiting. Ask "@Wopee.io Check the run again" |
| Tests start one after another, and the chat asks before each one | Each project accepts one run every 10 seconds. Approve each run, or let the chat remember your approval for `wopee_dispatch_agent` in this conversation |

All error messages: [Troubleshooting](troubleshooting.md#claude-and-chatgpt).

## FAQ

### Does the Wopee.io MCP server work in ChatGPT on the web?

Yes, as a custom MCP server from the Plugins page. It was checked on ChatGPT Plus on 1 December 2026, from sign-in to a run and its verdict. Until we support ChatGPT's default sign-in method, choose **Dynamic Client Registration (DCR)** when you add the server.

### Does the sign-in create an API key?

The sign-in creates no API key. ChatGPT holds an access token for the project you picked, and you can revoke it in Commander under **More** › **Settings** › **MCP Connections**.

### Why use Wopee.io instead of letting ChatGPT click through my app?

Wopee.io keeps the tests, their run history, screenshots and verdicts in your project, where your team can open and share them, and the same tests run on a schedule or in CI.

## Next

- [Prompt library](prompt-library.md): prompts to paste, with the tools each one calls
- [Tools reference](tools-reference.md): every tool and what it does
- [Troubleshooting](troubleshooting.md): every error message and its fix
- [Your first test from your coding agent](first-test.md): from the first question to a verdict
