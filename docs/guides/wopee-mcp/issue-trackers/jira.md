---
title: Test a Jira ticket with the Atlassian MCP server
description: "Let Claude Code, Cursor or Codex read a Jira work item via the Atlassian MCP server, test its acceptance criteria with Wopee.io and post the verdict back."
type: How-to
updated: 18 December 2026
---

# Test a Jira ticket

Ask your coding agent to test a Jira work item. It reads the acceptance criteria through the Atlassian MCP server, runs one Wopee.io test per criterion in a real browser, and posts the verdict on the same work item: a results comment, the screenshots, a label and a status.

This page follows the [recipe for every tracker](index.md) and adds what is specific to Jira. It covers Jira Cloud. For Jira Data Center see [Jira Data Center](#jira-data-center).

Prefer to watch first? [Test Jira issues with AI: Claude Code + Wopee.io MCP](https://youtu.be/L0QHaeMGdz8?utm_source=docs&utm_medium=referral&utm_campaign=integrations-ticketing&utm_content=jira-docs-video){: target="\_blank"} (8:47) shows the whole loop.

Atlassian facts and tool names on this page were checked against Atlassian's documentation on 15 Dec 2026. Atlassian changes them often, so follow the links when something does not match.

## What lands on the work item

- **A comment** with the count ("2 of 3 acceptance criteria passed"), where it was tested, one row per criterion and a link to each run in Commander.
- **The screenshots**, as attachments: the failing step of a failed run, or the last screen of a passed run.
- **A label**: `wopee-passed` or `wopee-failed`.
- **A status**: "QA passed" or "QA failed", when your workflow has them.

The agent does not close the work item, and it does not edit an older results comment.

## Prerequisites

Everything in the [general prerequisites](index.md#prerequisites), and:

- **Jira Cloud** and an account that can read the work item, comment on it, edit its labels, add attachments and move it.
- **The Atlassian MCP server allowed for your organization.** An organization admin controls which AI tools and domains may connect ([Control Atlassian MCP server settings](https://support.atlassian.com/security-and-access-policies/docs/control-atlassian-rovo-mcp-server-settings/){: target="\_blank"}).
- **The statuses "QA passed" and "QA failed" in the work item's workflow**, or your own names for them in the prompt.
- **Node.js 20 or newer**, only if you attach screenshots with the [script](#attach-the-screenshots).

## Connect both MCP servers

The Atlassian MCP server (Atlassian also calls it the Atlassian Rovo MCP server) is at this URL ([Get started](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/getting-started-with-the-atlassian-remote-mcp-server/){: target="\_blank"}):

```text
https://mcp.atlassian.com/v2/mcp
```

For this recipe, add `?tools=all`. The loop uses tools that the plain URL does not list directly, see [Primary and deferred tools](#primary-and-deferred-tools).

=== "Claude Code"

    ```shell
    claude mcp add --transport http atlassian "https://mcp.atlassian.com/v2/mcp?tools=all"
    claude mcp add --transport http wopee https://mcp.wopee.io/mcp
    ```

    Run `/mcp`, then select each server and sign in. For Wopee.io, pick the project and choose **Read and write**. The local Wopee.io server with an API key: [Claude Code](../claude-code.md).

=== "Cursor"

    Add both servers to `.cursor/mcp.json`:

    ```json title=".cursor/mcp.json"
    {
      "mcpServers": {
        "atlassian": {
          "url": "https://mcp.atlassian.com/v2/mcp?tools=all"
        },
        "wopee": {
          "url": "https://mcp.wopee.io/mcp"
        }
      }
    }
    ```

    Open **Customize** › **MCPs**, switch both servers on and sign in to each. Atlassian's page also has an **Add to Cursor** link and a Cursor Marketplace plugin. More: [Cursor](../cursor.md).

=== "OpenAI Codex"

    ```shell
    codex mcp add atlassian --url "https://mcp.atlassian.com/v2/mcp?tools=all"
    codex mcp add wopee --url https://mcp.wopee.io/mcp
    codex mcp login atlassian
    codex mcp login wopee
    ```

    Then start a new Codex session. More: [OpenAI Codex](../codex.md).

Check the connection before the first run:

```text
Run wopee_setup_check and tell me the project and its app URL. Then read Jira work item DEMO-42 and list its acceptance criteria. Do not change anything.
```

### v1, v2 and 1 March 2027

- **v2 is the current endpoint.** Atlassian's setup pages use `https://mcp.atlassian.com/v2/mcp`.
- **On 1 March 2027, v1 changes.** Atlassian says that from that day existing use of v1 automatically starts to expose and use the v2 tools. Clients that are not compatible must clear their cached `clientIds` or `.well-known` credentials to keep signing in.
- **Sign in again after you switch.** v2 is a separate OAuth resource, so v1 credentials do not carry over.
- **Token configurations stay on v1.** Atlassian's upgrade commands for Claude Code and Codex skip a server entry that sends a bearer or basic token in its headers and leave it on v1. Change such an entry by hand.

Source: [How to upgrade from Atlassian MCP v1 to v2](https://support.atlassian.com/atlassian-ai-gateway/docs/how-to-upgrade-from-atlassian-rovo-mcp-v1-to-atlassian-rovo-mcp-v2/){: target="\_blank"}.

### Primary and deferred tools

With the plain v2 URL, the agent sees only the tools Atlassian marks as **Primary**, plus `discover`, `executeRead` and `executeWrite`. Every other tool is deferred: the agent finds it with `discover` and runs it through `executeRead` or `executeWrite`. With `?tools=all`, the server lists every tool directly ([Supported tools](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/supported-tools/){: target="\_blank"}).

Of the tools in this recipe, `listJiraIssueTransitions`, `uploadAttachmentToJiraIssue` and `createJiraIssueRemoteIssueLink` are not Primary (as of 15 Dec 2026). Either connect with `?tools=all`, or let the agent call `discover` and then `executeRead` or `executeWrite`.

### Sign-in options

| Option | When | Notes |
| --- | --- | --- |
| OAuth 2.1 in the browser | The default for a person in a coding agent | You act with your own Jira permissions |
| API token | Only if an organization admin turned it on | A personal token goes in a `Basic` header, a service account API key in a `Bearer` header. Some tools may be missing, and the agent must pass the site's `cloudId` itself ([Configure authentication via API token](https://support.atlassian.com/atlassian-ai-gateway/docs/configure-authentication-via-api-token/){: target="\_blank"}) |
| Service account with OAuth 2.0 client credentials | CI and scheduled jobs, with no person signing in | An organization admin creates the service account and its credentials. v2 only. Works only on the sites granted to the account ([Authenticate with a service account](https://support.atlassian.com/atlassian-ai-gateway/docs/authenticate-with-a-service-account/){: target="\_blank"}) |

Never put a token into a prompt or a committed file.

## The prompt

With the skill from [Wopee-io/jira-qa-loop](https://github.com/Wopee-io/jira-qa-loop){: target="\_blank"} in your repository, one sentence is enough. Copy its `skills/jira-qa-loop` folder into `.claude/skills/` for Claude Code.

```text
Test DEMO-42 with Wopee.io and post the result on the ticket.
```

In an agent without the skill, paste the whole procedure. Replace the key, the URL and the status names:

```text
Test Jira work item DEMO-42 with Wopee.io and post the result on the work item. The app is deployed at https://staging.example.com.

1. Read the work item. Take the acceptance criteria and any test data from its description. If it has no acceptance criteria, stop and tell me.
2. Run wopee_setup_check. If the project's app URL is not the app above, stop and ask me.
3. In Wopee.io, add the work item as one user story named "DEMO-42 <summary>", with one test case per acceptance criterion named "DEMO-42 AC1: <title>", "DEMO-42 AC2: <title>" and so on. The title is two to five words in the style of a film title that say what the criterion checks, for example "DEMO-42 AC1: The Vanishing Delivery Fee". Read the USER_STORIES artifact first and keep every existing user story in what you save. In each test case give the objective (quote the criterion), the preconditions, the steps and the expected result, with the exact values from the work item. Write what the work item asks for, not what the app does today.
4. Start the runs with wopee_dispatch_agent, then call wopee_wait_for_execution again until every run has a verdict. Never report a verdict before the run has one.
5. Download each run's screenshot right away and attach the file to the work item, named DEMO-42-run-<first 8 characters of the run UUID>.jpg.
6. Add one new comment in Markdown: a line with the count ("2 of 3 acceptance criteria passed"), where it was tested, and a table with the criterion, the verdict and one sentence on what you saw. Link each run in Commander (runUrl) and name the attached files. Do not paste a screenshotUrl. Do not edit an older comment.
7. If everything passed, set the label wopee-passed and move the work item to "QA passed". Otherwise set wopee-failed and move it to "QA failed". Remove the other of the two labels and keep every other label. If the status is not available, leave the status and say so in the comment.

Do not close the work item or move it to Done. A run that ended INCOMPLETE or was flagged by a verdict gate is not a pass: report it as it is.
```

## The tool chain

Atlassian tool names are the v2 names, as of 15 Dec 2026.

| Step | Server | Tool | What happens |
| --- | --- | --- | --- |
| 1 | Atlassian | `getJiraIssue` | Reads the work item with its description |
| 2 | Wopee.io | `wopee_setup_check` | Names the project and its app URL |
| 3 | Wopee.io | `wopee_fetch_analysis_suites`, `wopee_fetch_artifact` (`USER_STORIES`), `wopee_update_artifact` (`USER_STORIES`) | Adds the work item as one user story with one test case per criterion, and keeps the existing stories |
| 4 | Wopee.io | `wopee_dispatch_agent`, then `wopee_wait_for_execution` | Starts the runs and waits for every verdict, see [Wait for the results](index.md#wait-for-the-results) |
| 5 | Atlassian or a script | `uploadAttachmentToJiraIssue`, or `attach-run-evidence.mjs` | Attaches each run's screenshot, see [Attach the screenshots](#attach-the-screenshots) |
| 6 | Atlassian | `addOrEditJiraIssueComment` | Adds the results comment |
| 7 | Atlassian | `editJiraIssue` | Sets the label |
| 8 | Atlassian | `listJiraIssueTransitions`, then `transitionJiraIssue` | Finds the transition to "QA passed" or "QA failed" and moves the work item |

Optional, only when you ask: `createJiraIssueRemoteIssueLink` adds the Commander run as a web link on the work item, and `createJiraIssue` files a bug, see [File failures](#file-failures).

!!! note "Older tool names"

    The example skill names two tools as `addCommentToJiraIssue` and `getTransitionsForJiraIssue`. Atlassian's v2 tool list has `addOrEditJiraIssueComment` and `listJiraIssueTransitions` in their place. The agent uses the names its own tool list shows.

## Attach the screenshots

A Wopee.io screenshot link works for 1 hour, so the picture must be copied onto the work item. There are two ways.

### With the Atlassian tool

`uploadAttachmentToJiraIssue` attaches one local file to a work item. In the tool's description on 15 Dec 2026 it works in two calls: the first call takes the absolute path of the file and returns an upload command, the agent runs that command in your shell and gets a file ID, and the second call attaches that file to the work item. So the agent first downloads the JPEG from `screenshotUrl` to a local file, and it needs a shell. The tool is deferred on the plain v2 URL.

### With the script

The example repository has a script that downloads the screenshots from Wopee.io and uploads them through the Jira REST API. It needs no Atlassian MCP tool, but it needs a Jira API token and a Wopee.io project API key in a git-ignored `.env`:

```text title=".env"
WOPEE_API_URL=https://api.wopee.io
WOPEE_API_KEY=
WOPEE_PROJECT_UUID=
JIRA_SITE=yourteam.atlassian.net
JIRA_EMAIL=
JIRA_API_TOKEN=
```

```shell
node --env-file=.env scripts/attach-run-evidence.mjs --issue DEMO-42 --runs <executedTestCaseUuid>,<executedTestCaseUuid>
```

It takes up to 20 runs in one call and prints, per run, the attached file name, the Commander link and the failing step. The files are named `DEMO-42-run-<first 8 characters of the run UUID>.jpg`. To try it without touching Jira, add `--dry-run --out shots`: it only downloads the screenshots into the `shots` folder.

Create the Jira API token under **Security** › **API tokens** at [id.atlassian.com](https://id.atlassian.com){: target="\_blank"}, and the Wopee.io key under **More** › **Settings** › **API Keys** ([how](../../api-keys.md)).

## Comment template

`addOrEditJiraIssueComment` takes Markdown by default (`contentFormat: markdown`), and HTML with `contentFormat: html` (the tool's schema on 15 Dec 2026). The template is Markdown:

```markdown
**Wopee.io: 2 of 3 acceptance criteria passed**

Tested on https://staging.example.com.

| Acceptance criterion | Verdict | What the agent saw |
| --- | --- | --- |
| AC1: A valid promo code lowers the total | Passed | FREESHIP took 2.99 off and the total showed 14.45 |
| AC2: An expired code shows an error | Passed | "This code has expired" appeared and the total did not change |
| AC3: The discount is shown on the confirmation page | Failed | The confirmation page listed no discount line |

Runs in Commander: [AC1](<runUrl>), [AC2](<runUrl>), [AC3](<runUrl>)
Screenshots attached: DEMO-42-run-6aa44018.jpg, DEMO-42-run-0c91d2e7.jpg, DEMO-42-run-b7f3a955.jpg
```

The rules are the [same for every tracker](index.md#comment-template): the count first, one row per criterion, the run link, the file names, no `screenshotUrl`, and a new comment for every round.

### Who can see the comment

- **Leave `commentVisibility` out for a normal comment.** The parameter restricts a comment to a Jira group or role. Group and role names differ per site.
- **On Jira Service Management, the comment is visible to the customer.** The tool's schema on 15 Dec 2026 says that `commentVisibility` does not make a comment internal there. For an internal note, the agent sets `jsmCommentType: "internalNote"`.
- **Check your own tool list.** Ask the agent to show the input schema of `addOrEditJiraIssueComment` before the first run on a service project. A [community report](https://community.developer.atlassian.com/t/mcp-tool-addcommenttojiraissue-cannot-create-or-update-public-comments/102309){: target="\_blank"} from August 2026 describes a client that could not post an unrestricted comment with the older tool. It has no confirmed resolution.

## Status and labels

| Result | Label | Status |
| --- | --- | --- |
| Every run `PASSED` | `wopee-passed` | "QA passed" |
| Anything else | `wopee-failed` | "QA failed" |

- **`editJiraIssue` sets the whole label list.** The tool replaces the labels with the list it gets. The agent reads the current labels with `getJiraIssue`, removes the other result label, adds the new one and sends the full list.
- **Statuses come from your workflow.** `listJiraIssueTransitions` returns the transitions the work item can take now, for your account. If none leads to "QA passed" or "QA failed", the agent leaves the status and says so in the comment. A Jira admin adds the statuses to the workflow.
- **The agent stops at "QA passed".** It does not move the work item to Done unless you ask.

## File failures

A failed criterion is reported in the results comment. To get a separate bug, ask after you read the comment:

```text
File a Jira bug for the failed criterion AC3 of DEMO-42 in the same project and link it to DEMO-42. Use the failing step, expected versus actual, and the run link.
```

The agent calls `createJiraIssue`, and `createJiraIssueLink` for the link between the two work items (deferred on the plain v2 URL). Check first whether the failure is a bug in the app or a problem in the test: [Read your first results](../../../first-green-test/read-your-first-results.md).

## Re-run by ticket key

After the fix is deployed:

```text
Re-test DEMO-42 with Wopee.io and post the result on the ticket.
```

The agent finds the user story whose name starts with `DEMO-42`, runs its test cases again, adds a new comment, swaps the label and moves the status. Details: [Re-run by ticket key](index.md#re-run-by-ticket-key).

## Limits and access

- **IP allowlists.** If your organization uses an IP allowlist, requests through the Atlassian MCP server must come from an allowed address, with OAuth 2.1 and with an API token. IP allowlists need a Premium or Enterprise plan, and an organization admin sets them per app, for example for Jira ([Specify IP addresses for app access](https://support.atlassian.com/security-and-access-policies/docs/specify-ip-addresses-for-product-access/){: target="\_blank"}).
- **Rate limits.** The Atlassian pages linked here state no rate limits for the MCP server (checked on 15 Dec 2026), so this page gives none.
- **Wopee.io limits.** A project accepts one dispatch every 10 seconds, and runs use steps from your plan. See [How test runs work](../index.md#how-test-runs-work).

## Jira Data Center

The setup on this page is for Jira Cloud. For Jira Data Center, the community project [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian){: target="\_blank"} supports Jira Server and Data Center 8.14 or newer with a personal access token. It is not an Atlassian product, its tool names differ from the ones on this page, and this recipe was not run with it. The Wopee.io side of the loop stays the same.

## Xray and Zephyr

The loop writes to the Jira work item only: a comment, attachments, a label and a status. It does not create test executions or results in Xray or Zephyr.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The agent says it has no tool to attach a file, list transitions or add a web link | The tool is deferred. Connect with `https://mcp.atlassian.com/v2/mcp?tools=all`, or ask the agent to use `discover` and then `executeRead` or `executeWrite` |
| The Atlassian server asks you to sign in again after the switch to v2 | Expected. v1 credentials do not carry over to v2 |
| A Claude Code or Codex entry with a token header still uses v1 | Atlassian's upgrade commands skip such entries. Change the URL by hand |
| The work item lost its other labels | `editJiraIssue` got only the new label. Tell the agent to send the full label list |
| The status did not change | No transition leads to that status for your account. Check the workflow, or use your own status names in the prompt |
| The agent reads or writes on the wrong Jira site | Name the site or paste the work item's URL in the prompt |
| Every Atlassian call is refused from your network | Your organization's IP allowlist does not include your address. Ask an organization admin |
| Fewer Atlassian tools with an API token | Some tools are not offered with API token authentication. Sign in with OAuth 2.1 |
| On a service project, the customer saw the results comment | Set `jsmCommentType: "internalNote"`, see [Who can see the comment](#who-can-see-the-comment) |
| The script prints `screenshot link answered HTTP 404` | The link is older than 1 hour. Run the script again: it asks Wopee.io for fresh links |
| The script prints `Jira refused the attachment: HTTP 403` or `404` | The Jira account in `.env` cannot attach files to this work item, or `JIRA_SITE` is wrong |

Problems on the Wopee.io side: [Issue trackers, Troubleshooting](index.md#troubleshooting). Atlassian's own checks: [Troubleshoot and verify your setup](https://support.atlassian.com/atlassian-ai-gateway/docs/troubleshoot-and-verify-your-setup/){: target="\_blank"}.

## Related topics

- [Issue trackers](index.md)
- [Let a coding agent drive Wopee.io](../agent-workflows.md)
- [Tools reference](../tools-reference.md)
- [Wopee-io/jira-qa-loop on GitHub](https://github.com/Wopee-io/jira-qa-loop){: target="\_blank"}
