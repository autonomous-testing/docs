---
title: Plans and limits
description: "The Wopee.io free plan never expires: 50 steps every 5 hours, 2 open projects (demos don't count), a free first analysis. What a step is, how to use them."
type: Reference
updated: 22 December 2026
---

# Plans and limits

Wopee.io has a free plan and three paid plans. All of them limit two things: how many steps the testing agent takes in a 5-hour window, and how many projects you can open. This page explains both, and how to get the most out of the free plan.

!!! info "For product owners and CTOs"

    The free plan does not expire and needs no card. It is sized for evaluating one app: one free analysis, then a handful of test runs every 5 hours. When the team runs tests daily or on several apps, a paid plan removes the waiting.

## The free plan never expires { #free-plan }

_Also called: free trial, trial ending, trial expired, is it free, how long is the trial._

The free plan has no end date. Commander calls it **Free**; accounts from before the step limits may still see **Free Trial**. Nothing runs out after 7, 14 or 30 days: the limits below reset every 5 hours for as long as you use it. If an e-mail told you your trial was ending, your projects and tests stay.

| What                       | Free                                                                                    |
| -------------------------- | --------------------------------------------------------------------------------------- |
| Steps                      | 50 every 5 hours                                                                        |
| A run is refused below     | 5 steps left                                                                            |
| Open projects              | 2, demo projects not counted                                                            |
| First analysis             | Free, and free again after one that failed                                              |
| Several tests in one start | Yes, on every plan                                                                       |

## What a step is { #what-a-step-is }

_Also called: usage, credits, steps used, how many tests can I run._

A step is one action the testing agent takes in the browser: a click, a typed field, a check of a result. A typical test run takes 5 to 10 steps, so 50 steps are about 5 to 10 test runs. An analysis takes far more, because the agent first explores the whole app and then runs up to 4 of the tests it wrote.

Steps are counted across every project you can open, whoever starts the run: your own runs, your teammates' runs in those projects, scheduled test plans and runs from your coding agent.

## The 5-hour window { #five-hour-window }

_Also called: session, reset, when can I run again, usage limit reached._

The window starts when you start a run after the previous window has ended, and it lasts 5 hours. When it ends, the count goes back to zero with your next run. It is not a rolling window: steps from 4 hours ago count until the window ends, then all of them drop at once.

![The steps meter in Commander's top bar: "0 of 50 steps left · new runs blocked until 01:10" with an Upgrade link](../img/get-started/steps-meter.webp){ width="560" height="48" loading="lazy" }

When fewer than 5 steps are left, Commander refuses the run with a toast such as _"Step limit reached: 47/50 steps used"_, and your coding agent gets `[USAGE_LIMIT_EXCEEDED]` with the time the window resets. See [Step limit reached](../troubleshooting/commander.md#step-limit-reached).

During some promotions a **usage boost** raises the limit for a few days. The toast says when a boost is included.

## Only the first analysis is free { #first-analysis-is-free }

_Also called: free crawl, first analysis free, why did the second analysis use my steps._

Your first analysis does not count against your steps, and neither do the tests it starts on its own. It does not matter how you start it: Commander starts it when you create a project with **Explore the app and generate tests** on, or you start it later from the **Analysis** tab or from your coding agent. The free analysis is good for one analysis that works, per account:

- **You get it back when the analysis failed**, for example because it couldn't reach your app, stopped at a login or ended without a report. Fix the cause and click **Re-run crawl**: the crawl and the tests it starts are free again. There is no limit on how often.
- It stays used when you stopped the analysis yourself.
- **An analysis of a demo app doesn't use it.** A demo's analysis is always free on the free plan, and the first analysis of your own app is still free afterwards.
- If the analysis could not start at all, you keep it.

While you have it, the step meter in Commander shows **Free analysis**, and **Re-run crawl** says that it is free. Every other analysis, every other **Re-run crawl** and every test you start yourself counts. After a fix, re-run the tests you already have before you start a new analysis: see [Re-run a test or start a new analysis?](../first-green-test/after-your-first-analysis.md#rerun-or-new-analysis)

## Two open projects { #two-projects }

_Also called: project limit, third project, project locked, lock icon, delete a demo._

On the free plan, your 2 oldest projects that you own stay open. You can create more, but every project after the second is locked: it shows a lock icon in the project list, and opening it offers an upgrade. Make room before you create one: a project created above the limit still starts its analysis and uses your steps, and it is locked afterwards.

Demo projects do not count towards your 2 and are never locked. To make room, delete a project you no longer need with **Delete this project** under **More** › **Settings** › **Danger Zone**, and the next project opens. Or reuse an open project: change its app address under **More** › **Settings** › **General**.

Projects where you are a member but not an admin do not count towards your 2 and are never locked.

## Paid plans { #paid-plans }

| Plan       | Steps every 5 hours | Open projects |
| ---------- | ------------------- | ------------- |
| Free       | 50                  | 2             |
| Starter    | 150                 | 10            |
| Basic      | 500                 | 100           |
| Premium    | 1,000               | Unlimited     |
| Enterprise | By agreement        | Unlimited     |

Every plan can start several tests in one go, with **Run (N)** in **Scenarios** or with a test plan. Prices and what else each plan includes: [wopee.io/pricing](https://wopee.io/pricing/){: target="\_blank"}. To upgrade, click **Upgrade** in Commander.

## Get the most out of the free plan { #free-plan-tips }

1. **Make the first analysis count.** Set the [test account](../first-green-test/test-behind-a-login.md#add-a-test-account) right after you create the project, so the tests it writes can sign in when you re-run them. Make sure the URL [opens from outside your network](../guides/test-localhost.md#check-from-outside).
2. **Re-run, don't re-explore.** A re-run of a test costs its own steps; a new analysis costs an exploration plus up to 4 test runs.
3. **Pick a few tests for a daily plan.** A daily plan of 3 short tests (about 15 to 30 steps) fits the free plan with room left for your own runs.
4. **Run one test at a time when you are close to the limit**, and wait for the window to reset rather than starting an analysis you cannot finish.

## Related topics

- [After your first analysis](../first-green-test/after-your-first-analysis.md)
- [Demo apps](demo-apps.md)
- [Troubleshooting Commander](../troubleshooting/commander.md)
- [Usage limit right after the first analysis (MCP)](../guides/wopee-mcp/troubleshooting.md#usage-limit-right-after-the-first-analysis)
