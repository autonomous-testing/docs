---
title: Run tests and test plans
description: "Start Wopee.io test runs and test plans: which way saves steps, plan order, Run Queue Sequential and Parallel, create-then-edit tests, stopping, schedules."
type: How-to
updated: 30 December 2026
---

# Run tests and test plans

Once your tests exist, most of the work is running them: one test after a fix, a few before a release, a plan every morning. This page shows each way to start a run and what it does to your tests, the order a test plan runs in, and how to run tests that depend on each other.

!!! info "For product owners and CTOs"

    Put the tests that protect your main flows into one test plan and schedule it every day. A plan runs the same tests the same way every time, so a red result the next morning points at a change in the app, not at how someone started the run. Decide whether your tests may share data. If they do, the plan must run them one by one, in a fixed order.

## What this page covers

This page covers the ways to start a run, the run mode, test plans, the order and the queue, tests that depend on each other, how to stop runs, the limits on starting runs, and daily runs. To read a finished run and find out why it failed, see [Read a run and debug a failure](debug-a-run.md).

## Ways to start a run { #ways-to-start }

_Also called: run a test, run several tests, run all, bulk run, re-run, play button, does this save steps._

A test without steps is an intent-driven test: the agent works out the clicks on every run. A passing run saves its steps, which turns the test into a scripted test, unless you switch that off in the run dialog. The difference is explained in [Intent-driven and Scripted Tests](../concepts/intent-and-scripted-tests.md).

![The Run test case dialog for a test that already has steps, with the Run mode choice of Adaptive, Hybrid and Strict, the Interactive run (headed) switch and the Cancel and Run buttons](../img/guides/run-tests/run-test-case-dialog.webp){ width="500" height="368" loading="lazy" }

| How you start it                                                                                            | Tests                          | A test without steps                                                                                                               |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| ▶ on a test card that has never run, or **Run** in an open test                                             | One                            | Runs. **Save steps from this run** is on by default: if the run passes, its steps are saved. Switch it off to keep the test intent-driven. |
| **Scenarios**: tick the tests, click **Run (N)**                                                            | Several                        | Runs. The dialog marks it _(no steps)_. If the run passes, its steps are saved.                                                    |
| **Run all** link in an analysis e-mail, confirmed with **Run all** in the *Run all N tests?* dialog         | Every test of the analysis     | Runs. If the run passes, its steps are saved.                                                                                                     |
| A test plan: **Run now** in the **Test Plans** list, **Run** on the plan's **Settings** tab, or its schedule | Every test in the plan         | Runs. If the run passes, its steps are saved.                                                                                      |
| The **Assistant**, or your coding agent through the Wopee.io MCP server                                     | One or several                 | Runs. If the run passes, its steps are saved.                                                                                                     |

