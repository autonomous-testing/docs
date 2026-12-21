---
title: Test a Linear issue with Wopee.io and the Linear MCP server
description: "Let Claude Code, Cursor or Codex test a Linear issue's acceptance criteria with Wopee.io via Linear's MCP server, post the verdict and a bug sub-issue."
type: How-to
updated: 21 December 2026
---

# Test a Linear issue

Ask your coding agent to test a Linear issue. It reads the acceptance criteria through Linear's MCP server, runs one Wopee.io test per criterion in a real browser, and posts the verdict on the same issue: a results comment, a label, a status and, for every criterion that failed, a bug sub-issue with the failing step and the run link.

This page follows the [recipe for every tracker](index.md) and adds what is specific to Linear. Linear facts on this page were checked against Linear's documentation on 21 Dec 2026. Linear changes them often, so follow the links when something does not match.

!!! warning "Draft: Linear tool names are not verified"

    The Linear tool names on this page (`get_issue`, `list_comments`, `save_comment`, `save_issue`, `list_issue_statuses`, `prepare_attachment_upload`, `create_attachment_from_upload`, `extract_images`) come from a tool list recorded on 30 Nov 2026. They are not verified until `tools/list` is read from the live server, and so are their parameters (`parentId`, labels, status). Before the first run, ask your agent to list the tools of Linear's server and use the names it shows. This recipe has not been run end to end yet.

## What lands on the issue

- **A comment** with the count ("<n> of 3 acceptance criteria passed"), where it was tested, one row per criterion and a link to each run in Commander. A second round edits this comment instead of adding a new one.
- **A label**: `wopee-passed` or `wopee-failed`.
- **A status**: "QA passed" or "QA failed", when the issue's team has them.
- **A bug sub-issue** for every criterion that did not pass, filed by the agent through Linear's MCP server, with the failing step, expected versus actual and a link to the run. The picture stays in the Wopee.io run.

The agent does not close the issue.

