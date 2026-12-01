---
title: Test your web app from ChatGPT with the Wopee.io MCP server
description: "Add Wopee.io to ChatGPT as a custom MCP server from the Plugins page: plans, sign-in, Read only or Read and write, confirmation before runs, first prompts, disconnect."
type: How-to
updated: 30 November 2026
---

# Test your web app from ChatGPT

Add Wopee.io to ChatGPT as a custom MCP server, then ask in plain words: "Is checkout working on staging?", "Write tests for this user story", "What failed last night, and why?". Wopee.io's testing agent runs the tests in the cloud, and the verdict comes back into the chat. ChatGPT asks before it starts a run. You need no IDE or repository, and the sign-in creates no API key. What the server does: [Wopee.io MCP server](index.md).

!!! note "Not tested on a real account yet"

    ChatGPT sign-in to `https://mcp.wopee.io/mcp` does not work yet; we are fixing it and this page will say when it does. This guide follows OpenAI's official documentation, and the steps marked *(to verify)* have not been checked on a real ChatGPT account yet. Screenshots follow after verification.

For the ChatGPT desktop app with Codex, see [OpenAI Codex](codex.md): it uses the Codex configuration and the local server.

## What you need

- A Wopee.io account on any plan (the free plan never expires) and a project. [Create a project](../../ai-agent.md) in [Commander](https://cmd.wopee.io/login){: target="\_blank"} if you have none yet.
- Your app on a public or staging URL. Wopee.io runs in the cloud, so `localhost` does not work ([options](../test-localhost.md)).
- A ChatGPT plan that allows custom MCP servers. OpenAI documents full MCP support, with write actions, for **Business** and **Enterprise/Edu**, and read/fetch actions for **Pro**. Running tests needs write actions. Other plans are not documented. *(to verify)*
- On Business and Enterprise/Edu, an admin turns on **Create plugins with MCPs** in the workspace settings. On Business, admins and owners create the plugin; Enterprise/Edu can allow selected members. *(to verify)*

## Add the server

Adding a custom MCP server works on the web only, not in the mobile apps.

1. Open **Plugins** ([chatgpt.com/plugins](https://chatgpt.com/plugins){: target="\_blank"}).
2. Select the plus button, then **Add custom MCP server**.
3. Name it `Wopee.io` and paste the URL:

    ```text
    https://mcp.wopee.io/mcp
    ```

4. Set authentication to **OAuth**.
5. Select **I understand and want to continue**, then **Create as a plugin**.
6. Install the plugin. ChatGPT opens the Wopee.io sign-in. *(to verify)*

To use it in a conversation, type `@` in the prompt box and pick **Wopee.io**. *(to verify: the exact labels, and whether the plugin also works in the desktop and mobile apps once added)*

## Sign in and pick the project

When you install the plugin, Commander opens *(to verify)*:

1. Sign in to Wopee.io.
2. Pick the project the plugin works in.
3. Choose **Read only** or **Read and write**, then **Allow**.

**Running tests needs Read and write.** A Read only connection reads tests and results, and ChatGPT does not get the tools that start runs or change tests. You can choose **Read and write** if you administer the project. To switch later, disconnect and connect again.

## ChatGPT asks before a run

Wopee.io marks every tool as read or write. ChatGPT runs read tools, such as listing tests or fetching results, straight away. Tools without the read-only mark count as write actions, and ChatGPT asks you to confirm each call, for example before `wopee_dispatch_agent` starts a run. You can remember the choice for a tool for the rest of the conversation; a new conversation asks again. *(to verify: the dialog and its options)*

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

Tests run against the app URL set in your Wopee.io project. Naming "staging" in the prompt does not change it; to test another environment, [change the project URL](../test-localhost.md#when-the-url-changes-update-the-project) in Commander.

A run takes a few minutes. ChatGPT starts it and gets a run handle back, not the verdict. After a few minutes, ask "@Wopee.io Check the run again" (type `@` and pick **Wopee.io**). More prompts: [Prompts for testers and test managers](index.md#prompts-for-testers-and-test-managers).

## Disconnect

- In ChatGPT: open **Plugins**, select **Wopee.io** and disconnect or remove it. *(to verify)*
- In Commander: in the project, **More** › **Settings** › **MCP Connections**. Access ends on the plugin's next request.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Sign-in fails, or stops on a page from api.wopee.io that shows "invalid_client" or "Invalid client_id" | ChatGPT sign-in does not work yet; we are fixing it. Write to [help@wopee.io](mailto:help@wopee.io) |
| **Add custom MCP server** is missing | Your plan or workspace does not allow custom MCP servers, an admin has not turned on **Create plugins with MCPs**, you are a Business member (only admins and owners add servers), or you are in the mobile app (web only) |
| ChatGPT can read results but cannot run tests | The connection is **Read only**, or your plan allows read/fetch actions only (Pro). Reconnect with **Read and write** on a plan with write actions |
| The run fails to load the app | The app URL is `localhost` or a private address. Use a staging or public URL, see [Test an app that runs on localhost](../test-localhost.md) |
| ChatGPT reports a started run but no verdict | Runs take minutes. Ask "@Wopee.io Check the run again" |
| Tests start one after another, and the chat asks before each one | Below Premium, a run takes one test case, and each project accepts one run every 10 seconds. Approve each run, or let the chat remember your approval for `wopee_dispatch_agent` in this conversation |

All error messages: [Troubleshooting](troubleshooting.md#claude-and-chatgpt).

## FAQ

### Does the Wopee.io MCP server work in ChatGPT on the web?

It connects as a custom MCP server from the Plugins page, but sign-in does not work yet. We are fixing it; this page will say when it does.

### Does the sign-in create an API key?

The sign-in creates no API key. ChatGPT holds an access token for the project you picked, and you can revoke it in Commander under **More** › **Settings** › **MCP Connections**.

### Why use Wopee.io instead of letting ChatGPT click through my app?

Wopee.io keeps the tests, their run history, screenshots and verdicts in your project, where your team can open and share them, and the same tests run on a schedule or in CI.
