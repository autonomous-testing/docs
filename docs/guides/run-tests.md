---
title: Run tests and test plans
description: "Start Wopee.io test runs and test plans: which way saves steps, the order a plan runs in, Run Queue Sequential and Parallel, create-then-edit tests, stopping runs, limits and daily scheduled runs."
type: How-to
updated: 8 December 2026
---

# Run tests and test plans

Once your tests exist, most of the work is running them: one test after a fix, a few before a release, a plan every morning. This page shows each way to start a run and what it does to your tests, the order a test plan runs in, and how to run tests that depend on each other.

!!! info "For product owners and CTOs"

    Put the tests that protect your main flows into one test plan and schedule it every day. A plan runs the same tests the same way every time, so a red result the next morning points at a change in the app, not at how someone started the run. Decide whether your tests may share data. If they do, the plan must run them one by one, in a fixed order.

## What this page covers

This page covers the ways to start a run, test plans, the order and the queue, tests that depend on each other, how to stop runs, the limits on starting runs, and daily runs. To read a finished run and find out why it failed, see [Read a run and debug a failure](debug-a-run.md).

## Ways to start a run { #ways-to-start }

_Also called: run a test, run several tests, run all, bulk run, re-run, play button, does this save steps._

A test without steps is an intent-driven test: the agent works out the clicks on every run. Some ways of starting a run save the steps of a passing run, which turns the test into a scripted test. The difference is explained in [Intent-driven and Scripted Tests](../concepts/intent-and-scripted-tests.md).

| How you start it                                                                                            | Tests                          | A test without steps                                                                                                               |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| ▶ on a test card that has never run, or **Run** in an open test                                             | One                            | Runs. **Save steps from this run** is on by default: if the run passes, its steps are saved. Switch it off to keep the test intent-driven. |
| **Scenarios**: tick the tests, click **Run (N)**                                                            | Several                        | Skipped. The dialog marks it _(no steps)_ and says it will be skipped. Run it with ▶ instead.                                       |
| **Run all** link in an analysis e-mail, confirmed with **Run all** in the *Run all N tests?* dialog         | Every test of the analysis     | Runs. If the run passes, its steps are saved.                                                                                                     |
| A test plan: **Run now** in the **Test Plans** list, **Run** on the plan's **Settings** tab, or its schedule | Every test in the plan         | Runs. No steps are saved, so the test stays intent-driven.                                                                         |
| The **Assistant**, or your coding agent through the Wopee.io MCP server                                     | One or several                 | Runs. If the run passes, its steps are saved.                                                                                                     |

The ▶ button and **Run** open the **Run test case** dialog. **Save steps from this run** shows only for a test that has no steps yet. **Interactive run (headed)** opens a browser you can watch and take over; switch it off for a headless run.

In the legacy analysis view, selecting several tests and running them asks you to upgrade below Premium. Start them from **Scenarios** instead.

