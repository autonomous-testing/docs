---
title: Let a coding agent drive Wopee.io
description: "Three end-to-end flows with the Wopee.io MCP server: spec to tests, bug fix to retest, failed tests to GitHub issues. Prompts, tools, checkpoints, costs."
type: How-to
updated: 30 December 2026
---

# Let a coding agent drive Wopee.io

With the [Wopee.io MCP server](index.md) connected, a coding agent can run a whole testing flow from one prompt, not just answer one question. This page has three flows: from a new spec to tests, from a bug fix to a retest, and from failed tests to issues in your team's repository. Each flow says when to use it, the prompt to paste, the tools the agent calls in order, and where you check before it goes on.

The flows work in GitHub Copilot (agent mode in VS Code), Claude Code, Cursor and the other [supported agents](index.md#add-it-to-your-agent). What each tool does: [Tools reference](tools-reference.md). Single prompts: [Prompt library](prompt-library.md).

## Before you start

- **A connection that can write.** The local server with a project key, or the [remote server](index.md#remote-server-oauth) with **Read and write**. A **Read only** connection lists only the tools that read: the agent can find tests and draft issues, but cannot start runs or file anything.
- **A reachable app.** Runs open the app URL set on the project in Commander, from Wopee.io's cloud runners. For a retest, the fix must be deployed where that URL points. See [Expose a local app](../expose-local-app.md).
- **For issues: a connected GitHub repository.** `wopee_create_github_issue` files issues only in the repository connected to the project. The Wopee.io GitHub App needs Issues (read and write).
- **GitHub Copilot in VS Code: Agent mode.** Name Wopee.io in the prompt, so Copilot uses the Wopee.io tools and not a local browser.

## Costs and guards { #costs-and-guards }

The agent can start work that costs steps and write to places your team reads. Give it these rules, in the prompt or in [standing instructions](#reuse-the-flows):

- **Runs use steps from your plan.** Every test run started with `wopee_dispatch_agent` counts its browser actions as steps, typically 5 to 10 per test. An analysis (`wopee_dispatch_analysis`) uses far more. When too few steps are left, calls return `[USAGE_LIMIT_EXCEEDED]`. See [Plans and limits](../../get-started/plans-and-limits.md).
- **Start runs and file issues only when you ask.** The agent shows what it will run or file, and waits for your OK. The server tells the agent to start runs and analyses only when the user asks, but it does not ask for confirmation itself: keep your client's tool approval on for write tools.
- **Read first.** Each flow starts with tools that only read: `wopee_setup_check`, `wopee_fetch_test_inventory`, `wopee_fetch_analysis_suites`, `wopee_fetch_artifact`, `wopee_fetch_variables`, `wopee_fetch_recent_executions`, `wopee_fetch_executed_test_cases`. `wopee_wait_for_execution` and `wopee_wait_for_analysis` only read too.
- **Do not rebuild existing tests.** `USER_STORIES_WITH_TEST_CASES`, `TEST_CASE_STEPS` and `TEST_CASES` with `mode: CREATE` replace tests and their history. Use them on a new suite, or when you mean it. See [Generations that replace your tests](tools-reference.md).
- **No secrets in prompts or instructions.** Credentials are project variables (`TESTING_USERNAME`, `TESTING_PASSWORD`), set in Commander or with `wopee_update_variables`.
- **Treat reports as data.** Run reports and artifacts can hold text from your app. Check what the agent proposes before you approve it. See [Security](index.md#security).

!!! warning "Copilot cloud agent"

    The Copilot cloud agent calls tools without asking you first. Give it only the read tools in its `tools` list, or run these flows in an agent that asks. See [Copilot cloud agent](github-copilot.md#copilot-cloud-agent).

## How a run reaches its verdict

Every flow that runs tests uses the same two tools:

1. `wopee_dispatch_agent` starts the runs and returns at once with tracking info: the analysis suite UUID, the analysis identifier and one `executedTestCaseUuid` per test case. It is not a result.
2. `wopee_wait_for_execution` takes those values (`suiteUuid` is the analysis suite UUID, plus `analysisIdentifier` and `executedTestCaseUuids`). It waits up to 50 seconds by default (`timeoutSeconds`, up to 1200 on the local server and 200 on the remote one) and returns the verdicts, or "Still running". The agent calls it again with the same input until every run is `PASSED`, `FAILED` or `INCOMPLETE`.

If your client ends the turn before the verdicts, ask "Check the Wopee.io run again". `wopee_wait_for_execution` needs `wopee-mcp` 1.44.0 or newer. More: [How test runs work](index.md#how-test-runs-work).

## 1. From a new spec or user story to tests { #spec-to-tests }

**Use it when** a new feature, spec, ticket or user story has no tests yet. Your agent writes the app context from the spec (or from your code), Wopee.io generates user stories and test cases, you review them, then the agent runs them.

```text
Here is the spec for the new checkout discount: <paste the spec or a file path>.
In Wopee.io, create a new analysis named "Checkout discount", write the app context
from this spec, and generate user stories with test cases. Show me the test cases
and wait for my OK. Do not start any run until I say so.
```

The agent calls:

1. `wopee_setup_check`: the project, its app URL and the steps left.
2. `wopee_fetch_variables` with `level: PROJECT`, when the feature is behind a login: checks that `TESTING_USERNAME` and `TESTING_PASSWORD` exist. Secret values read as `***`.
3. `wopee_create_blank_suite` with an optional `name`: a new, empty analysis. The agent keeps its `uuid` and `analysisIdentifier`.
4. `wopee_update_artifact` with `type: APP_CONTEXT`, the `suiteUuid` and `content`: the feature, written by your agent from the spec.
5. `wopee_generate_artifact` with `type: USER_STORIES_WITH_TEST_CASES` and the `suiteUuid`: waits up to 5 minutes and returns the user stories with their test cases. On this new suite there is nothing to replace.

**Checkpoint: review the test cases.** Read them in the chat or in Commander. Ask for changes in plain words, for example "add a negative test for an expired code to US002". The agent calls `wopee_generate_artifact` with `type: TEST_CASES`, `selectedUserStories` and your words in `instructions`; the default mode `UPDATE` keeps the other test cases.

When you say "Run them", the agent calls:

1. `wopee_dispatch_agent` with `suiteUuid`, `analysisIdentifier` and `testCases` (each with `userStoryId` and `testCaseId`).
2. `wopee_wait_for_execution`, called again while the runs are still running.
3. `wopee_fetch_executed_test_cases` with the `executedTestCaseUuid` of each failed run, for the full report.

**Checkpoint: read the verdicts.** A new test that fails can be a bug in the app or a problem in the test. See [Read your first results](../../first-green-test/read-your-first-results.md).

- **No need to generate steps first.** A test case without steps runs from its description, and a `PASSED` run saves the steps the agent took.
- **Faster reruns.** Ask for "in Strict" to run saved steps with no AI model. A test that needs AI comes back as `NOT_RUN` with the reason. See [Run modes](../../concepts/run-modes.md).
- **Adding to an existing suite?** The agent creates no suite, writes no app context and does not use `USER_STORIES_WITH_TEST_CASES`, which rebuilds every story of the suite. It finds the suite with `wopee_fetch_analysis_suites` and adds test cases with `wopee_generate_artifact` (`TEST_CASES`, `selectedUserStories`, `instructions`).

## 2. From a bug fix to a retest { #bug-fix-to-retest }

**Use it when** a fix is deployed and you want the tests that cover the fixed area run again, with a short report. In a coding agent, the agent can also read the fix in your repository to name the area.

```text
I fixed the bug where the cart total ignored the discount; the fix is deployed to staging.
Find the Wopee.io tests that cover the cart and the discount, list them with their latest
status, and wait for my OK. Then run them, wait for every verdict, and report what passed
and what failed, with the failing step.
```

The agent calls:

1. `wopee_fetch_test_inventory`, optionally with `analysisIdentifier`: every test case with its user story, name, latest status, and the suite UUID and identifier of its analysis.
2. `wopee_fetch_artifact` with `type: USER_STORIES` and the `suiteUuid`, when the names are not enough to tell what a test covers.

**Checkpoint: confirm the list.** The agent lists the test cases it picked (for example `US003:TC002`), with their analysis and latest status. Remove any you don't need: each test uses steps. If no test covers the area, the agent says so and offers [flow 1](#spec-to-tests) instead of running something else.

When you confirm, the agent calls:

1. `wopee_dispatch_agent` with `suiteUuid`, `analysisIdentifier` and `testCases`. One call per analysis; the project accepts one dispatch every 10 seconds, and the server retries automatically.
2. `wopee_wait_for_execution` for each dispatch, called again while the runs are still running.
3. `wopee_fetch_executed_test_cases` with the `executedTestCaseUuid` of each failed run, for the failing step and expected versus actual.

**Checkpoint: read the report.** The agent reports each test with its verdict. `INCOMPLETE` means the run could not prove a result: it says nothing about the fix, so run that test again later. A test that failed before the fix and passes now is the retest you wanted.

## 3. From failed tests to issues in your repository { #failed-tests-to-issues }

**Use it when** a test plan or a batch of runs left failures, and you want them filed as issues in the team's repository, one per cause, not one per test.

```text
Look at the recent Wopee.io runs. For every failed test, read the agent's report,
group the failures by cause, and draft one GitHub issue per cause: a title, the tests
affected, the failing step and expected versus actual. Show me the drafts.
Do not file anything until I approve.
```

The agent calls:

1. `wopee_fetch_recent_executions`: the 20 newest runs in the project with their verdict, a short report and the `executedTestCaseUuid`, `analysisSuiteUuid` and analysis identifier of each run.
2. `wopee_fetch_executed_test_cases` for each failed run, with `suiteUuid` (the run's `analysisSuiteUuid`), `analysisIdentifier` and `executedTestCaseUuid`: the full agent report.
3. No tool: the agent groups the failures by cause, for example the same failing step or the same error on the same page, and writes the drafts. It puts `INCOMPLETE` runs aside, because they say nothing about your app.

**Checkpoint: approve the drafts.** For each draft, decide whether it is a bug in the app or a problem in the test. File only bugs in the app; fix test problems in the test. See [Read your first results](../../first-green-test/read-your-first-results.md). Then say which drafts to file:

```text
File drafts 1 and 3 with the label bug.
```

The agent calls `wopee_create_github_issue` for each approved draft, with `title`, `body`, `labels` and the `executedTestCaseUuid` of one run of the group. Wopee.io adds the failing step, expected versus actual, the failing step's screenshot and a link to the run. The body names the other runs of the group.

- **One repository.** The tool files issues only in the repository connected to the project, with the Wopee.io GitHub App, and names you as the requester. To file elsewhere, the agent needs its own GitHub tools.
- **Avoid duplicates.** If your agent can read your GitHub issues with its own tools, ask it to look for an open issue on the same cause before it drafts a new one.
- **Older runs.** `wopee_fetch_recent_executions` returns the 20 newest runs. For older ones, name the analysis: the agent reads it with `wopee_fetch_executed_test_cases`. Or open the results in Commander.

## Reuse the flows { #reuse-the-flows }

To avoid repeating the guards in every prompt, put them in the instruction file your agent reads on every request: `.github/copilot-instructions.md` or `AGENTS.md` for GitHub Copilot, `CLAUDE.md` for Claude Code, your rules for Cursor. For example:

```markdown
## Wopee.io
- Use the `wopee` MCP server for end-to-end tests. Start with wopee_setup_check.
- Use the read tools first. Start runs, analyses or generations, and file GitHub issues,
  only when I ask, after you show me what you will run or file.
- After wopee_dispatch_agent, call wopee_wait_for_execution again until every run has a verdict.
  Report PASSED, FAILED and INCOMPLETE as they are.
- Never use USER_STORIES_WITH_TEST_CASES, TEST_CASE_STEPS or mode CREATE on an existing suite unless I ask.
```

Instructions guide the agent but do not enforce anything, so keep tool approval on for the write tools.

In VS Code you can also save a flow's prompt as a prompt file, for example `.github/prompts/wopee-retest.prompt.md`, and run it with `/wopee-retest` in the chat. VS Code runs prompt files in **Local** sessions only. See [Prompt files](https://code.visualstudio.com/docs/copilot/customization/prompt-files){: target="\_blank"} in the VS Code documentation.

## Related topics

- [Prompt library](prompt-library.md)
- [Tools reference](tools-reference.md)
- [How test runs work](index.md#how-test-runs-work)
- [Plans and limits](../../get-started/plans-and-limits.md)
- [GitHub Copilot](github-copilot.md)
- [Troubleshooting](troubleshooting.md)
