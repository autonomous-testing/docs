---
title: "Run modes: Adaptive, Hybrid and Strict"
description: "Choose how Wopee.io runs a test's saved steps: Adaptive with the AI agent, Strict with no AI model, or Hybrid in between. Not run, reports and Repair."
type: Concept
updated: 30 December 2026
---

# Run modes: Adaptive, Hybrid and Strict

The run mode decides how much AI takes part when a test with saved steps runs. In **Adaptive**, the AI agent performs the steps and works around changes in your app. In **Strict**, the saved steps run exactly as written, with no AI model. **Hybrid** is in between: the steps run as written, and AI does only what a step does not have saved.

!!! info "For product owners and CTOs"

    Strict runs are much faster and repeat exactly the same steps every time, so they suit a regression suite you run often. Adaptive runs take longer and cope with a changing app. Wopee.io never adds AI to a Strict run without telling you: a test that needs AI is not run in Strict, and you see why. When your app changes on purpose, **Repair** lets the AI agent update the saved steps for you.

## What this page covers

This page explains the three modes, where to choose one, which tests can run in Strict, what **Not run** means, how to read the report, and how to repair a test after your app has changed. For the difference between a test with steps and one without, see [Intent-driven and Scripted Tests](intent-and-scripted-tests.md).

---

## The three modes { #the-three-modes }

_Also called: execution mode, run without AI, deterministic run, replay, fast run._

| | Adaptive (default) | Hybrid | Strict |
| --- | --- | --- | --- |
| Who performs the steps | The AI agent | The saved steps run as written | The saved steps run as written |
| What AI does | Everything: it performs the steps and judges the result | Only what a step does not have saved, such as answering a visual check | Nothing |
| A saved locator no longer matches | The agent looks for the same element another way ([Self-Healing](self-healing.md)) | The step fails and the run stops | The step fails and the run stops |
| A test that cannot run this way | – | Runs with the AI agent instead, and the run says so | Is not run, and the run says why |
| Speed | Slowest | Close to Strict when few steps need AI | Fastest |
| Watch live and take over | Yes, with **Interactive run (headed)** | No, always headless | No, always headless |

In Strict and Hybrid, the run still waits for each element to appear and closes a cookie banner that covers it. It does not retry a failed step in another way. The first step that does not hold ends the run.

### Which one to use { #which-one }

- **Adaptive** while you write tests, while the app changes often, and for tests without steps.
- **Strict** for stable flows you run often, for example a smoke test after every deployment or a nightly regression plan.
- **Hybrid** for the same flows when some tests have a visual check or another step that needs AI. A test that needs no AI runs in Hybrid the same way as in Strict.

!!! tip "Run a test once in Strict before you schedule it"

    An Adaptive run can pass because the agent worked around a step that is no longer right. A Strict run shows whether the saved steps hold on their own.

## Choose the mode { #choose-the-mode }

_Also called: turn on Strict, change run mode, default mode._

| Where | What it applies to |
| --- | --- |
| **More** › **Settings** › **Skills** › **Run Mode** | Every run in the project that has no mode of its own. Only project admins can change it. |
| A test plan's **Settings** tab › **Run Mode** | Every run of that plan, by hand and on its schedule. |
| **Run mode** in the run dialog | This run only. The dialog opens with the project's mode. |

![Project settings, Run Mode: Adaptive, Hybrid and Strict, with Adaptive selected and a line that explains it](../img/concepts/run-modes/settings-run-mode.webp){ width="640" height="159" loading="lazy" }

![The Run test case dialog with Run mode set to Strict and the note that the saved steps run exactly as written, with no AI model](../img/concepts/run-modes/run-dialog-strict.webp){ width="500" height="328" loading="lazy" }

Your coding agent and the **Assistant** use the project's mode, unless you ask for another one: "run these tests in Strict". Through the [MCP server](../guides/wopee-mcp/index.md), it is the `executionMode` of `wopee_dispatch_agent`: `ADAPTIVE`, `HYBRID` or `STRICT`.

An interactive run, a repair, and the run that saves a test's steps always use the AI agent, whatever the mode is.

## Which tests can run in Strict { #strict-ready }

_Also called: this test needs AI, cannot run in Strict, why is my test refused._

A test can run in Strict when every step has everything it needs saved. These steps do not:

| Step | Why it needs AI | How to make it ready for Strict |
| --- | --- | --- |
| A visual check (**Visual assert**) | Somebody has to look at the screenshot and answer the question | Check a text or an element instead, or run the test in Hybrid |
| A click, a typed text or another action with no saved locator | The element has to be found by the step's name | Save a locator in the step |
| A visual click with no saved point | The place to click has to be found | Save the point to click |
| A scroll with no target | It is not clear what to scroll to | Save a locator |
| Keys written in words, such as "press Enter twice" | The words have to be understood | Name the keys, such as `Enter` or `Control+A` |

**A check of a position in a list**, such as "the first product is the cheapest", needs its place in the list saved. Tests saved before Wopee.io stored the place have only the text, which would be found anywhere on the page. Strict refuses such a test and asks you to save its steps again: run it on its own in Adaptive with **Save steps from this run** switched on.

