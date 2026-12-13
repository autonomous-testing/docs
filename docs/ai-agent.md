---
title: Quickstart
description: "Set up Wopee.io step by step: create a project, let the AI agent explore your app and generate tests, read the verdicts and schedule your first test plan."
type: Tutorial
updated: 13 December 2026
---

# Quickstart

- **In the browser:** continue on this page.
- **From your coding agent:** go to [Set up Wopee.io with your coding agent](agent-setup/index.md).

--8<-- "repo-setup-callout.md"

Your first AI test, from a URL to a verdict, in a few minutes. Prefer to watch first? Here is the 6-minute quick start:

<div class="yt-facade"><a href="https://youtu.be/o5ThjRddZfw" data-yt="o5ThjRddZfw" data-title="Wopee.io quick start: your first AI test in 6 minutes"><img src="https://i.ytimg.com/vi/o5ThjRddZfw/hqdefault.jpg" alt="" width="480" height="360" fetchpriority="high"><span class="yt-facade__play">Play: Wopee.io quick start, 6 minutes</span></a></div>

## Before you start

- **An account.** You sign in with GitHub, GitLab or Google in step 1.
- **An app URL that opens from the internet.** App on `localhost`? See [Expose a local app](guides/expose-local-app.md). No app at hand? Pick a demo in step 2.
- **A test account, if your app needs a login.** See [Test an app behind a login](first-green-test/test-behind-a-login.md).

## 1. Sign in to [Wopee.io Commander](https://cmd.wopee.io/login)

