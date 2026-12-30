---
title: Glossary
description: "What Wopee.io terms mean: Commander, analysis, crawl, user story, test, scenario, intent and scripted tests, the three meanings of step, run, verdicts."
type: Reference
updated: 30 December 2026
---

# Glossary

The words Wopee.io uses in Commander, in these docs and in the MCP server, each with a short definition and a link to the page that explains it. Where the same thing has several names, the _Also called_ line lists them.

## Projects and analysis

### Commander { #commander }

The Wopee.io web app at [cmd.wopee.io](https://cmd.wopee.io/login){: target="\_blank"}. You create projects, start analyses and runs, and read the results there.

More: [Quickstart](ai-agent.md)

### Project { #project }

One web app under test, with its URL, settings, tests and results. There are two kinds:

- **Agent project**: the testing agent explores the app, writes tests and runs them. Each agent project has its own GitHub repository.
- **Integration project**: receives screenshots from your own Playwright, Cypress, WebdriverIO or Robot Framework tests. It is created with **Explore the app and generate tests** switched off.

More: [Quickstart](ai-agent.md) and [Visual testing with your own tests](visual-testing.md#1-create-a-project)

### Analysis { #analysis }

_Also called: analysis suite, suite (in the MCP server and the API)._

Where the testing agent explores your app and turns what it finds into tests. An analysis goes through a crawl, an application description, user flows, scenarios and runs. Commander names analyses with IDs such as `A001`.

More: [Analysis Process](concepts/analysis-process.md)

### Crawl { #crawl }

_Also called: exploration, explore the app, Initial crawl._

The first stage of an analysis. The agent opens the project URL in a real browser, clicks through the app and captures screenshots and HTML. **Re-run crawl** explores the app again and keeps your scenarios, their steps and their run history.

More: [Analysis Process](concepts/analysis-process.md)

### Application description { #application-description }

The description of your app that Wopee.io writes from the crawl: its features, key pages and the values it shows. Generated scenarios take concrete values such as prices and limits from it first.

More: [Variables & Knowledge](concepts/analysis-process.md#workspace-knowledge)

### Analysis workspace { #analysis-workspace }

_Also called: workspace, New analysis (in the **Analysis** menu)._

The default view of an analysis in Commander: one screen with the live agent, the scenario board and the analysis overview.

More: [The analysis workspace](concepts/analysis-process.md#analysis-workspace)

### Legacy view { #legacy-view }

_Also called: legacy analysis view, Legacy analysis, stepper._

The other view of the same analyses, a stepper with four steps: **1. Inputs**, **2. Application Description**, **3. User Stories**, **4. Test Cases**. It has a few options the workspace does not, such as crawl instructions, uploaded screenshots and publishing tests to Git.

More: [The legacy analysis view](concepts/analysis-process.md#legacy-analysis) and [Which view do you need?](concepts/analysis-process.md#which-view)

### User story { #user-story }

_Also called: user flow._

A flow of your app written as _As a [role], I want to [action], so I can [goal]_ with acceptance criteria. Each user story becomes one or more scenarios. The MCP server names user stories with IDs such as `US001`.

More: [Analysis Process](concepts/analysis-process.md)

### Project context { #project-context }

One Markdown text per project that tells Wopee.io how your app works and how to test it. Every generator reads it, and the agent receives it on every run and crawl. You edit it under **More** › **Settings** › **General**.

More: [Project context](guides/project-context.md)

### Variable { #variable }

_Also called: environment variable, project variable._

A named value that a test refers to as `${NAME}`. The agent receives the names of your variables, not their stored values: the value is filled in when the run uses it. Project variables are set under **More** › **Settings** › **Environment Variables**. A variable with the same name in an analysis overrides the project value.

More: [Variables](concepts/intent-and-scripted-tests.md#variables)

### Test account { #test-account }

_Also called: credentials, login details, test user._

The account the agent signs in with. It is the two variables `TESTING_USERNAME` and `TESTING_PASSWORD`. The agent signs in only when both are set.

More: [Add a test account](first-green-test/test-behind-a-login.md#add-a-test-account)

## Tests and runs

### Test, test case, scenario { #test }

_Also called: test, test case, scenario._

Three names for the same thing: one test in an analysis, with a name, a description and, when it is scripted, saved steps. Commander says **Scenarios** in the workspace and the **Scenarios** tab, and **Test Cases** in the legacy view and in the **Run test case** dialog. The MCP server says test case, with IDs such as `US001:TC002`. These docs say _test_ in the guides, and use the label you see on screen when they name a control.

In visual testing with your own tests, a scenario is usually one test of your framework. It groups the screenshots of that test.

More: [Analysis Process](concepts/analysis-process.md) and [How Wopee.io organizes your tests](guides/wopee-mcp/index.md#how-wopeeio-organizes-your-tests)

### Suite { #suite }

A word with more than one use:

- **In the MCP server**, a suite is an analysis. It has a suite UUID.
- **In visual testing with your own tests**, a suite is one run of your tests, started with `startSuite`. It appears as one entry in **Runs**.
- **In everyday speech**, people also say suite for a group of tests they run together. In Commander that is a [test plan](#test-plan).

More: [How Wopee.io organizes your tests](guides/wopee-mcp/index.md#how-wopeeio-organizes-your-tests) and [How visual testing works](visual-testing.md#how-it-works)

### Intent test { #intent-test }

_Also called: intent-driven test, test without steps._

A test with a name and a description and no steps. The agent reads the goal, plans, and finds every element on the live page on every run.

More: [Intent-driven and Scripted Tests](concepts/intent-and-scripted-tests.md)

### Scripted test { #scripted-test }

_Also called: test with steps._

A test with saved steps. The agent follows the steps in order, starting from each step's recorded locator. How much AI takes part in its run depends on the [run mode](#run-mode).

More: [Intent-driven and Scripted Tests](concepts/intent-and-scripted-tests.md#the-difference-is-the-steps)

### Step { #step }

A word with three meanings. Check which one a page means:

- **An agent action that counts against your plan.** One action the testing agent takes in the browser: a click, a typed field, a check of a result. Plans limit these. See [What a step is](get-started/plans-and-limits.md#what-a-step-is).
- **A saved step of a test.** The steps stored on a scripted test, which the agent follows in order. **Scenarios** shows the step count of each test. A run's **Report** numbers the business steps of the test, while its **Steps** list shows what the run recorded, so the two count differently. See [Why the report and the steps count differently](guides/debug-a-run.md#two-numberings).
- **A visual checkpoint.** In visual testing with your own tests, a step is one tracked screenshot, compared with its baseline. See [How visual testing works](visual-testing.md#how-it-works).

### Run { #run }

_Also called: execution, test run._

One execution of a test. A test lists its runs under **Test Runs**, and Run 1 is the oldest. Every execution lands in **Runs**. A test plan run appears there as one run.

More: [The run panel](guides/debug-a-run.md#the-run-panel) and [Ways to start a run](guides/run-tests.md#ways-to-start)

### Test plan { #test-plan }

_Also called: regression set, smoke test, group of tests._

A saved list of tests that you run with one click or on a schedule. A plan can hold tests from several analyses. It runs all its tests, in the order they were added.

More: [Test plans](guides/run-tests.md#test-plans) and [Order and queue](guides/run-tests.md#order-and-queue)

### Schedule { #schedule }

_Also called: scheduled run, nightly run, cron._

A setting of a test plan that runs it **Every hour**, **Every day**, **Every week**, **Every month** or on a **Custom** cron expression.

More: [Test plans](guides/run-tests.md#test-plans) and [Daily runs](guides/run-tests.md#daily-runs)

### Run Queue { #run-queue }

The project setting that decides how tests started together run. With **Sequential** (the default), the first test starts and the others show as **Queued** and start one by one. With **Parallel**, every test starts at once. With **Stop queue on failure** (Sequential only), a test that ends Failed or Incomplete turns the tests still queued to Stopped.

More: [Order and queue](guides/run-tests.md#order-and-queue) and [Stop queue on failure](guides/run-tests.md#stop-queue-on-failure)

### Run mode { #run-mode }

_Also called: execution mode, Adaptive, Hybrid, Strict, run without AI._

How the saved steps of a test run. **Adaptive** (the default): the AI agent performs them and works around changes. **Hybrid**: they run as written, and AI does only what a step does not have saved. **Strict**: they run exactly as written, with no AI model.

More: [Run modes](concepts/run-modes.md)

### Repair { #repair }

_Also called: update saved steps, re-record._

A run in which the AI agent works around what changed in your app. If it passes, its steps replace the test's saved ones, and a Strict run checks them. It can be undone.

More: [Repair a test after your app has changed](concepts/run-modes.md#repair)

### Interactive run (headed) { #interactive-run }

_Also called: headed run, live run._

A switch in the run dialog. On, the run opens a visible browser that you can watch live and take over. Off, the run is headless.

More: [Ways to start a run](guides/run-tests.md#ways-to-start)

### Take control { #take-control }

_Also called: hand-over, Agent needs your input._

A control in the live browser that pauses the agent after its current action and hands the browser to you, for example to solve a CAPTCHA or enter a one-time code. The agent can also ask for it. What you do there helps only the run you are watching.

More: [Watch and steer the live agent](concepts/analysis-process.md#workspace-live) and [Take control is not saved for later runs](first-green-test/test-behind-a-login.md#take-control-is-not-saved)

### Assistant { #assistant }

The chat in a Commander project. It can start runs, shows a card for each finished run with **Explain failures**, and proposes changes such as a change to the project context.

More: [Get help](guides/debug-a-run.md#get-help)

### Agent skill { #agent-skill }

_Also called: skill, SKILL.md._

A folder with a `SKILL.md` file under `wopee/skills/` in the project repository. It holds reusable know-how about operating your app that many tests need. A skill is guidance for the agent: it is not a test and does not decide pass or fail. The project setting **Agent Skills** (**Off**, **Read-only** or **Auto-update**) decides whether the agent reads and writes skills.

More: [What a skill is](concepts/agent-skills.md#what-a-skill-is) and [The three modes](concepts/agent-skills.md#the-three-modes)

### Self-healing { #self-healing }

How Wopee.io keeps tests running when your UI changes: the agent reads the page's accessibility tree at run time and falls back through other locator strategies when one fails. It works in Adaptive runs. Self-healing never changes a verdict.

More: [Self-Healing](concepts/self-healing.md)

## Results and verdicts

### Report { #report }

_Also called: agent report, run report._

The agent's own account of a run: the verdict, **Detailed Steps** with what was expected and what was verified, **Issues Encountered** and a final analysis.

More: [The run panel](guides/debug-a-run.md#the-run-panel)

### Trace { #trace }

_Also called: Playwright trace, trace.zip._

The Playwright trace of a run. In the Trace Viewer you step through the browser actions and see the page, the network requests and the browser console at each one. Traces are kept for 3 days.

More: [The trace](guides/debug-a-run.md#trace)

### Verdict { #verdict }

_Also called: result, status._

The result of an agent test run: **Passed**, **Failed** or **Incomplete**. After every run, Wopee.io compares the agent's claim with the record of the run.

More: [Verdict Integrity](concepts/verdict-integrity.md)

### Passed { #passed }

The run established the result the test asks for. Green dot.

More: [Three verdicts](concepts/verdict-integrity.md#three-verdicts)

### Failed { #failed }

The run found evidence that the app does not behave as the test expects, for example an assertion that failed. Red dot. A failed test is a real bug or a test problem: read the report to tell which.

More: [Three kinds of red](first-green-test/read-your-first-results.md#three-kinds-of-red)

### Incomplete { #incomplete }

The run did not establish the result it claimed, or could not finish. It is not a defect in your app. Amber dot. In totals, pass rates and filters it is counted with the failures.

More: [Incomplete and the amber ring](first-green-test/read-your-first-results.md#incomplete-and-amber)

### Stopped { #stopped }

_Also called: Execution stopped._

The run was stopped before it reached a verdict. It is no result, not a failure. Tests still queued also become Stopped when **Stop queue on failure** ends their queue.

More: [No result](first-green-test/read-your-first-results.md#no-result) and [Stop runs](guides/run-tests.md#stop-runs)

### Queued { #queued }

The test is waiting to start. Tests started together wait as Queued and run one by one when the project's Run Queue is **Sequential**.

More: [Order and queue](guides/run-tests.md#order-and-queue)

### NOT RUN { #not-run }

_Also called: Not run, grey dot._

The test has not run yet. On the **Scenarios** board, such tests wait in the **NOT RUN** group.

**Not run** is also the result of a test that needs AI and was therefore not started in the Strict run mode. Its report says why.

More: [Run the tests that are waiting](first-green-test/after-your-first-analysis.md#run-the-rest) and [Not run in Strict](concepts/run-modes.md#not-run)

### Verdict gate { #verdict-gate }

_Also called: integrity check, gate, evidence check._

A set of evidence checks that runs after every test. It compares the agent's verdict with what the run really recorded. The report and the tooltip name the check that disagreed by a short code, such as `fabrication` or `evidence-floor`.

More: [Incomplete and the amber ring](first-green-test/read-your-first-results.md#incomplete-and-amber) and [Verdict Integrity](concepts/verdict-integrity.md)

### Amber ring { #amber-ring }

_Also called: Test passed · verdict gate disagreed, flagged pass._

A green dot with an amber ring. The agent reported a pass, but an evidence check found that something was not proven. It shows in **Report only** mode.

More: [Incomplete and the amber ring](first-green-test/read-your-first-results.md#incomplete-and-amber)

### Report only and Enforce { #report-only-and-enforce }

_Also called: Verdict Enforcement._

The two modes of the project setting under **More** › **Settings** › **Verdict**. In **Report only** (the default), the verdict stays as the agent reported it, and a disputed pass gets the amber ring. In **Enforce**, a disputed pass becomes Incomplete, and a failure that nothing in the run's record supports becomes Incomplete too.

More: [Report only and Enforce](concepts/verdict-integrity.md#report-only-and-enforce) and [Roll out Enforce in 2 weeks](guides/roll-out-enforce.md)

## Plans and limits

### Step limit { #step-limit }

_Also called: usage limit, Step limit reached._

The number of steps the testing agent may take in one 5-hour window. It depends on your plan: 50 on the free plan. Steps are counted across every project you can open, whoever starts the run.

More: [Plans and limits](get-started/plans-and-limits.md)

### 5-hour window { #five-hour-window }

_Also called: session, reset._

The period the step limit counts in. It starts when you start a run after the previous window has ended, and it lasts 5 hours. It is not a rolling window.

More: [The 5-hour window](get-started/plans-and-limits.md#five-hour-window)

### Usage boost { #usage-boost }

A raised step limit for a few days, during some promotions.

More: [The 5-hour window](get-started/plans-and-limits.md#five-hour-window)

### Locked project { #locked-project }

_Also called: project limit, lock icon._

A project above your plan's number of open projects. It shows a lock icon in the project list, and opening it offers an upgrade. Demo projects are never locked.

More: [Two open projects](get-started/plans-and-limits.md#two-projects)

## Visual testing

### Baseline { #baseline }

The approved screenshot of a step. Later runs are compared with it. A baseline is identified by `<scenario name>-<step name>` together with the branch and the optional labels for OS, browser, viewport, device and custom tags. Renaming a scenario or a step starts a new baseline.

More: [How visual testing works](visual-testing.md#how-it-works)

### Branch { #branch }

A label that keeps its own set of baselines. The SDKs use the branch `master` unless you set another one with `WOPEE_BRANCH_NAME` or the `branchName` option. Baselines of one branch can be merged into another under **More** › **Baselines** › **Merge Branches**.

More: [Baselines and branches](visual-testing.md#baselines-and-branches)

### Step status { #test-step-status }

_Also called: test step status._

The state of one tracked screenshot:

- **New** (`new`): there is no baseline yet.
- **OK** (`ok`): the screenshot matches the baseline within the configured tolerance.
- **Unresolved** (`unresolved`): the screenshot differs from the baseline by more than the configured tolerance. Approve it as the new baseline or reject it as a bug.
- **Auto Approved** (`autoApproved`): approved automatically, for example when a matching baseline exists on another branch and auto-approve is on.
- **Approved** or **Failed**: what Commander shows after your review. Failed means you rejected the screenshot.

A step that is `unresolved` does not fail your test: you review it in **Runs**.

More: [How visual testing works](visual-testing.md#how-it-works)

### Visual assert { #visual-assert }

An assertion of the testing agent: a visual check written in natural language, for example "Shopping cart shows a badge with 4 items". It is not a comparison with a baseline.

More: [Assertion tools](concepts/tools-and-assertions.md#assertion-tools)

## Integrations

### API key { #api-key }

_Also called: `WOPEE_API_KEY`, project API key._

A secret that lets the MCP server, CI and the visual testing plugins work with one project. Project admins generate it under **More** › **Settings** › **API Keys**. It is shown only once.

More: [Find your API key and project UUID](guides/api-keys.md)

### Project UUID { #project-uuid }

_Also called: `WOPEE_PROJECT_UUID`._

The identifier of a project, on the same **API Keys** screen. It is not a secret.

More: [Find your API key and project UUID](guides/api-keys.md)

### MCP server { #mcp-server }

_Also called: Wopee.io MCP server, `wopee-mcp`._

The npm package `wopee-mcp`, which connects your AI coding agent to your Wopee.io project over the Model Context Protocol. The agent can then generate tests, start runs and read the verdicts from the chat. Wopee.io also serves it as a remote server at `https://mcp.wopee.io/mcp`, where the client connects with OAuth and needs no API key.

More: [Wopee.io MCP server](guides/wopee-mcp/index.md) and [Remote server (OAuth)](guides/wopee-mcp/index.md#remote-server-oauth)

### Connector { #connector }

_Also called: custom connector._

What Claude calls an MCP server you add by its URL. You add Wopee.io to Claude as a custom connector with `https://mcp.wopee.io/mcp`. Wopee.io has no Jira or Figma connector: paste or upload that content instead.

More: [Test your web app from Claude](guides/wopee-mcp/claude.md) and [Analysis inputs](concepts/analysis-inputs.md)

## Related topics

- [Quickstart](ai-agent.md)
- [Analysis Process](concepts/analysis-process.md)
- [Run tests and test plans](guides/run-tests.md)
- [Read a run and debug a failure](guides/debug-a-run.md)
- [Plans and limits](get-started/plans-and-limits.md)
- [Verdict Integrity](concepts/verdict-integrity.md)