The ▶ button and **Run** open the **Run test case** dialog. **Run mode** decides how much AI takes part: see [Choose the run mode](#run-mode). **Save steps from this run** shows for a test that has no steps yet, and for one whose steps must be saved again before it can run in Strict. **Interactive run (headed)** opens a browser you can watch and take over; switch it off for a headless run. It shows only in Adaptive.

To keep a test intent-driven, run it on its own with **Save steps from this run** switched off. The other ways to start a run in Commander have no such switch.

In the legacy analysis view, selecting several tests and running them asks you to upgrade below Premium. Start them from **Scenarios** instead.

To run a test from your coding agent, see [Run tests from your coding agent](../first-green-test/after-your-first-analysis.md#coding-agent).

## Choose the run mode { #run-mode }

_Also called: Strict, Hybrid, Adaptive, run without AI, faster runs._

A test with saved steps can run in three modes:

| Mode | How the saved steps run |
| --- | --- |
| **Adaptive** (default) | The AI agent performs them and works around changes in your app. |
| **Hybrid** | They run as written. AI does only what a step does not have saved, such as answering a visual check. |
| **Strict** | They run exactly as written, with no AI model. This is the fastest mode. |

Set the mode for the whole project under **More** › **Settings** › **Skills** › **Run Mode**, for one plan on its **Settings** tab, or for one run in the run dialog. A test that needs AI does not run in Strict: the dialog asks you to use another mode, and a scheduled plan shows the test as **Not run**. Which tests that concerns, and how to fix a test after your app has changed: [Run modes](../concepts/run-modes.md).

## Test plans { #test-plans }

_Also called: suite, test suite, regression set, smoke test, group of tests, collection._

A test plan is a saved list of tests that you run with one click or on a schedule. A plan can hold tests from several analyses.

**Create a plan.** Open the **Test Plans** tab and click **New test plan**. In a narrow window, **Test Plans** is under **More**. Give it a name, for example _Daily smoke test_, and click **Create**.

**Add tests.** Open the plan and go to its **Scenarios** tab. Tick the tests and click **Add to test plan**. From the analysis board, you can also add one test: open its **⋮** menu and choose **Add to test plan…**.

**Remove tests.** In the plan's **Scenarios** tab, tick the tests and click **Remove from test plan**. **Show already added** narrows the table to the tests in the plan.

**Run it.** Click **Run now** on the plan's row in the **Test Plans** list, or **Run** on the plan's **Settings** tab. **Run (N)** is hidden inside a plan, because that table lists every test of the project, not only the plan's.

**Choose its run mode.** On the plan's **Settings** tab, pick **Adaptive**, **Hybrid** or **Strict** under **Run Mode**. It applies to every run of the plan. When the plan is set to Strict and some of its tests need AI, a warning there says so.

**Schedule it.** On the plan's **Settings** tab, click the pencil next to **Schedule** (it reads **Schedule: Not scheduled** until you set one). Pick **Every hour**, **Every day**, **Every week**, **Every month** or **Custom** (a cron expression), then click **Save schedule**. The dialog says which time zone it uses. **Remove schedule** in the same dialog stops it.

![Creating the test plan Daily smoke test, adding two tests on its Scenarios tab, and setting the schedule to Every day at 02:00](../img/guides/run-tests/create-and-schedule-test-plan.webp){ width="700" height="427" loading="lazy" }

**Check the results.** The **Test Plans** list shows each plan's **Last Run** and **Next Run**. The plan's **Settings** tab shows its **Run history**, with the **Result** and **Pass rate** of each run. Every plan run also appears in **Runs** as one run.

## Order and queue { #order-and-queue }

_Also called: order, sequence, run in order, one after another, run order, priority, sequential, parallel._

**A plan runs all its tests, in the order they were added.** There is no control to reorder them or to run only part of a plan. Tests are grouped by analysis: the tests of the analysis you added first run first, in the order you added them, then the tests of the next analysis. Each test runs with the settings of its own analysis: its starting URL, test account and variables.

To move a test to the end of the plan, remove it and add it again.

**The Run Queue decides whether the tests run one by one or all at once.** It is a project setting, and it applies to test plans and to every other start of several tests. Open **More** › **Settings** › **Skills**. Only project admins can change it.

![Project Settings, Skills tab: Agent Skills set to Off, Run Queue set to Sequential, and the Stop queue on failure checkbox](../img/guides/run-tests/settings-skills.webp){ width="636" height="459" loading="lazy" }

| Setting                                    | What a plan run does                                                                                                                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Sequential** (default)                   | The first test starts. The others show as **Queued** and start one by one, each after the previous test has its final verdict and, with **Auto-update**, its skill update is committed. They run oldest first, in the order they were sent: for a plan, the plan's order. |
| **Parallel**                               | Every test starts at once, each as its own run. The order does not matter, and tests must not depend on each other. How many really run at the same time depends on free test runners; the rest wait for a runner. |
| **Stop queue on failure** (Sequential only) | When a test ends **Failed** or **Incomplete**, or the run errors out, every test still **Queued** in that run becomes **Stopped**. Unchecked, the next test starts anyway. |

**Run (N)** in **Scenarios** also makes one queue for the whole selection. When the order matters, use a test plan: it is the only way to fix the order.

**Speed and cost.** Each test is one run in both queue settings, so the queue does not change how a single run is executed or counted. Only the total time differs. To make each run shorter, use the [Strict run mode](../concepts/run-modes.md). A **Sequential** batch takes at least the sum of its runs, plus processing between them: ten five-minute tests take 50 minutes or more. A **Parallel** batch takes about as long as its slowest test, if enough runners are free.

### Stop queue on failure { #stop-queue-on-failure }

With **Stop queue on failure** checked, a test that ends badly stops the rest of its queue: all tests still **Queued** in that batch become **Stopped**, and the batch shows as failed. A test ends badly when its verdict is **Failed** or **Incomplete**, or when the run errors out. Not only **Failed** counts: an **Incomplete** verdict from [Verdict Integrity](../concepts/verdict-integrity.md), a cancelled job or a run that never reported back stop the queue too.

Unchecked, a failed test does not hold up the queue: the next test starts as soon as the failure is recorded.

A test that Strict did not run (**Not run**) does not stop the queue: it says nothing about your app. See [Not run](../concepts/run-modes.md#not-run).

Two exceptions:

- If Wopee.io fails to process a finished test, the remaining queued tests are stopped even when **Stop queue on failure** is unchecked.
- A failed skill commit does not stop the queue.

The checkbox is hidden when **Parallel** is selected, but its saved value is kept and still applies to the scenarios the agent runs after a crawl. Those are always queued one by one, even on a **Parallel** project.

Turn it **on** when:

- an early failure makes the rest meaningless, for example a broken sign-in;
- you run **Auto-update** batches, so a failing run does not keep feeding the rest of the batch. Its own skill update is still committed, so review it;
- you run a short smoke or gate suite.

Turn it **off** when:

- you want the full list of failures, for example in a nightly regression run;
- you measure the effect of skills, because stopping early drops the later results.

A stopped queue is a partial result: tests that never ran are untested, not passed. Rerun the full set after the fix.

### What counts as started together { #started-together }

The Run Queue applies to tests that are **started together**: in one click, one run request or one test plan. Each start makes its own queue. A second start in the same project within 10 seconds of the previous one is refused (see [Limits](#limits)). Starts further apart each make their own queue and run at the same time, also on a **Sequential** project.

| How you start tests | Queues |
| --- | --- |
| Run one test | Starts at once. |
| Select several tests in an analysis and run them | One queue. |
| **Run all N tests** in the analysis workspace | One queue. |
| Run a test plan | One queue across all analyses in the plan. |
| **Run (N)** in **Scenarios** with tests from several analyses | One queue across all the selected tests. |
| Scenarios the agent runs automatically after a crawl (up to 4 by default) | Their own queue, always run one by one, even on a **Parallel** project. |

To run a mixed selection strictly one at a time, put the tests into a test plan and run the plan.

### Runs that never report back { #runs-that-never-report-back }

If a running test's workflow finished without reporting back, Wopee.io closes it as **Incomplete** automatically, usually a few minutes after GitHub reports the run as completed. If GitHub never created a workflow run for the start, it is closed after about 15 minutes. Only then does the queue continue, or stop if **Stop queue on failure** is checked.

A run that GitHub still reports as queued or in progress, for example while it waits for a free runner, is never closed automatically, however long it takes. A **Sequential** queue waits behind it. A longer time limit applies only when GitHub cannot be asked about the run at all.

### Run Queue and Agent Skills { #queue-and-skills }

The Run Queue sits next to the [Agent Skills](../concepts/agent-skills.md) setting, because the order of runs decides whether a test can use what an earlier test in the same batch just learned.

With **Auto-update** and **Sequential**, Wopee.io commits a run's skill update before it starts the next test in the queue. The next test uses the repository after that commit, so it can use what the previous test learned. This is what the **Sequential** help text means by "each run benefits from skills learned in previous runs".

| Combination | Effect | Use it for | Watch out for |
| --- | --- | --- | --- |
| **Auto-update** + **Sequential** | Each test in the batch starts with the skills committed by the tests before it, and a wrong lesson spreads the same way. **Stop queue on failure** ends the batch at the first Failed or Incomplete run, but that run's update is still committed, and lessons from passed runs are never stopped. | Learning batches, with **Stop queue on failure** checked. | Tests run one at a time, so the batch takes longer. Review the commits after the batch. |
| **Auto-update** + **Parallel** | Every test can still commit one skill, so the next batch starts with what this batch learned. Tests inside this batch do not see each other's updates. If two tests update the same skill, the later commit replaces the earlier one completely. | Rarely useful: only when the tests touch unrelated parts of the app. | Tests in the batch do not learn from each other, and two updates to the same skill overwrite each other completely. The next batch does see the surviving updates. |
| **Read-only** + **Parallel** | All tests read the same reviewed skills. Fast, and nothing is written. | Fast regression on reviewed skills. | Tests must not share accounts or data whose state they change. |
| **Read-only** + **Sequential** | No learning between tests. | Tests that share accounts or data, or a test environment that cannot take many runs at once. | Order gives no learning benefit here. |
| **Off** + either | No skills. The queue only controls order and load. | | |

The agent itself does not know the Run Queue mode. Ordering and stopping are handled by Wopee.io between runs. Only a **Sequential** batch passes lessons from one test to the next. Separate starts run at the same time and start from the same skills; later starts see what earlier batches committed.

Which skills mode to use at which stage: [Agent Skills: good practices](agent-skills.md#choose-a-mode-for-each-stage).

### Make tests safe to run in parallel { #parallel-safe }

Before you switch a project to **Parallel**:

- Each test creates the data it needs and gives new records a unique suffix.
- Tests that change an account's state (cart, profile, settings) use different accounts.
- No test relies on another test having run first.
- Nobody deploys to the test environment during the run.

A good check: run the suite once **Sequential** and once **Parallel**, both on **Read-only**. If verdicts change, some test depends on state left by another test. Fix the test, not the order.

## Tests that depend on each other { #dependent-tests }

_Also called: dependent tests, create then edit, chained tests, setup test, test data from another test, pass data between tests._

A common pair: one test creates a record, a second test edits it. Run on their own, both pass. Run together in a plan, the edit test fails. The usual causes:

- The project's Run Queue is **Parallel**, so both tests start at once and the record does not exist yet when the edit test looks for it.
- The edit test runs first: it was added to the plan first, or it belongs to an analysis that was added before the create test's analysis.
- The create test failed, and the edit test ran anyway.
- The edit test looks for a name the create test does not use.

To run them as a pair today:

1. Keep both tests in the same analysis, so the plan cannot put another analysis between them.
2. Give the record a name both tests know. Write the same fixed name in both descriptions, or use a [variable](../concepts/intent-and-scripted-tests.md#variables) such as `${TEST_CUSTOMER_NAME}` in both.
3. Create a test plan. Add the create test first, then the edit test.
4. Under **More** › **Settings** › **Skills**, set **Run Queue** to **Sequential** and check **Stop queue on failure**. When the create test fails, the edit test becomes **Stopped** instead of failing for a record that does not exist. The setting applies to the whole project.

A test cannot yet hand a value to the next test, such as the ID or the order number the first test created. When the edit needs such a value, write **one test that creates the record and then edits it**. It is also the safer choice when the pair must never be split.

Clean up what the tests create. Delete the record at the end of the edit test, or in a third test added last, or your test environment fills up with test records.

## Stop runs { #stop-runs }

_Also called: cancel a run, abort, stop all, dequeue, stop the queue, kill a run._

| Where                                                       | Control                                                                         | What it stops                                                     |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| An open test in the analysis workspace                      | **Stop** next to the test's title, or **Stop run** in the test's **⋮** menu     | That test's run                                                   |
| The analysis **Overview**                                   | **Stop scenario runs**                                                          | Every queued or running test of the analysis                       |
| The legacy analysis view, above the test list               | **Stop queue**, then **Stop all** in *Stop all queued tests?*                   | The running test and every queued one                              |
| The legacy analysis view, a test's menu                     | **Stop/Dequeue**                                                                | That test, running or queued                                      |

**Stop all** stops the current test and cancels every queued one. **Stop/Dequeue** works on a single test.

Stopping marks the tests **Stopped** in Commander at once. It does not cancel a job that is already running in the cloud. That run keeps going, its result can replace **Stopped**, and with **Auto-update** it can still commit a skill update. To prevent that, switch Agent Skills to **Read-only** before it finishes.

## Limits { #limits }

_Also called: rate limit, Dispatch rate limit exceeded, too many runs, how much does a run cost, steps._

- **One start every 10 seconds per project.** A second start within 10 seconds is refused with _"Dispatch rate limit exceeded, please wait N seconds before dispatching again"_. Wait and start again. Running a test plan, by hand or on its schedule, is not held back by this limit.
- **Steps.** Every run counts against your plan's steps, whoever starts it: a test uses about as many steps as it has, and a plan uses the sum of its tests. On the free plan, 50 steps every 5 hours are shared by all your projects. **Scenarios** shows the step count of each test. See [Plans and limits](../get-started/plans-and-limits.md).
- **Deleted analyses.** A plan skips tests whose analysis was deleted. When none are left, it does not run: _"This test plan has no test cases"_ or _"None of this test plan's test cases are available any more"_.

## Daily runs { #daily-runs }

_Also called: schedule, nightly run, every morning, cron, recurring run, results each morning._

1. Put the tests that cover your main flows into one [test plan](#test-plans). Keep it small enough for your steps. Scheduled runs use steps like any other run, and on the free plan the 50 steps are shared by all your projects: a daily plan of 3 short tests (about 15 to 30 steps) fits with room left for your own runs, a plan of 20 tests does not.
2. If the tests share data, set up the [order and the queue](#dependent-tests) first.
3. Click **Run now** once and check that every test passes before you schedule it.
4. Schedule it **Every day**, at an hour before your team starts work.

Each morning, check the results:

- The **Test Plans** list shows the **Last Run** of each plan with its result.
- The plan's **Run history** shows the result and the pass rate of each day, so you can see when a test started to fail.
- In the **Assistant**, a finished run shows as a card with the number of passed and failed tests, once someone has opened the Assistant in the project. When tests failed, the card offers **Explain failures**.

Commander does not send an e-mail when a scheduled plan fails. To get the results where your team already looks, run the tests from your [CI pipeline](../ci/index.md), or add a step to the project's workflow that [posts the result to Slack or Teams](github-actions-workflow.md#notify-a-chat). To read a failed test, see [Read a run and debug a failure](debug-a-run.md).

## Related topics

- [Read a run and debug a failure](debug-a-run.md)
- [Run modes: Adaptive, Hybrid and Strict](../concepts/run-modes.md)
- [Customize the project's GitHub Actions workflow](github-actions-workflow.md)
- [After your first analysis](../first-green-test/after-your-first-analysis.md)
- [Intent-driven and Scripted Tests](../concepts/intent-and-scripted-tests.md)
- [Agent Skills and Run Queue](../concepts/agent-skills.md)
- [Plans and limits](../get-started/plans-and-limits.md)
- [Run in CI](../ci/index.md)
