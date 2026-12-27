---
title: Wopee.io MCP server tools reference
description: "Every tool of the Wopee.io MCP server (wopee-mcp): what it does, read or write, how long it takes, which connection has it, visual check statuses, prompts."
type: Reference
updated: 23 December 2026
---

# Tools reference

The tools the [Wopee.io MCP server](index.md) gives your agent, the statuses a visual check returns, and the four built-in MCP prompts. For prompts that use these tools, see the [Prompt library](prompt-library.md).

A coding agent with a project key (the local server) gets 21 tools: every tool below except the two chat tools. The [remote server](index.md#remote-server-oauth) with **Read and write** gets the same 21, and a **Read only** connection gets the 11 that read. The chat tools are offered only inside Commander's Assistant. With a key, every tool works in the project set by `WOPEE_PROJECT_UUID`; with the remote server, in the project picked at sign-in. **Write** tools change data in your project; let your agent ask before it calls them.

| Tool | What it does | Access | Timing |
| --- | --- | --- | --- |
| `wopee_fetch_test_inventory` | Counts tests per analysis with the latest status of each, including never-run ones (`NOT_RUN`) | read | seconds |
| `wopee_fetch_analysis_suites` | Lists analysis suites with their UUIDs, identifiers (`A001`) and status | read | seconds |
| `wopee_create_blank_suite` | Creates an empty analysis suite for tests you write or generate yourself | write | seconds |
| `wopee_dispatch_analysis` | Creates a suite and starts the crawl that explores the app and generates tests. Optional start URL (`startingUrl`), cookie choice (`cookiesPreference`: `ACCEPT_ALL`, `DECLINE_ALL` or `IGNORE`), instructions, variables, rerun of an existing analysis | write | **async**, minutes |
| `wopee_wait_for_analysis` | Waits for an analysis started by `wopee_dispatch_analysis`. Says whether the tests are ready or why the crawl failed, lists the runs Wopee.io started by itself, and returns early with a Commander link when the crawl waits for a person. From version 1.51.0 | read | 50 s per call by default, up to 1200 s (200 s on the remote server) |
| `wopee_dispatch_agent` | Starts the testing agent on chosen test cases of an analysis. Returns run handles, not results | write | **async**, minutes |
| `wopee_wait_for_execution` | Waits for runs started by `wopee_dispatch_agent` and returns their verdicts, with [run and screenshot links](#run-and-screenshot-links). Returns "still running" after its timeout, and the agent calls it again | read | 50 s per call by default, up to 1200 s (200 s on the remote server) |
| `wopee_fetch_recent_executions` | The 20 newest runs in the project with verdict or status, a short report and [run and screenshot links](#run-and-screenshot-links) | read | seconds |
| `wopee_fetch_executed_test_cases` | Full results of the runs of one analysis, with the agent's report and [run and screenshot links](#run-and-screenshot-links) | read | seconds |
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
| `wopee_start_visual_run` | Opens a new visual run on a branch (default `master`) and returns its `runId`, or joins an existing run by `runId`; a `runId` the project does not have is an error and opens nothing. Over the remote server it also returns how to [upload screenshots](#visual-checks-over-the-remote-server) | write | seconds |
| `wopee_check_visual` | Compares a PNG with its baseline. Returns the status, the diff percentage, the checkpoint ID and a Commander link. The local server reads the PNG from your workspace; over the remote server the agent [uploads it first](#visual-checks-over-the-remote-server) | write | seconds, up to 3 min |
| `wopee_fetch_visual_run` | Reads a visual run without closing it: its name, branch, status and pass rate | read | seconds |
| `wopee_finish_visual_run` | Closes the run and returns its steps and scenarios counted by status, with a Commander link to the run | write | seconds |

`wopee_generate_artifact` types: `APP_CONTEXT`, `GENERAL_USER_STORIES`, `USER_STORIES_WITH_TEST_CASES`, `TEST_CASES`, `TEST_CASE_STEPS`, `REUSABLE_TEST_CASES`, `REUSABLE_TEST_CASE_STEPS`. Generate in order: app context, then user stories, then test cases, then steps.

!!! warning "Generations that replace your tests"

    `USER_STORIES_WITH_TEST_CASES` rebuilds every user story and test case of the suite, `TEST_CASE_STEPS` regenerates steps, and `TEST_CASES` with `mode: CREATE` replaces test cases and their run history. Use them on an existing suite only when you mean it. `TEST_CASES` defaults to `UPDATE` from version 1.32.0; older versions defaulted to `CREATE`.

## Run and screenshot links

`wopee_wait_for_execution`, `wopee_fetch_recent_executions` and `wopee_fetch_executed_test_cases` add links to the runs they return (up to 20 per call, see below), so the agent can show a result outside Commander: on a ticket, in a pull request or in a chat.

| Field | What it is | Who can open it |
| --- | --- | --- |
| `runUrl` | The run in Commander, at the failing step when a direct step link is available | A member of the project, signed in to Commander |
| `failingStep` | The step the run failed on (`name`, `source`). Only on a run that did not pass | Not a link |
| `screenshotUrl` | A JPEG of the failing step, or of the last screen the run reached (a passed run, or a failing step with no screenshot of its own). Only on a finished run, and absent when the run recorded no screenshot | Anyone with the link, with no login, until `screenshotExpiresAt` |
| `screenshotExpiresAt` | When the screenshot link stops working | Not a link |
| `screenshotCaption` | A short description of what the screenshot shows, when there is one | Not a link |

- **One hour by default.** A screenshot link works for 1 hour and then returns 404; `screenshotExpiresAt` says exactly when. A dedicated or self-hosted instance can set another lifetime or turn the screenshot links off; `runUrl` stays. Ask the agent to read the results again for a fresh link.
- **Treat the link like the picture.** Anyone who gets the link can open the picture until it expires, and a single link cannot be withdrawn earlier (turning the screenshot links off on the instance stops all of them). A copy that was downloaded or uploaded elsewhere stays after the link expires.
- **Attach the picture, not the link.** The link is a direct file URL with no redirect. Use an attachment operation that copies the file into the tracker; where the tracker only stores the URL, the agent downloads the picture and uploads the file. [Test a Jira ticket](issue-trackers/jira.md) shows the tested way. A bare screenshot link pasted into a comment stops working when it expires; `runUrl` is the link that lasts.
- **What a screenshot shows.** It can show data of the app under test. Post it only where the run's result belongs.
- **One run per link.** A link shows one run's screenshot and cannot be changed to show another.
- **At most 20 runs per call get links:** the newest finished ones. For the links of one older run, pass its `executedTestCaseUuid`, with the suite it belongs to, to `wopee_fetch_executed_test_cases`.
- **Text or JSON.** `wopee_wait_for_execution` and `wopee_fetch_executed_test_cases` return the fields above as JSON inside their answer. `wopee_fetch_recent_executions` prints the same links as text lines, with the failing step's name and the expiry time.
- **Versions.** The links came with `wopee-mcp` 1.46.0; use 1.46.1 or newer when the agent waits for runs, because it fixes waiting for queued runs. A remote (OAuth) connection has nothing to upgrade. The instance has to offer the links: with an older instance the three tools answer as before, without them.

## Visual check statuses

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
- **Only workspace files.** The local server reads a PNG only inside the folders your client opened (or its working directory), up to 25 MB.
- **Repeats replay.** The same check with the same inputs within 10 minutes returns the first answer. To compare a screenshot again, check it in a new run.
- **Read a run without closing it.** `wopee_fetch_visual_run` returns the run's name, branch, status (`IN_PROGRESS` while open, `FINISHED` once closed) and pass rate, the percent of its scenarios that pass. It does not count steps by status; `wopee_finish_visual_run` does.
- **Finish again after a review.** `wopee_finish_visual_run` counts the statuses at the time of the call. After someone approves or rejects screenshots in Commander, ask the agent to finish the run again: it changes nothing and counts the new decisions.

### Visual checks over the remote server

The [remote server](index.md#remote-server-oauth) cannot read files on your machine, so your agent uploads each screenshot straight to the Wopee.io API and then checks it by its number:

1. `wopee_start_visual_run` returns the `runId` and an `upload` block: a ready `curl` command, one credential for the whole run and `expiresAt`, one hour ahead.
2. For each screenshot, the agent runs the command with an index it picks, from 1 to 999: the first PNG goes to `1.png`, the next to `2.png`. To keep the page's HTML too, it uploads the file to the same index, for example `1.html`.
3. `wopee_check_visual` takes that `index` instead of `imagePath`, and `withHtml: true` when the HTML was uploaded.
4. `wopee_finish_visual_run` closes the run.

- **What it needs.** A **Read and write** connection, whose user is an admin of the project, and an agent that can run `curl` and reach `api.wopee.io`. A chat that cannot run commands on your files cannot upload; use a coding agent there.
- **One hour per run.** After `expiresAt` uploads are refused, and the agent starts a new run. Results already in Commander stay.
- **Size.** A PNG up to 25 MB, HTML up to 10 MB.
- **Replace a screenshot.** A new upload to the same index replaces the file, and the next check compares the new one.
- **Uploaded files are temporary.** Wopee.io deletes them some time after the upload. A checked screenshot is kept with its result.
- **The credential only uploads to that run.** It reads nothing and gives no access to your project. Still, do not save it or post it.

## Prompts

The server also ships four MCP prompts. A **Read only** connection gets the first two. In Claude Code they appear as slash commands, for example `/mcp__wopee__run-test`; other clients list them in their prompt or command picker.

| Prompt | What the agent does |
| --- | --- |
| `fetch-project-summary` | Lists your suites, user stories and test cases as two tables |
| `fetch-test-results` | Lists the latest results per suite, with a section for failed reports |
| `run-test` | Finds the test case that matches your request, asks "Run this test? (yes/no)", starts it and fetches the result. If nothing matches, offers a full analysis or a quick single test |
| `test-issue` | Tests a ticket from your issue tracker, one test case per acceptance criterion, and posts the result on it. See [Issue trackers](issue-trackers/index.md) |

## Related topics

- [Prompt library](prompt-library.md)
- [Wopee.io MCP server](index.md)
- [How test runs work](index.md#how-test-runs-work)
- [Troubleshooting](troubleshooting.md)
- [Your first test from your coding agent](first-test.md)