1. Go to [https://cmd.wopee.io](https://cmd.wopee.io/login).
2. Sign in with your [GitHub](https://github.com/signup), [GitLab](https://gitlab.com/users/sign_up) or [Google](https://accounts.google.com/) account.

You land on the **Projects** page. Every app you test lives here as one project.

## 2. Create a project and start the first Analysis

1. Click **NEW PROJECT**.
2. Paste the URL of your app, or pick a demo (**E-shop demo**, **Website demo** or **Banking demo**). The demos come with test instructions already filled in. The agent runs in the cloud, so the URL must open from the internet. App on `localhost`? [Expose it with a tunnel or use a deployed URL](guides/expose-local-app.md).
3. Under **Test instructions**, describe in plain English what matters to you. For example: _Add an item to the cart, complete the purchase, and verify the "Thank you" message._ You can leave it empty and let the agent decide. Do not type passwords here: a test account goes in Environment Variables (see below).
4. Click **Create project and generate tests**.

![The New project dialog: App URL with My app and Demo app, optional Test instructions with quick chips, Advanced settings, and the Create project and generate tests button](img/getting-started/2026-new-project.webp){ width="560" height="508" }

!!! tip "Advanced settings"

    The test framework (Playwright) is fixed once the project exists. Switch off **Explore the app and generate tests** to create an empty project and add your own tests first.

!!! tip "Your app needs a login?"

    Give the agent a test account: open **More** › **Settings** › **Environment Variables** and add `TESTING_USERNAME` and `TESTING_PASSWORD`. The agent signs in with them, and your tests use them as `${TESTING_USERNAME}` and `${TESTING_PASSWORD}`. The first Analysis starts without them, so if it stopped at your login, add the account and re-run the tests it generated before you start a new Analysis: on the free plan only your first Analysis is free of the step limit, and an Analysis uses more steps than a test run. See [Test an app behind a login](https://docs.wopee.io/first-green-test/test-behind-a-login/).

## 3. Get access to the project repository { #repository-access }

Every project gets its own private GitHub repository in Wopee.io's GitHub organization. You get access to it through the project's GitHub team. To open it, click **More** › **Repo** in the project: Commander opens the repository on GitHub, or tells you what is missing.

**Your first project.** If you are not in the organization yet, GitHub sends you an invitation by e-mail. Accept it, or open the menu under your avatar, click **GitHub Invite**, and click **Join** on GitHub. Accepting adds you to the organization and to the project's team. If you signed in with Google or GitLab, **More** › **Repo** also asks you once to connect your GitHub account.

![GitHub Invite in the account menu](img/getting-started/2026-gh-invitation.webp){ width="1440" height="810" loading="lazy" }

**Already in the organization, or no invitation came.** If you joined the organization for an earlier project, no new invitation arrives, and **GitHub Invite** has nothing to accept. Connect your GitHub account in Commander instead:

1. Open the project and click **More** › **Repo**.
2. If your GitHub account is not linked to Wopee.io, the **Connect GitHub Account** dialog opens. Click **Connect GitHub**.
3. Authorize on GitHub. Back in Commander, you see _"GitHub account connected successfully"_.
4. Commander adds you to the team of every project you are on. Click **More** › **Repo** again to open the repository.

If you were not in the organization yet, GitHub now sends you an invitation. Accept it as described above.

### Check your access { #check-repository-access }

**More** › **Repo** tells you what is missing:

| What opens | What it means | What to do |
| --- | --- | --- |
| **Connect GitHub Account** | Your GitHub account is not linked to Wopee.io. | Click **Connect GitHub**, as described above. |
| **Repository access pending** | GitHub sent you an invitation that you have not accepted. | Accept it in your e-mail or on the GitHub invitation page, then click **Try Again**. |
| **No repository access** | Your GitHub account is linked, but you are not on the project's team. | Ask a project admin to click **Retry** next to your name in **Users** (see below). |

Project admins see every member's GitHub access in **More** › **Settings** › **Users**, in the **GitHub access** column:

| Status | What it means | What to do |
| --- | --- | --- |
| **Synced** | The member is on the project's team. | Nothing. |
| **Invitation pending** | GitHub sent the member an invitation that is not accepted yet. | The member accepts it. **Open on GitHub** opens GitHub's invitation page. |
| **No GitHub linked** | The member has not linked a GitHub account to Wopee.io. | The member connects GitHub with **More** › **Repo**. **Ask to connect GitHub** sends them an e-mail with a link to do it. |
| **Sync failed** | Adding the member to the team failed on GitHub. | Click **Retry**. **Copy error** copies GitHub's message for [help@wopee.io](mailto:help@wopee.io). |
| **Not on team** | The member is not on the team, for example because someone removed them on GitHub. | Click **Retry**. |

**Re-sync all**, in the **Repository access** card above the list, syncs every member again. A member with **No GitHub linked** or **Invitation pending** stays that way until they connect GitHub or accept the invitation, so check the column after a re-sync. If the card says _"Repository access is managed in your GitHub organization, not here."_, the project uses your own repository, and your GitHub organization grants the access.

### The repository shows 404 { #repository-404 }

GitHub shows a 404 page for the project repository, or `git clone` says `Repository not found`. The repository is private, and you are not on the project's team yet. GitHub hides a private repository from everyone without access.

1. Open the project in Commander and click **More** › **Repo**. Follow the dialog that opens: connect GitHub, accept the invitation, or click **Try Again**.
2. If you are a project admin, find your own row in **More** › **Settings** › **Users**. **No GitHub linked** means you still need to connect GitHub: do it with **More** › **Repo**, as described above.
3. Still 404? Write to [help@wopee.io](mailto:help@wopee.io) with the project name and your GitHub username.

## 4. Watch the agent explore

The first Analysis starts right away. You see a live view of the agent's browser: it opens your app, clicks through the pages and checks what it sees. From what it saw, it writes:

- an **application description**,
- **user flows**, written as user stories,
- **test scenarios** for those flows, and runs up to 4 of them, one after another, so you start with real results. The others wait under **NOT RUN** in the scenario list; run one with its ▶ button.

All of them are under **Variables & Knowledge** and in the scenario list. Edit any of them, or add instructions and regenerate.

## 5. Read the verdict

Click a scenario to open its run. The **Report** gives the verdict, every step with what was expected and what the agent verified, any issues it found, and a final analysis. When a test fails, read the report first: it tells you whether the app has a bug or the test needs a fix. A verdict is Passed, Failed or Incomplete; see [Verdict Integrity](concepts/verdict-integrity.md).

![Scenario report](img/getting-started/2026-analysis-report.webp){ width="1440" height="810" loading="lazy" }

Under **Steps**, every step has its Playwright locator and a screenshot. When your page changes, the agent can pick a better locator, so the test [heals itself](concepts/self-healing.md). The **Playwright report** shows exactly what ran.

![Scenario steps with locators](img/getting-started/2026-analysis-steps.webp){ width="1440" height="810" loading="lazy" }

## 6. Your test library

**Scenarios** lists every test, grouped by Analysis and user story, with its category, number of steps and the agent's last verdict.

![Scenarios library](img/getting-started/2026-scenarios.webp){ width="1440" height="810" loading="lazy" }

To write your own test, click **+ New test**, give it a name and describe it in plain English. On its first run the agent works out the steps; keep **Save steps from this run** switched on, and later runs replay them. Switch it off to keep the test intent-driven; see [Intent-driven and Scripted Tests](concepts/intent-and-scripted-tests.md). For rules every test should follow, see [Project Context](guides/project-context.md).

## 7. Test Plans and schedules

Group tests into a **Test Plan** (for example _Smoke Test_), run it by hand with **Run**, or put it on a schedule: every hour, day, week, month, or a custom cron expression.

How to create, fill and schedule a plan: [Test plans](guides/run-tests.md#test-plans). The order a plan runs its tests in, and tests that depend on each other: [Order and queue](guides/run-tests.md#order-and-queue).

![Test plan with its run history](img/getting-started/2026-test-plan.webp){ width="1440" height="810" loading="lazy" }

## 8. Runs and visual checks

Every execution lands in **Runs**. Each step's screenshot is compared with its approved baseline, so you also see visual changes, not only broken clicks.

![Runs with the comparison view](img/getting-started/2026-runs.webp){ width="1440" height="810" loading="lazy" }

You can **👍 Approve** or **👎 Reject** the current state of the tested application if its [Test Step Status](glossary.md#test-step-status) is:

- `New` - no previous state was approved (for this test step)
- `Unresolved` - previous state was already approved but current state is different (for this test step)

## 9. Your tests in your repository

Each Analysis has its own branch in the project's GitHub repository: the user flows are a Markdown file, and the scenarios, with every step and Playwright locator, are a JSON file. Every change is a commit. Open the repository from **More** › **Repo**, or the whole project in VS Code or Cursor.

<div class="yt-facade"><a href="https://youtu.be/7yLnLJBpBB4" data-yt="7yLnLJBpBB4" data-title="Your tests, your repo: GitHub, VS Code and CI"><img src="https://i.ytimg.com/vi/7yLnLJBpBB4/hqdefault.jpg" alt="" width="480" height="360" loading="lazy"><span class="yt-facade__play">Play: your tests in your repository, 1:35</span></a></div>

Your tests in your own repository: on GitHub, in VS Code and in CI. 1:35.
{ .wo-video-caption }

!!! note "Free plan and step limits"

    The free plan gives the agent 50 steps every 5 hours and 2 projects, and it never expires. Every paid plan starts with the first month on us: see **Upgrade** in the app. Details: [Plans and limits](get-started/plans-and-limits.md).

## More

- [After your first analysis](first-green-test/after-your-first-analysis.md): run the tests still waiting, re-run or new analysis, a daily test plan
- [Demo apps](get-started/demo-apps.md): why some demo tests go red
- [Read a run and debug a failure](guides/debug-a-run.md): the report, the full log and the trace, bug or test problem
- [🛠️ Tools & Assertions](concepts/tools-and-assertions.md): how the agent interacts with your app
- [🩹 Self-Healing](concepts/self-healing.md): how tests keep working when your UI changes
- Run and generate tests from your coding agent (Claude Code, GitHub Copilot, Cursor, OpenCode and others): [🚀 Wopee.io MCP server](guides/wopee-mcp/index.md)
- Integrate your existing tests: [Playwright](playwright-visual-testing.md), [Cypress](cypress/01-getting-started.md), [Robot Framework](robot-framework/01-getting-started.md), [WebdriverIO](webdriverio-visual-testing.md)
- Short videos: [Wopee.io in 2 minutes](https://youtu.be/X4vKIrlauik), [Visual checks](https://youtu.be/jLA-rA1AHd0)