To run a test from your coding agent, see [Run tests from your coding agent](../first-green-test/after-your-first-analysis.md#coding-agent).

## Test plans { #test-plans }

_Also called: suite, test suite, regression set, smoke test, group of tests, collection._

A test plan is a saved list of tests that you run with one click or on a schedule. A plan can hold tests from several analyses.

**Create a plan.** Open the **Test Plans** tab and click **New test plan**. Give it a name and click **Create**.

**Add tests.** Open the plan and go to its **Scenarios** tab. Tick the tests and click **Add to test plan**. From the analysis board, you can also add one test: open its **⋮** menu and choose **Add to test plan…**.

**Remove tests.** In the plan's **Scenarios** tab, tick the tests and click **Remove from test plan**. **Show already added** narrows the table to the tests in the plan.

**Run it.** Click **Run now** on the plan's row in the **Test Plans** list, or **Run** on the plan's **Settings** tab. **Run (N)** is hidden inside a plan, because that table lists every test of the project, not only the plan's.

**Schedule it.** On the plan's **Settings** tab, click the pencil next to **Schedule**. Pick **Every hour**, **Every day**, **Every week**, **Every month** or **Custom** (a cron expression), then click **Save schedule**. The dialog says which time zone it uses. **Remove schedule** in the same dialog stops it.

**Check the results.** The **Test Plans** list shows each plan's **Last Run** and **Next Run**. The plan's **Settings** tab shows its **Run history**, with the **Result** and **Pass rate** of each run. Every plan run also appears in **Runs** as one run.

## Order and queue { #order-and-queue }

_Also called: order, sequence, run in order, one after another, run order, priority, sequential, parallel._

**A plan runs all its tests, in the order they were added.** There is no control to reorder them or to run only part of a plan. Tests are grouped by analysis: the tests of the analysis you added first run first, in the order you added them, then the tests of the next analysis. Each test runs with the settings of its own analysis: its starting URL, test account and variables.

To move a test to the end of the plan, remove it and add it again.

**The Run Queue decides whether the tests run one by one or all at once.** It is a project setting, and it applies to test plans and to every other start of several tests. Open **More** › **Settings** › **Skills**. Only project admins can change it.

| Setting                                    | What a plan run does                                                                                                                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Sequential** (default)                   | The first test starts. The others show as **Queued** and start one by one, each after the previous test has its verdict. The order is the plan's order.                         |
| **Parallel**                               | Every test starts at once. The order does not matter, and tests must not depend on each other.                                                                                  |
| **Stop queue on failure** (Sequential only) | When a test ends **Failed** or **Incomplete**, or the run errors out, every test still **Queued** in that run becomes **Stopped**. Unchecked, the next test starts anyway. |

**Run (N)** in **Scenarios** also makes one queue for the whole selection. When the order matters, use a test plan: it is the only way to fix the order. More about the queue, skills and what counts as started together: [Run Queue](../concepts/agent-skills.md#run-queue).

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

Stopping marks the tests **Stopped** in Commander at once. It does not cancel a test that is already running in the cloud: that run can still finish. See [Stopping a queue](../concepts/agent-skills.md#stopping-a-queue).

## Limits { #limits }

_Also called: rate limit, Dispatch rate limit exceeded, too many runs, how much does a run cost, steps._

- **One start every 10 seconds per project.** A second start within 10 seconds is refused with _"Dispatch rate limit exceeded, please wait N seconds before dispatching again"_. Wait and start again. Running a test plan, by hand or on its schedule, is not held back by this limit.
- **Steps.** Every run counts against your plan's steps, whoever starts it: a test uses about as many steps as it has, and a plan uses the sum of its tests. On the free plan, 50 steps every 5 hours are shared by all your projects. **Scenarios** shows the step count of each test. See [Plans and limits](../get-started/plans-and-limits.md).
- **Deleted analyses.** A plan skips tests whose analysis was deleted. When none are left, it does not run: _"This test plan has no test cases"_ or _"None of this test plan's test cases are available any more"_.

## Daily runs { #daily-runs }

_Also called: schedule, nightly run, every morning, cron, recurring run, results each morning._

1. Put the tests that cover your main flows into one [test plan](#test-plans). Keep it small enough for your steps: on the free plan, 3 short tests a day fit.
2. If the tests share data, set up the [order and the queue](#dependent-tests) first.
3. Click **Run now** once and check that every test passes before you schedule it.
4. Schedule it **Every day**, at an hour before your team starts work.

Each morning, check the results:

- The **Test Plans** list shows the **Last Run** of each plan with its result.
- The plan's **Run history** shows the result and the pass rate of each day, so you can see when a test started to fail.
- In the **Assistant**, a finished run shows as a card with the number of passed and failed tests, once someone has opened the Assistant in the project. When tests failed, the card offers **Explain failures**.

Commander does not send an e-mail when a scheduled plan fails. To get the results where your team already looks, run the tests from your [CI pipeline](../ci/index.md). To read a failed test, see [Read a run and debug a failure](debug-a-run.md).

## Related topics

- [Read a run and debug a failure](debug-a-run.md)
- [After your first analysis](../first-green-test/after-your-first-analysis.md)
- [Intent-driven and Scripted Tests](../concepts/intent-and-scripted-tests.md)
- [Agent Skills and Run Queue](../concepts/agent-skills.md)
- [Plans and limits](../get-started/plans-and-limits.md)
- [Run in CI](../ci/index.md)
