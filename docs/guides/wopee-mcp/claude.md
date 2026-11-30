---
title: Test your web app from Claude with the Wopee.io connector
description: "Add Wopee.io to Claude (claude.ai on the web, Claude Desktop, Claude mobile) as a custom connector: sign in, Read only or Read and write, first prompts, tool permissions, disconnect."
type: How-to
updated: 30 November 2026
---

# Test your web app from Claude

Add Wopee.io to Claude as a custom connector, then ask in plain words: "Is checkout working on staging?", "Write tests for this user story", "What failed last night, and why?". Wopee.io's testing agent runs the tests in the cloud, and the verdict comes back into the chat. You need no IDE or repository, and the sign-in creates no API key. What the server does: [Wopee.io MCP server](index.md).

!!! note "Not tested on a real account yet"

    This guide follows Claude's official connector documentation. The steps marked *(to verify)* have not been checked against `https://mcp.wopee.io/mcp` on a real Claude account yet, and the screenshots are still missing. If a step does not match what you see, write to [help@wopee.io](mailto:help@wopee.io).

## What you need

- A Wopee.io account on any plan (the free plan never expires) and a project. [Create a project](../../ai-agent.md) in [Commander](https://cmd.wopee.io/login){: target="\_blank"} if you have none yet.
- Your app on a public or staging URL. Wopee.io runs in the cloud, so `localhost` does not work ([options](../test-localhost.md)).
- A Claude account on any plan: Free (one custom connector), Pro, Max, Ultra, Team or Enterprise. On Team and Enterprise, an Owner adds the connector for the organization (on Enterprise also a member whose role can manage the organization's libraries), and each member then connects.

## Add the connector

=== "Web (claude.ai)"

    1. Open **Customize** › **Connectors** ([claude.ai/customize/connectors](https://claude.ai/customize/connectors){: target="\_blank"}).
    2. Select **Add**, then **Add custom connector**.
    3. Name it `Wopee.io`, paste the URL and click **Continue**:

        ```text
        https://mcp.wopee.io/mcp
        ```

    4. Keep the settings Claude marks **Detected** (OAuth client: **Use Claude's published identity**) *(to verify)*, then click **Add**.
    5. Click **Connect**. Commander opens.
    6. In a chat, select **+** and check that **Wopee.io** is on under **Connectors** (or **Plugins**).

=== "Desktop"

    Select **Customize** in the sidebar, then **Connectors** (if the sidebar shows **Plugins**, select **Plugins**). Then follow the web steps. The sign-in page opens in your browser. *(to verify)*

=== "Mobile"

    Add the connector on the web or in the desktop app. It is then available in Claude for iOS and Android the next time you sign in there. Adding custom connectors on mobile is in beta at Anthropic. *(to verify)*

=== "Team and Enterprise"

    1. An Owner opens **Organization settings** › **Connectors**, selects **Add**, then **Custom**, chooses **Web** if asked, and pastes `https://mcp.wopee.io/mcp`. If the dialog shows **Continue**, they click it, then **Add**.
    2. Each member then opens their connectors, finds **Wopee.io** (labelled custom) and clicks **Connect**.

    Owners can also set the tool permissions for everyone under the connector's **Tools** tab. *(to verify)*

## Sign in and pick the project

When you connect, Commander opens:

1. Sign in to Wopee.io.
2. Pick the project the connector works in.
3. Choose **Read only** or **Read and write**, then **Allow**.

**Running tests needs Read and write.** A Read only connection reads tests and results, and Claude does not get the tools that start runs or change tests. You can choose **Read and write** if you administer the project. To switch later, disconnect and connect again.

The connection works in one project. For another project, disconnect and connect again, and pick the other project. A second connector for the same URL may also work *(to verify)*.

## Allow the tools

Claude can ask for your approval before it calls a tool. Choose **Allow once**, or **Always allow** to skip the question for that tool from then on. Under the connector's **Tool permissions**, set **Always allow**, **Needs approval** or **Blocked** for each tool.

Wopee.io marks every tool as read or write. Reads (listing tests, fetching results) change nothing. Writes start runs or change tests in your project. A sensible setup: **Always allow** for reads, **Needs approval** for writes, so Claude asks before it starts a run. *(to verify: Claude's defaults per tool)*

## First prompts to try

Name Wopee.io in the prompt, so Claude uses the connector:

```text
How many tests do I have in Wopee.io, and which ones have never run?
```

```text
Is checkout working on staging? Run the Wopee.io checkout tests and tell me what failed.
```

```text
What failed last night in Wopee.io, and why? Show the failing step for each test.
```

Tests run against the app URL set in your Wopee.io project. Naming "staging" in the prompt does not change it; to test another environment, [change the project URL](../test-localhost.md#when-the-url-changes-update-the-project) in Commander.

A run takes a few minutes. Claude starts it and gets a run handle back, not the verdict. After a few minutes, ask "Check the Wopee.io run again". More prompts: [Prompts for testers and test managers](index.md#prompts-for-testers-and-test-managers).

## Disconnect

- In Claude: **Customize** › **Connectors**, open **Wopee.io** and disconnect or remove it.
- In Commander: in the project, **More** › **Settings** › **MCP Connections**. Access ends on the connector's next request.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Sign-in fails, or stops on a page from api.wopee.io that shows "invalid_client" or "Invalid client_id" | Remove the connector and add it again with the OAuth client **Register automatically** (under **Advanced** if the dialog shows it). *(to verify)* |
| The connector still shows **Connect** after you allow | Check that you clicked **Allow** in Commander and that the browser tab returned to Claude. Then connect again from **Customize** › **Connectors** |
| Claude can read results but cannot run tests | The connection is **Read only**. Disconnect and connect again with **Read and write** |
| You cannot add a second custom connector | Claude's Free plan allows one custom connector |
| **Add custom connector** is missing (Team or Enterprise) | Only Owners add custom connectors. Ask an Owner to add it under **Organization settings** › **Connectors** |
| The run fails to load the app | The app URL is `localhost` or a private address. Use a staging or public URL, see [Test an app that runs on localhost](../test-localhost.md) |
| Claude reports a started run but no verdict | Runs take minutes. Ask "Check the Wopee.io run again" |
| Tests start one after another, and the chat asks before each one | Below Premium, a run takes one test case, and each project accepts one run every 10 seconds. Approve each run, or let the chat remember your approval for `wopee_dispatch_agent` in this conversation |

All error messages: [Troubleshooting](troubleshooting.md#claude-and-chatgpt).

## FAQ

### Does Wopee.io work in claude.ai?

It should: add it as a custom connector with the URL `https://mcp.wopee.io/mcp`. The steps above follow Anthropic's documentation and are being verified on a real account.

### Does the sign-in create an API key?

The sign-in creates no API key. Claude holds an access token for the project you picked, and you can revoke it in Commander under **More** › **Settings** › **MCP Connections**.

### Why use Wopee.io instead of letting Claude click through my app?

Wopee.io keeps the tests, their run history, screenshots and verdicts in your project, where your team can open and share them, and the same tests run on a schedule or in CI.