**A test without steps** has nothing to run as written. The AI agent runs it from its description, and if the run passes, its steps are saved. The next run can be Strict. If you switch **Save steps from this run** off, the test cannot run in Strict.

### Before the run: you are asked { #asked-before }

When you pick Strict for a test that needs AI, the run dialog says so, gives the reason, and offers to run it in Hybrid, or in Adaptive when Hybrid cannot help either. Nothing starts until you agree. The same question appears when you run several tests at once, or a test plan by hand.

### Without anyone to ask: Not run { #not-run }

_Also called: NOT_RUN, refused, not run in Strict._

A scheduled plan has nobody to ask, and neither does a Strict run started by your coding agent. Such a test is left out before its first step and shows as **Not run**, with the reason in its report. The other tests run as usual.

- **Not run** says nothing about your app. It is not a failure, and it does not stop the queue when [Stop queue on failure](../guides/run-tests.md#stop-queue-on-failure) is on.
- It is not a pass either. A plan run in which some tests passed and others were **Not run** ends as **Incomplete**, and its pass rate goes down.
- To run these tests with the plan, set the plan's **Run Mode** to Hybrid, or change the steps the report names.

The plan's **Settings** tab warns you about such tests when its mode is Strict, so you can fix them before the next scheduled run.

## Read a Strict or Hybrid report { #reports }

The note above a run's report says how the run was performed: **Strict run**, **Hybrid run**, **Not run in Strict**, or **Ran with the AI agent instead** with the reason.

- **Every saved step has its own row**, passed or failed. Steps after a failed one are listed as not run.
- **A failed run names the step**, what it means and what to do next.
- **In Hybrid, the report lists the steps AI took part in** and what it did, for example which element it found.
- **There is no [verdict integrity](verdict-integrity.md) result.** Those checks compare an AI agent's conclusion with the record of the run. Here the verdict is what the steps themselves returned.

| Verdict | In Strict and Hybrid |
| --- | --- |
| **Passed** | Every saved step held. |
| **Failed** | A step did not hold: a check was wrong, or an element was not found. |
| **Incomplete** | The browser was lost, or AI gave no usable answer in Hybrid. Run the test again. |
| **Not run** | Strict only: the test needs AI, so it was not started. |

A pass means exactly what the steps check, and no more. If a test only clicks through a page, a Strict pass proves only that the clicks worked. Add a check for each result that matters.

## Repair a test after your app has changed { #repair }

_Also called: update saved steps, fix a broken test, re-record, heal a test, undo a repair._

When a run ends **Failed** or **Incomplete** because your app changed on purpose, you do not have to edit the steps by hand:

1. Open the test's latest run and click **Repair**. For several tests, tick them in **Scenarios** and click **Repair (N)**.
2. The AI agent runs the test again and works around what changed.
3. If that run passes, its steps replace the saved ones. If it fails, nothing changes.
4. A Strict run then starts by itself to check the new steps with no AI.

Open the repair run to see the result of that check:

| Result | Meaning |
| --- | --- |
| **Confirmed** | The new steps passed again in Strict. |
| **The new steps failed** | They do not hold on their own. Fix the step the check names, repair again, or undo the repair. |
| **Not confirmed** | The check could not run in Strict, for example because the test has a visual check, or it ended without a result. |

The repair run also lists **what changed in the steps**. Read the entries marked with a warning first: they change what the test checks. If a repair is wrong, click **Undo repair**. It works as long as nobody has changed the steps since.

!!! warning "Repair is for changes you wanted"

    If the app should not have changed, the red result is a real defect. Report it instead of repairing the test. See [Bug or test problem?](../guides/debug-a-run.md#triage).

**Repair** is offered only on the latest run of a test with saved steps, and only when that run did not pass. The repair and its check are two runs, and both count against your plan's [steps](../get-started/plans-and-limits.md#what-a-step-is).

## Good to know { #good-to-know }

- **IDs that change break Strict runs.** If your app gives products or records new IDs whenever its data is loaded again, a step saved with such an ID stops matching. Repair fixes it until the next change. A stable `data-testid`, or a test that finds the item by its name, lasts longer.
- **Several tests share one job.** With the [Run Queue](../guides/run-tests.md#order-and-queue) on **Sequential**, up to 10 Strict or Hybrid tests run one after another in the same GitHub Actions run, which saves the start-up time of each. Their GitHub Actions links can open the same run.
- **No skills.** Strict and Hybrid runs do not write [agent skills](agent-skills.md), also with **Auto-update** on.
- **Steps count the same.** A run counts against your plan's steps in every mode.

## Related topics

- [Intent-driven and Scripted Tests](intent-and-scripted-tests.md)
- [Self-Healing](self-healing.md)
- [Verdict Integrity](verdict-integrity.md)
- [Run tests and test plans](../guides/run-tests.md)
- [Read a run and debug a failure](../guides/debug-a-run.md)
