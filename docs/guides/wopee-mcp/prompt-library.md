---
title: Prompt library for the Wopee.io MCP server
description: "Copy-paste prompts for the Wopee.io MCP server: list and run tests, generate tests from an app or a spec, file failed runs as GitHub issues, screenshots."
type: How-to
updated: 22 December 2026
---

# Prompt library

Prompts you can paste into your coding agent or chat once the [Wopee.io MCP server](index.md) is connected. Each one shows the tools the agent calls, so you know what it reads and what it changes. What each tool does: [Tools reference](tools-reference.md).

Name Wopee.io in the prompt, so the agent picks these tools and not a local browser.

## Which Wopee.io tools can you use?

```text
List the Wopee.io tools you can use in this chat. For each one, give its name and one sentence on what it does. Do not call any tool.
```

Tools: none. The agent answers from the tools its client gives it, so use this prompt when you cannot find the tools in your client's UI. It lists 20 tools whose names start with `wopee_` (10 with a **Read only** connection). If it lists none, the server is not connected in this chat; for GitHub Copilot in VS Code see [See and enable the Wopee.io tools](github-copilot.md#see-and-enable-the-wopeeio-tools).

## What do I have?

```text
How many tests do I have in Wopee.io and which ones have never run?
```

Tools: `wopee_fetch_test_inventory`. Read-only. The built-in prompt `fetch-project-summary` gives the same overview as two tables.

## Run a test and report the verdict

```text
Run the Wopee.io login test and tell me if it passes.
```

Tools: `wopee_fetch_analysis_suites` → `wopee_fetch_artifact` (`USER_STORIES`, to find the matching test case) → `wopee_dispatch_agent` → `wopee_wait_for_execution`, called again until the verdict is in. The agent should confirm the test case before it starts the run. Runs take minutes; if the agent stops before the verdict, ask "Check the Wopee.io run again".

## Explore a new app and generate tests

```text
Use Wopee.io to analyze https://staging.example.com and generate tests. Decline the cookies and focus on the checkout flow.
```

