---
title: Test a ticket from your issue tracker with Wopee.io
description: "Let a coding agent read a ticket from your issue tracker, test its acceptance criteria with the Wopee.io MCP server and post the verdict back: prerequisites, the prompt, the tools in order, the comment template, labels and statuses, re-runs by ticket key, troubleshooting."
type: How-to
updated: 15 December 2026
---

# Issue trackers

Your coding agent can test a ticket and put the result back on it. You name the ticket. The agent reads its acceptance criteria through the tracker's MCP server, writes one Wopee.io test per criterion, runs the tests in a real browser on Wopee.io's runners, and posts the verdict to the same ticket: a comment, the screenshots, a label and a status. A person decides what happens next.

This page is the recipe that holds for every tracker. Each tracker has its own page with the server URL, the tool names and the limits of that tracker.

| Tracker | Recipe |
| --- | --- |
| Jira | [Test a Jira ticket](jira.md) |
| GitHub | Planned. Today `wopee_create_github_issue` files a failed run as an issue, see the [Prompt library](../prompt-library.md#file-a-failed-run-as-a-github-issue) |
| Azure Boards | Planned |
| GitLab | Planned |
| Linear | Planned |
| Trello | Planned |
| ClickUp | Planned |
| Notion | Planned |
| Asana | Planned |
| monday.com | Planned |

## How the loop works

1. You ask: "Test DEMO-42 with Wopee.io and post the result on the ticket."
2. The agent reads the ticket and takes its acceptance criteria and test data.
3. The agent writes one Wopee.io test case per criterion and starts the runs.
4. The agent waits until every run has a verdict.
5. The agent posts a results comment, attaches the screenshots, sets a label and moves the ticket to a QA status.

The agent uses two MCP servers: the tracker's server for steps 2 and 5, and the [Wopee.io MCP server](../index.md) for steps 3 and 4. Wopee.io has no connector to the tracker. The coding agent carries the data between the two.

## Prerequisites

- **A coding agent with both MCP servers connected**: Claude Code, Cursor, Codex or another [supported agent](../index.md#add-it-to-your-agent).
- **A Wopee.io project whose app URL is the app the ticket is about.** Runs open the project URL set in Commander, and the MCP tools cannot change it. To test another environment, a project admin [changes the project URL](../../expose-local-app.md#when-the-url-changes-update-the-project).
- **An app the runners can reach.** The browsers run in the cloud, so `localhost` does not work. Use a staging or preview URL, or [expose your local app](../../expose-local-app.md).
- **A Wopee.io connection that can write.** The local server with a project API key, or the [remote server](../index.md#remote-server-oauth) with **Read and write**.
- **`wopee-mcp` 1.46.1 or newer** for the run and screenshot links in the results. `wopee_wait_for_execution` needs 1.44.0 or newer.
- **A ticket with acceptance criteria.** Without them the agent has nothing to verify against, and it should stop and say so.
- **In the tracker:** permission to comment, edit labels, attach files and move the ticket. If you want a QA status, the statuses must exist in the ticket's workflow.

## Connect both MCP servers

Connect Wopee.io first. The shortest way is to run this in your repository, or to ask your agent to run it:

```shell
npx -y @wopee-io/init@latest
```

The setup by hand, for each agent: [Claude Code](../claude-code.md), [Cursor](../cursor.md), [OpenAI Codex](../codex.md), [other agents](../index.md#add-it-to-your-agent).

Then connect the tracker's MCP server. The URL and the sign-in are on the tracker's page, for example [Jira](jira.md#connect-both-mcp-servers).

Check both before the first run:

```text
Run wopee_setup_check and tell me the project and its app URL. Then read ticket DEMO-42 and list its acceptance criteria. Do not change anything.
```

## The prompt

With the steps saved as a skill or a rule in your repository, one sentence is enough:

```text
Test DEMO-42 with Wopee.io and post the result on the ticket.
```

Without a skill, paste the whole procedure. Replace the ticket key and the URL:

```text
Test ticket DEMO-42 with Wopee.io and post the result on the ticket. The app is deployed at https://staging.example.com.

1. Read the ticket. Take the acceptance criteria and any test data from it. If it has no acceptance criteria, stop and tell me.
2. Run wopee_setup_check. If the project's app URL is not the app above, stop and ask me.
3. In Wopee.io, add the ticket as one user story named "DEMO-42 <ticket title>", with one test case per acceptance criterion named "DEMO-42 AC1: <title>", "DEMO-42 AC2: <title>" and so on. The title is two to five words in the style of a film title that say what the criterion checks, for example "DEMO-42 AC1: The Vanishing Delivery Fee". Keep every existing user story. In each test case give the objective (quote the criterion), the preconditions, the steps and the expected result, with the exact values from the ticket. Write what the ticket asks for, not what the app does today.
4. Start the runs with wopee_dispatch_agent, then call wopee_wait_for_execution again until every run has a verdict. Never report a verdict before the run has one.
5. Download each run's screenshot right away and attach the file to the ticket.
6. Add one new comment to the ticket: a line with the count ("2 of 3 acceptance criteria passed"), where it was tested, and a table with the criterion, the verdict and one sentence on what you saw. Link each run in Commander and name the attached files. Do not paste a screenshot link.
7. If everything passed, set the label wopee-passed and move the ticket to "QA passed". Otherwise set wopee-failed and move it to "QA failed". Keep the ticket's other labels. If the status does not exist, leave the status and say so in the comment.

Do not close the ticket or move it to Done. A run that ended INCOMPLETE or was flagged by a verdict gate is not a pass: report it as it is.
```

A skill with these steps for Jira is public: [Wopee-io/jira-qa-loop](https://github.com/Wopee-io/jira-qa-loop){: target="\_blank"}.

## The tool chain

The Wopee.io tools are the same for every tracker. The tracker's own tool names are on its page.

| Step | Tool | What happens |
| --- | --- | --- |
| 1 | The tracker's read tool | Reads the ticket: title, description, acceptance criteria, test data |
| 2 | `wopee_setup_check` | Names the project, its app URL and the steps left. The agent stops if the URL is another app |
| 3 | `wopee_fetch_analysis_suites` | Finds the analysis that holds the tests. A project with no analysis yet gets one from `wopee_create_blank_suite` |
| 4 | `wopee_fetch_artifact` (`USER_STORIES`) | Reads the user stories that are already there |
| 5 | `wopee_update_artifact` (`USER_STORIES`) | Saves them again with the ticket added as one user story and each criterion as a test case |
| 6 | `wopee_dispatch_agent` | Starts one run per test case. Returns run handles, not results |
| 7 | `wopee_wait_for_execution` | Waits for the runs and returns the verdicts with the run and screenshot links |
| 8 | `wopee_fetch_executed_test_cases` | Optional: the full report of a failed run, with the failing step and expected versus actual |
| 9 | The tracker's attach tool, or a script | Uploads each screenshot file to the ticket |
| 10 | The tracker's comment tool | Adds the results comment |
| 11 | The tracker's edit and transition tools | Sets the label and the status |

!!! warning "`wopee_update_artifact` replaces the whole artifact"

    The tool saves the content it gets as the complete `USER_STORIES` artifact. The agent must read the artifact first and send every existing user story back with the new one. A call with only the new story removes the others.

- **No steps needed.** A test case without steps runs from its description, and a `PASSED` run saves the steps the agent took.
- **Runs use steps from your plan.** Each run counts its browser actions as steps. See [Plans and limits](../../../get-started/plans-and-limits.md).
- **One suite per ticket instead.** To keep a ticket's tests apart from your other tests, ask for a new analysis named `DEMO-42 <ticket title>`: the agent calls `wopee_create_blank_suite` with that `name`, writes the ticket into `APP_CONTEXT` with `wopee_update_artifact` and generates the tests with `wopee_generate_artifact` (`USER_STORIES_WITH_TEST_CASES`). The flow is on [Let a coding agent drive Wopee.io](../agent-workflows.md#spec-to-tests).

## Wait for the results

`wopee_dispatch_agent` only starts the runs. It returns within seconds with the analysis suite UUID (`analysisSuiteUuid`) and one `executedTestCaseUuid` per test case. That answer is not a result.

The agent then calls `wopee_wait_for_execution` with:

| Input | Value |
| --- | --- |
| `suiteUuid` | The `analysisSuiteUuid` that the dispatch printed |
| `executedTestCaseUuids` | The run UUIDs that the dispatch printed |
| `analysisIdentifier` | Optional: the analysis identifier, for example `A012` |
| `timeoutSeconds` | Optional: how long one call waits. 50 by default, 200 at most |

The tool returns the verdicts when every run has finished, or "still running" at the timeout. The agent calls it again with the same input until every run is `PASSED`, `FAILED` or `INCOMPLETE`. A run takes a few minutes, so expect several calls. The agent needs no polling loop of its own and no second prompt from you.

If your client ends the turn before the verdicts are in, ask:

```text
Check the Wopee.io runs for DEMO-42 again and finish the ticket.
```

More: [How test runs work](../index.md#how-test-runs-work).

## Run and screenshot links

Each finished run comes back with links the agent can use outside Commander. All fields: [Tools reference](../tools-reference.md#run-and-screenshot-links).

| Field | What it is | Use it for |
| --- | --- | --- |
| `runUrl` | The run in Commander, opened on the failing step when one is known. A project member who is signed in to Commander can open it | The lasting link in the comment |
| `failingStep` | The step the run failed on. Only on a run that did not pass | The "what the agent saw" sentence |
| `screenshotUrl` | A JPEG of the failing step, or of the last screen the run reached. Anyone with the link can open it, with no login, for 1 hour | Download the file and upload it to the ticket |

- **Attach the file, not the link.** After 1 hour the screenshot link returns 404. The agent downloads the picture right after the run and uploads the file to the ticket.
- **Get a fresh link.** If the hour has passed, ask the agent to read the results again with `wopee_fetch_executed_test_cases`. Every call returns a new link.
- **Screenshots can show data of the app under test.** Attach them only to the ticket the run belongs to.

## Comment template

The comment has the same parts on every tracker. The tracker's page gives the format that its comment tool takes.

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

Rules:

- **The first line is the count**: "2 of 3 acceptance criteria passed".
- **Say where it was tested**: the app URL of the Wopee.io project.
- **One row per acceptance criterion**: the criterion, the verdict and one sentence on what the agent saw. For a failed run, that sentence names the failing step and what was expected.
- **Link the run with `runUrl`** and name the attached screenshot files.
- **Never paste a `screenshotUrl`.** It stops working after an hour.
- **Report every verdict as it is.** `INCOMPLETE` means the run could not prove a result. A run that a [verdict gate](../../../concepts/verdict-integrity.md) flagged is not a pass either. The row says so.
- **One comment per round.** A re-run adds a new comment and leaves the old one unchanged, so the history stays on the ticket.
- **A missing screenshot does not hide the verdict.** If a picture cannot be attached, the comment says so and keeps the Commander link.

## Status and labels

| Result | Label | Status |
| --- | --- | --- |
| Every run `PASSED` | `wopee-passed` | "QA passed" |
| Anything else: a `FAILED` run, an `INCOMPLETE` run or a flagged run | `wopee-failed` | "QA failed" |

- **One result label at a time.** The agent removes the other result label when it sets the new one, and keeps every other label on the ticket.
- **The statuses are yours.** Use the names from your own workflow in the prompt. If the status does not exist for the ticket, the agent leaves the status as it is and says so in the comment.
- **The agent does not close the ticket.** "QA passed" is as far as it goes unless you ask. A person moves the ticket to Done.

## File failures

A failed criterion is reported in the results comment on the ticket under test. The agent files nothing else unless you ask. To get a separate bug, ask after you read the comment:

```text
File a bug for the failed criterion AC3 of DEMO-42 and link it to the ticket. Use the failing step, expected versus actual, and the run link.
```

Check first whether the failure is a bug in the app or a problem in the test: [Read your first results](../../../first-green-test/read-your-first-results.md). File only bugs in the app.

## Re-run by ticket key

After a fix is deployed, ask again with the same key:

```text
Re-test DEMO-42 with Wopee.io and post the result on the ticket.
```

The agent reads `USER_STORIES`, finds the user story whose name starts with `DEMO-42` and runs its test cases again. It creates no new tests. Then it adds a new comment, swaps the label and moves the status.

- **Keep the key in the names.** The user story is named `DEMO-42 <ticket title>` and its test cases `DEMO-42 AC1: <title>`, `DEMO-42 AC2: <title>`. The key is how the agent, and you in Commander, find the tests again. The short title is how you recognise each test at a glance.
- **Criteria changed on the ticket?** Say so. The agent updates the matching test cases before it runs them.
- **One suite per ticket?** The agent finds the analysis by its name with `wopee_fetch_analysis_suites`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The agent reports started runs but no verdict | The client ended the turn early. Ask "Check the Wopee.io runs for DEMO-42 again and finish the ticket" |
| The results have no `runUrl` or `screenshotUrl` | Use `wopee-mcp` 1.46.1 or newer. A dedicated or self-hosted Wopee.io instance may not offer the links yet |
| A screenshot link returns 404 | The link is older than 1 hour. Ask the agent to read the results again and attach the file right away |
| A teammate cannot open the run link | `runUrl` opens for project members who are signed in to Commander. Add the teammate to the project |
| The tests ran against the wrong environment | Runs open the project URL set in Commander. A project admin [changes it](../../expose-local-app.md#when-the-url-changes-update-the-project) |
| Other user stories disappeared from the analysis | `wopee_update_artifact` was called without the existing stories. Keep the rule in your prompt: read `USER_STORIES` first and send every story back |
| A re-run created the tests a second time | The agent did not find them by key. Keep the ticket key in the user story name and name the key in the prompt |
| The Wopee.io tools that start runs are missing | The connection is **Read only**. Connect again with **Read and write** |
| `[USAGE_LIMIT_EXCEEDED]` | The plan's steps are used up. See [Plans and limits](../../../get-started/plans-and-limits.md) |
| The status did not change | The status does not exist in the ticket's workflow, or your account may not use that transition. The comment and the label are still posted |

Every Wopee.io error message and its fix: [Troubleshooting](../troubleshooting.md).

## Related topics

- [Test a Jira ticket](jira.md)
- [Let a coding agent drive Wopee.io](../agent-workflows.md)
- [Prompt library](../prompt-library.md)
- [Tools reference](../tools-reference.md)
- [How test runs work](../index.md#how-test-runs-work)
