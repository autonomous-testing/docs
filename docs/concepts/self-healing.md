---
title: Self-Healing
description: "How Wopee.io self-healing works: accessibility-first locators with automatic fallback, a self-troubleshooting sub-agent, and per-project agent skills."
type: Concept
updated: 30 December 2026
---

# Self-Healing (Wopee.io)

Self-healing is how Wopee.io keeps tests running when your UI changes. Instead of relying on stored selectors that break with every refactor, the agent reads your app's accessibility tree at run time, falls back through alternative locator strategies, troubleshoots stuck steps with a focused sub-agent, and records what it learns about your app in per-project skills.

## What this page covers

The mechanisms behind self-healing: how the agent locates elements, what happens when a step fails, and how the agent gets better at your app over time. For the full list of interaction tools and assertions, see [Tools & Assertions](tools-and-assertions.md).

!!! note "Self-healing is part of Adaptive runs"

    In the [Strict and Hybrid run modes](run-modes.md), saved steps run exactly as written: a saved locator that no longer matches fails the step instead of being healed. When your app has changed on purpose, [Repair](run-modes.md#repair) lets the agent heal the test once and saves the new steps.

---

## Accessibility tree first, not stored selectors

The agent does not replay a script of hard-coded selectors. On every step it takes a structured snapshot of the page's **accessibility tree**: the interactive elements with their roles, accessible names, and references the agent can act on.

Because the agent targets elements by role and name ("the **Checkout** button", "the **Email** field"), changes that preserve your app's semantics, such as restyled components, moved markup, or new CSS classes, do not break the step. The agent simply finds the same element in the fresh snapshot.

Before acting, the agent converts its pick from the snapshot into a **durable role-and-name locator** and verifies it still points at the exact same element. If that identity check fails, the agent refuses to act on the wrong element and re-targets instead of clicking whatever happens to match. The durable locator, not a snapshot-internal reference, is what lands in your generated code.

## Locator fallback, automatic

When the agent interacts with an element, it selects a locator strategy in this order:

1. **ARIA tree (preferred)** – Role/name-based locators from accessible markup. Stable and intent-focused.
2. **HTML attributes** – `data-testid` and other data-test IDs, element IDs, CSS/XPath.
3. **Visual location** – x, y position on screen. Last resort for canvas elements or icons without DOM hooks.

If the preferred strategy fails, the agent automatically tries the next one. The strategy that works is written into the generated Playwright code, so code generated from a passing run uses the same locators the agent proved during the run.

!!! tip "Help the agent help you"

    Add `data-testid` (or similar data-test IDs) to key elements. When accessible markup is ambiguous, these give the fallback chain a stable second option before it has to resort to visual location.

## Self-troubleshooting sub-agent

When a step fails repeatedly (typically after two attempts), the agent does not blindly retry. It calls its **Troubleshoot** tool, which spawns a focused troubleshooting sub-agent against the same live browser session (see the [tool summary](tools-and-assertions.md#troubleshoot-tool)). The sub-agent examines the page with a different lens, a fresh accessibility snapshot plus browser devtools, and may take safe recovery actions itself, such as dismissing a stray dialog, to unstick the page. Everything it does is recorded in the run.

It returns a structured result: **recovered** (the page is unstuck and the step can proceed), **diagnosed** (root cause plus a recommended next step and a better locator), or **blocked**. Troubleshooting is bounded, a few minutes and a handful of actions per attempt, and a few attempts per run, so it cannot eat the run's budget.

The main agent uses that result to continue. Only when troubleshooting cannot resolve the step does the agent escalate:

- **Human handoff** – The agent yields browser control to you with a reason and a suggested action (typical for CAPTCHA, MFA, or unknown credentials), then resumes autonomously once you have unblocked it.
- **Reported issue** – The step is reported as a finding with the evidence attached, instead of being silently skipped.

## No endless retries

A step that keeps failing is abandoned, not retried forever. After three ineffective attempts on the same step (for example, clicks that provably change nothing on the page), the agent fails the step with the evidence attached and moves on. You get an honest failure quickly instead of a run that spends its whole budget on one broken step.

## Built-in recovery, before healing is needed

Some breakage never reaches the fallback chain because it is handled inline:

- **Consent banners and overlays** – Detected and dismissed automatically, with accept-button patterns in 15+ languages.
- **Iframes** – An element that is not in the top document is searched inside child frames automatically, including cross-origin frames.
- **Unsettled pages** – Before acting, the agent waits for the element's frame to stop re-rendering; after state-changing actions it waits for the transition to settle.
- **Silent failures** – Filled values are read back and verified, and clicks that reach the page but change nothing are detected and retried differently instead of being reported as done.

## Per-project agent skills

A project can also give the agent **skills**: short `SKILL.md` files in the project repository (`wopee/skills/<name>/SKILL.md`) with know-how about your app's flows, quirks and widgets. The agent reads them at the start of a run. With **Auto-update**, it can commit one new or updated skill after a run, so later runs start with what earlier runs learned. Nobody approves these commits, so review them.

Each project controls this under **More** › **Settings** › **Skills**. The default is **Off**.

| Mode            | Behavior                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------ |
| **Off**         | The agent runs without project skills.                                                           |
| **Read-only**   | The agent loads existing skills but never modifies them.                                         |
| **Auto-update** | The agent loads skills and may commit one new or updated skill to the repository after each run. |

The **Auto-update** review runs after the verdict is final and cannot change it. Skills the agent reads during a run do steer what it does and how it judges the result. For the file format, how skills are loaded and how they interact with the Run Queue, see [Agent Skills and Run Queue](agent-skills.md). For which mode to use when, see [Agent Skills: good practices](../guides/agent-skills.md).

## Self-healing never changes a verdict

Self-healing applies to *locating and interacting* with elements. It does not apply to test verdicts. Defined assertions are never "healed": if an assertion fails, the step fails, and the result carries the evidence (screenshots and logs) so you can see exactly what happened.

Healing also never rewrites a test onto a different element. A healed locator is accepted only when it provably matches the originally recorded element or the step's intent; otherwise the run proceeds without recording a heal, and your test stays as you defined it.

Verdicts are guarded in the other direction too: a pass must rest on evidence the run actually observed. See [Verdict Integrity](verdict-integrity.md).

## Related topics

- [Run modes: Adaptive, Hybrid and Strict](run-modes.md)
- [Agent Skills and Run Queue](agent-skills.md)
- [Tools & Assertions](tools-and-assertions.md)
- [Verdict Integrity](verdict-integrity.md)
- [Analysis Process](analysis-process.md)
- [Project Context](../guides/project-context.md)
- [Intent-driven and Scripted Tests](intent-and-scripted-tests.md)
- [Quickstart](../ai-agent.md)