!!! note "Why the screenshots stay in the run"

    In Linear, an image is a Markdown image inside an issue, a comment or a document, stored on `uploads.linear.app`, which needs authentication to fetch. An attachment is something else: a link card to an outside resource, such as a pull request (Linear's developer documentation). A Wopee.io `screenshotUrl` stops working after about an hour. So the comment and the bug link the Wopee.io run, which opens the screenshots, the video and the trace in Commander. Whether `prepare_attachment_upload` and `create_attachment_from_upload` can put the screenshot on the issue as an inline image is not verified.

## Prerequisites

Everything in the [general prerequisites](index.md#prerequisites), and:

- **A Linear workspace** and an issue with acceptance criteria in its description.
- **A Wopee.io project** for the app under test.
- **The statuses "Ready for QA", "QA failed" and "QA passed"** in the workflow of the issue's team. Statuses belong to a team, so create them for each team you test. Without them the agent leaves the status and says so.
- **Labels** `wopee-passed` and `wopee-failed`, the same names as in the [GitHub recipe](github-issues.md), or let the agent create them.

The example on this page is issue `QAL-12` in the team `QAL`, "Checkout: apply promo code TESENA10", on the FoodDash demo app at `https://fooddash-demo.vercel.app`. Its acceptance criteria:

1. TESENA10 takes 10% off the food subtotal only, not the delivery or service fee: with one Classic Beef Burger ($12.95) the promo line shows -$1.30 and the total goes from $17.44 to $16.14.
2. Removing the code restores the total to $17.44.
3. An unknown code such as TESENA20 is refused with "This code is not valid" and the total stays $17.44.

## Connect both MCP servers

Linear's MCP server is at this URL ([Linear MCP server](https://linear.app/docs/mcp){: target="\_blank"}). It reads and writes, over Streamable HTTP:

```text
https://mcp.linear.app/mcp
```

A read-only server is at `https://mcp.linear.app/mcp/readonly`. It is enough for the connection check, but not for this recipe, which writes to the issue.

The server signs in with OAuth 2.1 in the browser (with dynamic client registration), or with a Linear API key or OAuth token in an `Authorization: Bearer` header. The commands below use the browser sign-in.

=== "Claude Code"

    ```shell
    claude mcp add --transport http linear-server https://mcp.linear.app/mcp
    claude mcp add --transport http wopee https://mcp.wopee.io/mcp
    ```

    Run `/mcp`, then select each server and sign in. For Wopee.io, pick the project and choose **Read and write**. The local Wopee.io server with an API key: [Claude Code](../claude-code.md).

=== "Cursor"

    Add Linear's server with the Cursor install link on [Linear's MCP page](https://linear.app/docs/mcp){: target="\_blank"}, or on Cursor's MCP tools page with the URL above. Add Wopee.io to `.cursor/mcp.json`:

    ```json title=".cursor/mcp.json"
    {
      "mcpServers": {
        "wopee": {
          "url": "https://mcp.wopee.io/mcp"
        }
      }
    }
    ```

    Open **Customize** › **MCPs**, switch both servers on and sign in to each. More: [Cursor](../cursor.md).

=== "OpenAI Codex"

    ```shell
    codex mcp add linear --url https://mcp.linear.app/mcp
    codex mcp add wopee --url https://mcp.wopee.io/mcp
    codex mcp login linear
    codex mcp login wopee
    ```

    Then start a new Codex session. More: [OpenAI Codex](../codex.md).

Check the connection before the first run:

```text
Run wopee_setup_check and tell me the project and its app URL. Then list the tools of the Linear MCP server, read Linear issue QAL-12 and list its acceptance criteria. Do not change anything.
```

The tool list from this check is where the Linear tool names on this page get verified.

### Sign in with an API key

For an agent that should not open a browser, Linear's server takes `Authorization: Bearer <token>` with a Linear API key or an OAuth token. The commands below are not verified: they were not run against Linear's server.

=== "Claude Code"

    ```shell
    claude mcp add-json linear '{"type":"http","url":"https://mcp.linear.app/mcp","headers":{"Authorization":"Bearer ${LINEAR_API_KEY}"}}'
    ```

=== "Cursor"

    ```json title=".cursor/mcp.json"
    {
      "mcpServers": {
        "linear": {
          "url": "https://mcp.linear.app/mcp",
          "headers": {
            "Authorization": "Bearer ${env:LINEAR_API_KEY}"
          }
        }
      }
    }
    ```

    Start Cursor from a terminal where `LINEAR_API_KEY` is set, so that it can read the variable.

=== "OpenAI Codex"

    ```shell
    codex mcp add linear --url https://mcp.linear.app/mcp --bearer-token-env-var LINEAR_API_KEY
    ```

Create the key in Linear under **Settings** › **Account** › **Security & Access**. A key can be limited to permissions (Read, Write, Admin, Create and update issues, Create comments) and to specific teams ([API and webhooks](https://linear.app/docs/api-and-webhooks){: target="\_blank"}). Give it only what the loop needs, for the team you test. Keep it in an environment variable or a git-ignored `.env`, never in a prompt or a committed file.

With the browser sign-in, you can limit the connection to teams when you authorize it (Linear changelog, 3 Dec 2026).

## The prompt

There is no example skill for Linear yet. Paste the whole procedure, or save it as a skill or a rule in your repository so that one sentence is enough later. Replace the issue key and the URL:

```text
Test Linear issue QAL-12 with Wopee.io and post the result on the issue. The app is deployed at https://fooddash-demo.vercel.app.

1. Read the issue with get_issue. Take the acceptance criteria and the test data from its description. If it has no acceptance criteria, stop and tell me.
2. Run wopee_setup_check. If the project's app URL is not the app above, stop and ask me.
3. In Wopee.io, add the issue as one user story named "QAL-12 <title>", with one test case per acceptance criterion named "QAL-12 AC<n>: <title>", where the title is 2 to 5 words. Read the USER_STORIES artifact first and keep every existing user story in what you save. In each test case give the objective (quote the criterion), the preconditions, the steps and the expected result, with the exact values from the issue. Write what the issue asks for, not what the app does today. Do not write a URL into a test case.
4. Start the runs with wopee_dispatch_agent, then call wopee_wait_for_execution again until every run has a verdict. Never report a verdict before the run has one.
5. Read the issue's comments with list_comments. Post one comment with save_comment: a hidden marker line <!-- wopee-results issue=QAL-12 -->, the count ("<n> of 3 acceptance criteria passed"), a table with the criterion, the verdict and one sentence on what you saw, and the run links (runUrl). Do not paste a screenshotUrl. If a comment with the marker exists, edit it with save_comment and that comment's id instead of adding a new one.
6. Read the issue's labels with get_issue, then set them with save_issue: every existing label, plus wopee-failed or wopee-passed, without the other of the two.
7. Read the team's statuses with list_issue_statuses and set the status by name with save_issue: "QA failed" or "QA passed". If the team has no such status, leave the status and say so in the comment.
8. For every failed test case, file a bug with save_issue in the same team, with parentId set to this issue: the repro steps, the failed criterion, the failing step, expected versus actual and the run link (runUrl). Do not paste a screenshotUrl.

Do not close the issue. A run that ended INCOMPLETE or was flagged by a verdict gate is not a pass: report it as not confirmed.
```

## The tool chain

The Linear tool names are not verified, see the note at the top of the page. The Wopee.io tool names are the same as in every recipe.

| Step | Server | Tool | What happens |
| --- | --- | --- | --- |
| 1 | Linear | `get_issue` | Reads the issue with its description and labels |
| 2 | Wopee.io | `wopee_setup_check` | Names the project and its app URL |
| 3 | Wopee.io | `wopee_fetch_analysis_suites`, `wopee_fetch_artifact` (`USER_STORIES`), `wopee_update_artifact` (`USER_STORIES`) | Adds the issue as one user story with one test case per criterion, and keeps the existing stories |
| 4 | Wopee.io | `wopee_dispatch_agent`, then `wopee_wait_for_execution` | Starts the runs and waits for every verdict, see [Wait for the results](index.md#wait-for-the-results) |
| 5 | Linear | `list_comments`, then `save_comment` | Finds the results comment by its marker. Without an id `save_comment` adds a comment, with an id it edits that comment |
| 6 | Linear | `get_issue`, then `save_issue` | Sets the full label list with the result label |
| 7 | Linear | `list_issue_statuses`, then `save_issue` | Reads the team's statuses and sets "QA passed" or "QA failed" by name |
| 8 | Linear | `save_issue` with `parentId` | Files a bug per failed criterion as a sub-issue of the issue |

`extract_images` (reads the images in an issue) and `prepare_attachment_upload` with `create_attachment_from_upload` (uploads a file) are in the same recorded tool list. The loop does not need them, and what they do with a screenshot is not verified.

## Comment template

The template starts with a hidden marker so that the next round finds the same comment. The verdicts and the sentences below are placeholders, not a recorded result:

```markdown
<!-- wopee-results issue=QAL-12 -->
**Wopee.io: <n> of 3 acceptance criteria passed**

Tested on https://fooddash-demo.vercel.app.

| Acceptance criterion | Verdict | What the agent saw |
| --- | --- | --- |
| AC1: TESENA10 takes 10% off the food subtotal | <verdict> | <one sentence> |
| AC2: Removing the code restores $17.44 | <verdict> | <one sentence> |
| AC3: TESENA20 is refused | <verdict> | <one sentence> |

Runs in Commander: [AC1](<runUrl>), [AC2](<runUrl>), [AC3](<runUrl>)
Bugs: <bug keys>
```

The rules are the [same for every tracker](index.md#comment-template): the count first, one row per criterion, the run link, no `screenshotUrl`. On Linear, as on GitHub, the comment is edited in place instead of adding one per round.

## Labels and status

| Result | Label | Status |
| --- | --- | --- |
| Every run `PASSED` | `wopee-passed` | "QA passed" |
| Anything else | `wopee-failed` | "QA failed" |

- **Keep the other labels.** Whether `save_issue` adds to the labels or replaces them is not verified. So the agent reads the current labels, removes the other result label, adds the new one and sends the full list, as in the [GitHub recipe](github-issues.md#labels-and-project-status).
- **Statuses belong to a team.** The agent reads the team's statuses with `list_issue_statuses` and sets the status by its name. If the team has no "QA passed" or "QA failed", it leaves the status and says so in the comment.
- **The agent stops at "QA passed".** It does not close the issue unless you ask.

## Bugs as sub-issues

For a criterion that did not pass, the agent files the bug itself with `save_issue` in the same team, with `parentId` set to the issue under test, so the bug is a sub-issue of it. The bug has the repro steps, the failed criterion, the failing step, expected versus actual and the run link (`runUrl`). It does not paste a `screenshotUrl`: the link stops working after about an hour, so the picture stays in the run. Whether `parentId` takes the issue's key (`QAL-12`) or its internal id is not verified; the agent can take the id from `get_issue`.

Check first whether the failure is a bug in the app or a problem in the test: [Read your first results](../../../first-green-test/read-your-first-results.md).

## Re-run by issue

After the fix is deployed:

```text
Re-test QAL-12 with Wopee.io and post the result on the issue.
```

The agent finds the user story whose name starts with `QAL-12`, runs its test cases again, edits the results comment, swaps the label and moves the status. Details: [Re-run by ticket key](index.md#re-run-by-ticket-key).

## Linear Agent and Automations

Not yet tested. This recipe uses a coding agent only.

- **Linear Agent** can use custom MCP connectors: a URL with OAuth, or authentication headers under **Advanced**. A workspace admin enables them in **Settings** › **Administration** › **MCP connectors** ([Connect MCP servers](https://linear.app/docs/connect-mcp-servers){: target="\_blank"}).
- **Automations** (called Loops until Linear's changelog of 3 Dec 2026) run on Linear events and conditions such as a status, can use MCP connectors and use AI credits ([Automations](https://linear.app/docs/automations){: target="\_blank"}, [AI credits](https://linear.app/docs/ai-credits){: target="\_blank"}).

Whether the Wopee.io MCP server works from Linear Agent or from an Automation has not been tested, so this page gives no setup for either.

## Limits and access

- **Key and connection scope.** An API key can be limited to permissions and to teams, and an OAuth connection to teams. A refused write usually means the key or the connection does not cover that team or that action.
- **Images need a sign-in.** Images on `uploads.linear.app` need authentication to fetch.
- **Wopee.io limits.** A project accepts one dispatch every 10 seconds, and runs use steps from your plan. See [How test runs work](../index.md#how-test-runs-work).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| A Linear tool named on this page is missing | The names are not verified. Ask the agent to list the tools of Linear's server and use the names it shows |
| The agent cannot write to the issue | The connection uses the read-only URL, or the API key has no write permission for the team. Use `https://mcp.linear.app/mcp` and check the key |
| The issue lost its other labels | `save_issue` got only the new label. Tell the agent to send the full label list |
| The status did not change | The team has no status with that name. Create "QA passed" and "QA failed" for the team, or use your own names in the prompt |
| A re-run added a second results comment | The agent did not find the marker. Tell it to read the comments with `list_comments` and edit the comment with `<!-- wopee-results issue=QAL-12 -->` |
| The bug is not under the issue | `parentId` was missing or did not match the issue. Ask the agent to set it from the issue's id |
| The bug has no picture | Expected: the screenshot stays in the Wopee.io run. Open the run link |
| Cursor does not see `LINEAR_API_KEY` | Start Cursor from a terminal where the variable is set |

Problems on the Wopee.io side: [Issue trackers, Troubleshooting](index.md#troubleshooting).

## Related topics

- [Issue trackers](index.md)
- [Test a GitHub issue](github-issues.md)
- [Let a coding agent drive Wopee.io](../agent-workflows.md)
- [Tools reference](../tools-reference.md)
- [Linear MCP server](https://linear.app/docs/mcp){: target="\_blank"}
