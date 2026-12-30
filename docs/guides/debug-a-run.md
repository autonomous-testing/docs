---
title: Read a run and debug a failure
description: "Read a Wopee.io test run: Report, Steps, Playwright report, full log and trace, bug or test problem, and analysing it with an AI assistant, MCP and gh."
type: How-to
updated: 30 December 2026
---

# Read a run and debug a failure

A test went red and you want to know why. This page shows where each part of a run is in Commander, how to get the full log and the Playwright trace, and how to decide whether the app has a bug or the test needs a fix.

!!! info "For product owners and CTOs"

    Every run keeps its evidence: the agent's report, a screenshot of each step, the full log and a Playwright trace. A red result is a question, not an answer. Read it before anyone files a bug or changes a test. The trace is kept for only 3 days, so download it while it is there for any failure you want to keep.

## What this page covers

This page covers the run panel, why the report and the step list count differently, the full log, the trace, how to tell a bug from a test problem, how to tell the agent that a message is not a failure, how to let an AI assistant analyse a run, and where to get help. For the first look at a red result, see [Read your first results](../first-green-test/read-your-first-results.md).

## The run panel { #the-run-panel }

_Also called: run details, test result, run report, where are the results, open a run._

In the analysis workspace, click a test. Its panel shows **Steps** (the test's own steps and description) and, under **Test Runs:**, one entry per run, such as _Run 3_ with the time it finished. Run 1 is the oldest. Click a run to open it. A row of views sits under it:

![The run panel of a test in Commander: Test Runs with Run 12 selected, and the Report, Steps, Playwright report and Logs tabs above the report](../img/guides/debug-a-run/run-panel.webp){ width="728" height="410" loading="lazy" }

| View                     | What it shows                                                                                                                              |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Report**               | The agent's report: the verdict, **Detailed Steps** with what was expected and what was verified, **Issues Encountered** and a final analysis. |
| **Steps**                | What the run recorded, step by step, each with its screenshot.                                                                             |
| **Playwright report**    | Playwright's own list of actions, each with its result and duration. Offered when the run produced Playwright steps.                        |
| **Logs ▾**               | The run's full log. Hover the arrow for **Open GitHub Actions run** (runs in GitHub Actions only), **Download trace** and **Open Trace Viewer**.                          |
| **Create GitHub issue**  | Files the failure as an issue in the project's linked repository. Shown on a failed run when the project has a linked repository.          |

**Create GitHub issue** asks for a **Title**, optional **Notes** and **Labels**. Wopee.io adds the failing step, expected versus actual, the failing step's screenshot and a link to the run.

A note above the report says when a run was not an ordinary one: a **Strict** or **Hybrid** run, a test Strict did not run, or a repair. Their reports are shorter: one row per saved step, and for a failed step what it means and what to do next. See [Read a Strict or Hybrid report](../concepts/run-modes.md#reports).

Clicking a step opens the older test-case dialog. There, and in the legacy analysis view, the same views are icons at the top: **Test report**, **Playwright report**, **Code** and **Logs**, a ▾ menu for the GitHub Actions run and the trace, and a bug icon for **Create GitHub issue**.

## Why the report and the steps count differently { #two-numberings }

_Also called: step numbers don't match, report shows 8 steps but the log shows 80, which step failed, step count, step marks._

The report and the step list number different things:

- **Report** › **Detailed Steps** is the agent's own account. It has one entry per business step of the test, such as "sign in" or "add to cart": _Step 1_, _Step 2_ and so on, each with its **Expected Outcome** and **Verification**.
- **Steps** lists what the run recorded. For a test without saved steps, that is every action the agent took in the browser, each with its screenshot. For a scripted test, it is the test's saved steps. One step of the test, such as "sign in", is several actions: open the page, type the e-mail, type the password, click **Sign in**, check the result.
- **Logs** shows everything the run did, line by line, so it is longer still.

So a report with 8 steps, a **Steps** list with 30 entries and a log with hundreds of lines is normal. To find a failure, start in the report, then look for the matching screenshot in **Steps**.

Each step in **Detailed Steps** carries a mark. A mark says whether the step's **Expected Outcome** happened, not only whether its action ran:

| Mark | Meaning                                                                                                                                          |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| ✅   | The expected outcome happened and still held.                                                                                                     |
| ❌   | The action ran, but the expected outcome did not happen, for example a click that left the page where it was.                                   |
| ⚠️   | The expected outcome happened, then was undone or overwritten. A note can name the step that did it, for example _"value later overwritten: step 9's entry landed in"_ the same field. |
| ⏭️   | The step was not performed.                                                                                                                      |

After the run, Wopee.io checks each ✅ against the run's record and the step's own **Verification**, and replaces the mark when they disagree. It never turns a ❌ into a ✅, and it does not change the verdict.

## The full log { #full-log }

_Also called: log, logs, full log, console output, GitHub Actions log, raw log, agent log._

Click **Logs**. It is greyed out until the run has a log. While the run is going, the log streams in. When it has finished:

- **Copy** copies the log, for example to give it to your coding agent.
- **Refresh** loads it again. GitHub publishes a log a moment after the run ends, so a log that is not there yet usually is after a refresh.
- A very long log shows only its last part, and **Copy** reads **Copy (truncated)**. For the whole log, hover **Logs ▾** and click **Open GitHub Actions run**. It opens the run in the project's GitHub repository, where you can read and download the complete log. You need access to that repository: see [Get access to the project repository](../ai-agent.md#repository-access). A headed run usually runs on Wopee.io's own runners instead of GitHub Actions. It has no **Open GitHub Actions run**, and only the last part of its log is kept.

![The Logs menu open on a run: Open GitHub Actions run, Download trace with its size and the date it is kept until, and Open Trace Viewer](../img/guides/debug-a-run/logs-menu.webp){ width="784" height="318" loading="lazy" }

What the messages mean:

| Message                                                         | Meaning                                                                                       |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| _"Logs are not ready yet. The run may still be in progress."_   | The run has not produced output yet, or GitHub has not published it. Click **Refresh** later. |
| _"These logs are not available from GitHub."_                   | GitHub no longer has the log, or does not show it. The report and the steps are still there.   |

## The trace { #trace }

_Also called: trace, Playwright trace, trace.zip, Trace Viewer, replay the run, network requests, browser console._

The trace is the run's Playwright trace. In the Trace Viewer you step through the browser actions and see the page, the network requests and the browser console at each one. It answers questions the screenshots cannot, such as whether a request failed or the page was still loading.

![Opening the trace: the run Report, the Logs menu with Download trace and Open Trace Viewer, then the Trace Viewer waiting for the trace file](../img/guides/debug-a-run/open-trace-viewer.webp){ width="700" height="427" loading="lazy" }

1. Open the run and hover **Logs ▾**.
2. Click **Download trace**. The line under it shows the size and how long the trace is kept.
3. Click **Open Trace Viewer**. It opens [trace.playwright.dev](https://trace.playwright.dev/){: target="\_blank"} in a new tab. Drop the downloaded file into it. The Trace Viewer opens the file in your browser and does not upload it.

Or open it on your computer with Playwright:

```bash
npx playwright show-trace <downloaded-file>.zip
```

**Traces are kept for 3 days.** When **Download trace** is greyed out, its tooltip says why:

| Tooltip                                          | Meaning                                                         |
| ------------------------------------------------ | --------------------------------------------------------------- |
| _"Trace is still uploading"_                     | The run has just ended. Hover again in a minute.                |
| _"Trace expired. Traces are kept for 3 days"_    | The trace is gone. Run the test again to get a new one.         |
| _"No trace was stored for this run"_             | The run did not save a trace, for example an older run.         |

## Bug or test problem? { #triage }

_Also called: why red, why did it fail, bug or test, is it the app or the test, triage, false failure, flaky test._

Every red result is one of three kinds. Each needs a different next step:

| Kind                      | How to recognise it                                                                                                          | Next step                                                        |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **A bug in your app**     | **Issues Encountered** describes something the app did wrong, or a ❌ step names a value the app should have shown.          | Confirm it by hand, then report it, for example with **Create GitHub issue**. |
| **A test problem**        | The verdict is **Failed**, but **Issues Encountered** says _None observed_ or describes the test, not the app.              | Fix the test or the project context, then re-run the test.        |
| **No result**             | The verdict is **Incomplete**, the run is **Stopped**, or a message such as _"Login failed."_ names the cause.               | Fix access or the test environment, then re-run the test.         |

The details and the signs of each kind: [Three kinds of red](../first-green-test/read-your-first-results.md#three-kinds-of-red).

When the report does not settle it, go one level deeper:

1. Find the first ❌ step in **Detailed Steps**. Compare its **Expected Outcome** with its **Verification**.
2. Open **Steps** and find the screenshot of that moment. Is the page the one the test expected? Is the value on it wrong, or is the test looking for the wrong thing?
3. If the page looks right but the test still failed, read the **log** around that step, or open the **trace** and look at the network requests and the console at that action.
4. Run the test again. A real bug fails the same way. A result that changes from run to run points at test data, timing or the test environment.

### The app changed on purpose { #app-changed }

_Also called: update the test, broken test, outdated steps._

When a scripted test fails because your app was changed on purpose, click **Repair** on its latest run. The AI agent runs the test again, and if it passes, its steps replace the saved ones. You can undo it. See [Repair a test after your app has changed](../concepts/run-modes.md#repair).

### Mark a tolerated message as not a failure { #not-a-failure }

_Also called: known issue, expected error, ignore this message, accepted behaviour, by design, not a bug._

Sometimes the app shows something that looks wrong but is intended or accepted: a warning banner, a known message, a rounded price. The agent treats it as a bug until you tell it otherwise.

Tell it once, for every test: add a line to the **By design (not a bug)** section of the [project context](project-context.md#optional-sections), under **More** › **Settings** › **General**. Say what the app shows and that it is not a failure, for example: _"A yellow 'Maintenance tonight' banner can show at the top of every page. It is not an error; ignore it."_ Runs that start after you save it use the new text. Then re-run the test. More: [It is by design](../first-green-test/read-your-first-results.md#by-design).

## Analyse a run with an AI assistant { #ai-assistant }

_Also called: AI triage, ask Copilot why it failed, summarise the log with AI, gh run view, gh run download, group failures, compare runs._

A long log is slow to read by hand. An AI assistant with the Wopee.io MCP server reads the run's report for you. With the GitHub CLI, it also reads the full log and the trace from the project's repository. You get a short answer: where the run went wrong and whether it looks like a bug or a test problem.

### What you need { #ai-assistant-setup }

- **The Wopee.io MCP server** in your assistant: see [Wopee.io MCP server](wopee-mcp/index.md). A **Read only** connection is enough, because the prompts below only read.
- **Optional: the GitHub CLI** [`gh`](https://cli.github.com/){: target="\_blank"}, for the full log and the trace. Sign it in to the host of the project's repository:
    - On github.com: `gh auth login`
    - On GitHub Enterprise Server: `gh auth login --hostname <your GitHub host>`

    You need access to the repository, as for [the full log](#full-log). `gh` runs on your computer, so use an assistant that can run commands, such as a coding agent. Without `gh`, copy the log with **Logs** › **Copy** and paste it into the chat.

### Where the assistant finds each part { #ai-assistant-sources }

| Part of the run                                     | How the assistant reads it                                |
| --------------------------------------------------- | --------------------------------------------------------- |
| Verdict and the start of the report, 20 newest runs | `wopee_fetch_recent_executions`                           |
| Full report of each run of one analysis             | `wopee_fetch_executed_test_cases`                         |
| Full log                                            | `gh run view <run ID> -R <owner>/<repo> --log`            |
| Trace                                               | `gh run download <run ID> -R <owner>/<repo> -p "trace-*"` |

- **The run ID and the repository.** Open the run, hover **Logs ▾** and click **Open GitHub Actions run**. The link holds both: it starts with `https://<host>/<owner>/<repo>/actions/runs/<run ID>`. Paste the link into the prompt, and the assistant takes them from it.
- **Without the link.** The title of a test's GitHub Actions run names the test and ends with `[#` and the first 8 characters of the run's `executedTestCaseUuid`, for example `Analysis - A001 (US001:TC002), agent [#5799729a]`. The MCP tools return that `executedTestCaseUuid`, so the assistant can match the run in `gh run list -R <owner>/<repo> --json databaseId,displayTitle`.
- **On GitHub Enterprise Server**, put the host in front: `-R <host>/<owner>/<repo>`.
- **The trace** is the artifact `trace-<executedTestCaseUuid>-a1.zip`. `gh` unpacks it into a folder of that name, with the browser actions, the network requests and the console messages as text files. The assistant reads them there. To open the trace in the Trace Viewer, use **Download trace** in Commander: see [The trace](#trace). Traces are kept for 3 days.

!!! note "Headed runs have no GitHub Actions run"

    A headed run usually runs on Wopee.io's own runners instead of GitHub Actions. It has no **Open GitHub Actions run**, and only the last part of its log is kept: see [The full log](#full-log). `gh` has nothing to fetch for it. The assistant still reads the report through the MCP server, and you can paste the log from **Logs** › **Copy**.

### Prompts { #ai-assistant-prompts }

Name Wopee.io in the prompt, so the assistant uses the MCP tools. Replace the parts in `< >`. Without `gh`, leave out the sentences about the log and the trace.

**Why did this run fail?**

```text
Why did this Wopee.io run fail? Test: <US003:TC002>. GitHub Actions run: <the Open GitHub Actions run link>.
Read the run's full report with the Wopee.io MCP tools. Then read its log with gh run view --log, and download its trace with gh run download -p "trace-*".
Tell me in plain words at which step it went wrong, what the page, the network requests and the console showed there, and whether it looks like a bug in the app or a problem with the test.
```

Tools: `wopee_fetch_recent_executions` (finds the run) → `wopee_fetch_executed_test_cases` (its full report) → `gh run view` and `gh run download`.

**Group this week's failures by cause**

```text
Group this week's failed Wopee.io runs by cause. Read the runs of every analysis, not only the 20 newest runs.
For each group, list the tests and the number of runs, quote the error or the failing step from one report, and say whether it looks like a bug in the app, a test problem or no result (access or the test environment).
For a group whose reports do not name the cause, read the log of one of its runs with gh run view --log. The project's repository: <owner/repo>.
```

Tools: `wopee_fetch_analysis_suites` → `wopee_fetch_executed_test_cases` for each analysis, keeping the runs of this week → `gh run list` and `gh run view` for one run per group. `wopee_fetch_recent_executions` alone returns only the 20 newest runs in the project.

**Compare a passing and a failing run of the same test**

```text
Compare the last passing and the last failing Wopee.io run of <US003:TC002>. Read both full reports with the Wopee.io MCP tools and find the first step where they differ.
Then find both GitHub Actions runs in <owner/repo>: each run's title ends with [# and the first 8 characters of its executedTestCaseUuid. Read both logs with gh run view --log and compare them around that step.
Tell me what changed: the app, the test data, the timing or the test itself.
```

Tools: `wopee_fetch_analysis_suites` → `wopee_fetch_executed_test_cases` (every run of the test's analysis, each with its verdict and report) → `gh run list` → `gh run view` for each run.

The same prompts are in the [Prompt library](wopee-mcp/prompt-library.md#analyse-a-failed-run). When you know the cause, go back to [Bug or test problem?](#triage) for the next step.

## Get help { #get-help }

_Also called: explain this failure, ask AI, Assistant, help me debug, coding agent, support._

**The Assistant.** When a run finishes, the **Assistant** shows a card with the number of passed and failed tests. When tests failed, click **Explain failures**: the Assistant writes a summary of the failures under the card. It is written once per run, and only project editors can ask for it. For runs the Assistant started itself, it writes the summary without being asked. On the Assistant's start screen, **Explain failures** asks the same about the latest run.

**Your coding agent.** Give your coding agent the evidence and ask it to find the cause:

1. In the run, click **Logs** and then **Copy**. For the whole log of a run in GitHub Actions, download it from **Open GitHub Actions run**.
2. If it helps, download the trace too and save it in your project folder.
3. Paste the log into your coding agent, with the name of the test and what you expected:

```text
This Wopee.io test failed. Here is the run's log. Tell me whether the app has a bug
or the test is wrong, and point me to the step where it went wrong.
```

With the [Wopee.io MCP server](wopee-mcp/index.md) set up, your coding agent can read the run itself: `wopee_fetch_recent_executions` finds the failed run, and `wopee_fetch_executed_test_cases` returns its full report. Set it up with `npx -y @wopee-io/init@latest`: see [Set up Wopee.io with your coding agent](../agent-setup/index.md). Prompts that also read the log and the trace: [Analyse a run with an AI assistant](#ai-assistant).

**Our team.** Write to [help@wopee.io](mailto:help@wopee.io) with the link to the run. Copy it from your browser's address bar while the run is open. Add the Commander and API versions from **?** › **About Wopee.io Commander**, or paste the text from its **Copy diagnostics**: see [Which version am I on?](../troubleshooting/commander.md#which-version)

## Related topics

- [Run tests and test plans](run-tests.md)
- [Run modes: Adaptive, Hybrid and Strict](../concepts/run-modes.md)
- [Read your first results](../first-green-test/read-your-first-results.md)
- [Verdict Integrity](../concepts/verdict-integrity.md)
- [Project context](project-context.md)
- [Intent-driven and Scripted Tests](../concepts/intent-and-scripted-tests.md)
- [Troubleshooting Commander](../troubleshooting/commander.md)
