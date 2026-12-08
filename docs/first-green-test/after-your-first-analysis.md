---
title: After your first analysis
description: "Run the tests still under NOT RUN, choose between a re-run and a new analysis, schedule a daily test plan, set notifications, run tests from your coding agent."
type: How-to
updated: 30 November 2026
---

# After your first analysis

Your first analysis explored your app, wrote tests and ran up to 4 of them. The rest wait under **NOT RUN**. This page shows how to run them, what each kind of re-run costs, and how to turn the tests into a daily check that runs without you.

!!! info "For product owners and CTOs"

    The first analysis is a starting set, not a finished suite. The value comes from running the tests again and again: every morning, after every release, from CI. Pick the 3 to 5 tests that cover the flows your users pay for and put them on a daily schedule first.

## Run the tests that are waiting { #run-the-rest }

_Also called: NOT RUN, not run yet, only 4 tests ran, run all, run the rest, grey dot._

At the end of the first analysis, the agent starts up to 4 of the tests it wrote. Which ones, and why the first board is often red: [Why the first board is red](read-your-first-results.md#why-the-first-board-is-red). The others are written, but nobody has run them yet. They show a grey dot and sit under **NOT RUN** on the analysis board.

**One test:** open the **Analysis** tab, click ▶ on the test's card, then **Run**. The ▶ shows on tests that have not run yet and works once the analysis has finished. Commander accepts one start per project every 10 seconds, so wait a moment between clicks.

**Several tests at once:** this depends on your plan.

- **Free, Starter and Basic:** put the tests in a [test plan](#daily-test-plan) and click **Run now**. The plan runs all its tests, one after another. Selecting several tests in **Scenarios** and clicking **Run** starts several tests in one go, which needs Premium.
- **Premium and Enterprise:** open **Scenarios**, tick the tests and click **Run (N)**. Tests that have no steps yet are skipped there; run those with ▶.

!!! warning "These runs use free-plan steps"

    The free first analysis covers only the tests it started itself. Every test you start afterwards counts against the free plan's 50 steps every 5 hours, and a run is refused when fewer than 5 steps are left. A test uses about as many steps as it has; **Scenarios** shows the count for each test. Run the tests that matter most first. More: [Plans and limits](../get-started/plans-and-limits.md).

## Re-run a test or start a new analysis? { #rerun-or-new-analysis }

_Also called: retry, run again, run the analysis again, Re-run crawl, new crawl, regenerate tests._

There are three ways to "run it again". They cost very different amounts of steps.

| What you do                                        | When                                                                                                   | What happens                                                                                                                                                                                   | Steps it uses                                 |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| **Re-run a test** (open the test and click **Run**) | You fixed the test, added a test account, or your team fixed the bug the test found                    | The same test runs again                                                                                                                                                                       | Only that test's steps                        |
| **Re-run crawl** (in the analysis **Overview**)    | The crawl failed or stopped early, or your app changed a lot                                           | The agent explores again from the starting URL. Tests you created, edited, ran, labelled, assigned or added to a test plan are kept; the crawl's other tests are replaced by what it finds now | The whole exploration, plus up to 4 test runs |
| **New analysis** (**Analysis** › **New analysis**) | You want tests for another area, or for the pages behind a login the first analysis could not get past | A second analysis (A002, A003, …) explores the app with its own instructions and writes its own tests. The first analysis stays as it is                                                       | The whole exploration, plus up to 4 test runs |

**Re-run the tests you have first.** It is the cheapest option, and it is the right one after most fixes: a test that stopped at the sign-in page signs in once the [test account](test-behind-a-login.md#add-a-test-account) is set. Start a new analysis only when you need tests that do not exist yet.

Only your very first analysis started in Commander is free, once per account. It stays used when it stopped early, and an analysis of a demo app uses it too.

## Run them every day: a test plan { #daily-test-plan }

_Also called: schedule, daily smoke test, nightly run, regression suite, cron, recurring run._

A test plan is a saved set of tests that you run with one click or on a schedule.

1. Open the **Test Plans** tab and click **New test plan**. On a phone, **Test Plans** is under **More**.
2. Give it a name, for example _Daily smoke test_, and click **Create**.
3. Add the tests. Open the plan, go to its **Scenarios** tab, tick the tests and click **Add to test plan**. You can also add one test from the analysis board: open its **⋮** menu and choose **Add to test plan…**.
4. On the plan's **Settings** tab, click the pencil next to **Schedule: Not scheduled**. Pick **Every day** and the hour, then click **Save schedule**. The dialog shows the time zone it uses. **Every hour**, **Every week**, **Every month** and **Custom** (a cron expression) work the same way.
5. Close the plan and click **Run now** on its row in the **Test Plans** list once, to check that the plan works before the first scheduled run.

The **Test Plans** list shows each plan's **Last Run** and **Next Run**. The plan's **Settings** tab shows its **Run history** with the result and pass rate of each run. Every run also lands in **Runs**. To stop a schedule, open the plan, click the pencil next to **Schedule** on its **Settings** tab and click **Remove schedule**.

!!! tip "Keep a free-plan schedule small"

    Scheduled runs use steps like any other run, and the 50 steps are shared by all your projects. A daily plan of 3 short tests (about 15 to 30 steps) fits the free plan with room left for your own runs. A plan of 20 tests does not.

## Notifications { #notifications }

_Also called: e-mail when done, alerts, tell me when it fails, Slack, notification settings._

Open **More** › **Settings** › **Notifications**. The checkbox **I want to receive e-mail notifications and updates for this project** turns this project's e-mails on or off for you. Each member sets it for themselves, and the page lists who gets the project's e-mails.

An e-mail about an analysis (results ready, the agent needs your input, the analysis stopped) goes only to the member who started that analysis, and only if that member is on the list. These e-mails are being rolled out, so not every account receives them yet.

Commander does not send an e-mail when a scheduled test plan fails. Check the plan's **Run history**, or run the tests where your team already looks: from your [CI pipeline](../ci/index.md) or from your coding agent (below).

## Run tests from your coding agent { #coding-agent }

_Also called: MCP, Claude Code, Cursor, GitHub Copilot, Codex, run from the editor, run from chat._

Your coding agent can start Wopee.io tests and read the verdicts for you through the Wopee.io MCP server. Set it up once by running this in your repository, or ask your coding agent to do it:

```bash
npx -y @wopee-io/init@latest
```

You approve the connection in Commander. Details: [Set up Wopee.io with your coding agent](../agent-setup/index.md).

Then ask in plain words, naming Wopee.io so the agent uses its tools:

```text
Which of my Wopee.io tests have never run? Run them one by one and tell me which ones failed and why.
```

The agent lists the tests with `wopee_fetch_test_inventory`, starts each with `wopee_dispatch_agent` and reads the verdicts. Below Premium it starts one test per call, at least 10 seconds apart. Runs started this way count against the plan of the user who signed in (the hosted server) or who created the API key (the local server). More prompts: [Prompt library](../guides/wopee-mcp/index.md#prompt-library).

## Related topics

- [Read your first results](read-your-first-results.md)
- [Test an app behind a login](test-behind-a-login.md)
- [Plans and limits](../get-started/plans-and-limits.md)
- [Test a live app safely](test-a-live-app-safely.md)
- [Run in CI](../ci/index.md)
- [Run Queue](../concepts/agent-skills.md#run-queue)
- [Run tests and test plans](../guides/run-tests.md)