Tools: `wopee_dispatch_analysis` (with `startingUrl`, `cookiesPreference` and `additionalInstructions`) → `wopee_wait_for_analysis`, called again until the tests are ready → `wopee_fetch_artifact`. Without a URL in the prompt, the crawl starts from the app URL of the project. It signs in with the [test account](../../first-green-test/test-behind-a-login.md#add-a-test-account) set in Commander, so keep passwords out of the prompt. The URL, the cookie choice and the wait need `wopee-mcp` 1.51.0 or newer.

## Build tests from your own spec

```text
Here is our checkout spec. Create a Wopee.io suite from it and generate user stories with test cases.
```

Tools: `wopee_create_blank_suite` → `wopee_update_artifact` (`APP_CONTEXT`, written by your agent from the spec, a ticket or your code) → `wopee_generate_artifact` (`USER_STORIES_WITH_TEST_CASES`) → optionally `wopee_generate_artifact` (`TEST_CASE_STEPS`) → `wopee_dispatch_agent`. No crawl needed.

## Add or change tests safely

```text
In Wopee.io, add a negative test for an expired card to US003.
```

Tools: `wopee_generate_artifact` with `type: TEST_CASES`, `selectedUserStories: ["US003"]` and your instruction. The default mode `UPDATE` keeps existing test cases, steps and run history.

## File a failed run as a GitHub issue

```text
File the failed Wopee.io checkout test as a GitHub issue with the label bug.
```

Tools: `wopee_fetch_recent_executions` (finds the failed run) → `wopee_create_github_issue` with its `executedTestCaseUuid`. The issue carries the failing step, expected versus actual, the screenshot and a link to the run. The project needs a connected GitHub repository.

## Whole flows for a coding agent

```text
I fixed the cart discount bug and it is deployed to staging. Find the Wopee.io tests that cover it, list them and wait for my OK, then run them and report every verdict.
```

Tools: `wopee_fetch_test_inventory` → `wopee_dispatch_agent` (after your OK) → `wopee_wait_for_execution`, called again until every verdict is in. This and two more end-to-end flows (spec to tests, failed tests to issues), with the checkpoints where you decide: [Let a coding agent drive Wopee.io](agent-workflows.md).

## Analyse a failed run { #analyse-a-failed-run }

Three prompts for a red result. The parts about the log and the trace need the GitHub CLI `gh`, signed in to the host of the project's repository. Setup, where the run ID comes from and headed runs without a GitHub Actions run: [Analyse a run with an AI assistant](../debug-a-run.md#ai-assistant). Replace the parts in `< >`.

**Why did this run fail?**

```text
Why did this Wopee.io run fail? Test: <US003:TC002>. GitHub Actions run: <the Open GitHub Actions run link>.
Read the run's full report with the Wopee.io MCP tools. Then read its log with gh run view --log, and download its trace with gh run download -p "trace-*".
Tell me in plain words at which step it went wrong, what the page, the network requests and the console showed there, and whether it looks like a bug in the app or a problem with the test.
```

**Group this week's failures by cause**

```text
Group this week's failed Wopee.io runs by cause. Read the runs of every analysis, not only the 20 newest runs.
For each group, list the tests and the number of runs, quote the error or the failing step from one report, and say whether it looks like a bug in the app, a test problem or no result (access or the test environment).
For a group whose reports do not name the cause, read the log of one of its runs with gh run view --log. The project's repository: <owner/repo>.
```

**Compare a passing and a failing run of the same test**

```text
Compare the last passing and the last failing Wopee.io run of <US003:TC002>. Read both full reports with the Wopee.io MCP tools and find the first step where they differ.
Then find both GitHub Actions runs in <owner/repo>: each run's title ends with [# and the first 8 characters of its executedTestCaseUuid. Read both logs with gh run view --log and compare them around that step.
Tell me what changed: the app, the test data, the timing or the test itself.
```

Tools: `wopee_fetch_recent_executions` or `wopee_fetch_analysis_suites` → `wopee_fetch_executed_test_cases` (full reports) → `gh run list`, `gh run view --log` and `gh run download`. Read-only.

## Point the tests at another environment

Runs open the project URL set in Commander, and the MCP tools cannot change it. A `BASE_URL` variable does not move the run either. To test another environment, a project admin [changes the project URL](../expose-local-app.md#when-the-url-changes-update-the-project) in Commander.

## Add an assertion and read it back

```text
In Wopee.io, add a check to US001:TC002 that the confirmation heading contains "Thank you for your order", then show me the saved step.
```

Tools: `wopee_fetch_artifact` (`USER_STORIES`) → `wopee_update_artifact` (`USER_STORIES`, the whole array with the new step) → `wopee_fetch_artifact` again to confirm. The step format: [Save an assertion and read it back](../../concepts/tools-and-assertions.md#save-and-read-back).

## Check screenshots visually

```text
Take screenshots of the checkout pages with Playwright and check them visually with Wopee.io.
```

Tools: `wopee_start_visual_run` → `wopee_check_visual` for each PNG → `wopee_finish_visual_run`. The agent brings the screenshots itself, and Wopee.io compares them with their baselines, as the [visual testing SDKs](../../visual-testing.md) do. Needs a connection that can write: the local server from version 1.43.0, or the remote server, where the agent [uploads the screenshots first](tools-reference.md#visual-checks-over-the-remote-server). What each status means: [Visual check statuses](tools-reference.md#visual-check-statuses).

## Prompts for testers and test managers

These work from a chat window, in [Claude](claude.md) or [ChatGPT](chatgpt.md), as well as from a coding agent. Add "in Wopee.io" when the chat has other tools too. Prompts that start or change something need a **Read and write** connection, and the chat can ask before it starts a run.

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

## Related topics

- [Tools reference](tools-reference.md)
- [Wopee.io MCP server](index.md)
- [How test runs work](index.md#how-test-runs-work)
- [Troubleshooting](troubleshooting.md)
- [Your first test from your coding agent](first-test.md)
