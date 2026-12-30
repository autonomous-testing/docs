---
title: Verdict Integrity
description: "How Wopee.io checks that an AI agent's Passed verdict rests on evidence the run observed: Passed, Failed and Incomplete, and the Report only and Enforce modes."
type: Concept
updated: 30 December 2026
---

# Verdict Integrity

Verdict integrity is how Wopee.io makes sure a **Passed** verdict rests on what the test run actually observed, not on the AI agent's own words. The rule is short: **no proof, no pass.** An AI testing agent writes its own report, and that report ends with a verdict; Wopee.io checks that verdict against the record of the run. Verdict integrity is an **experimental preview**.

<div class="yt-facade"><a href="https://youtu.be/DF_2-VGVQKk" data-yt="DF_2-VGVQKk" data-title="When AI tests pass but prove nothing: catching false passes in end-to-end testing"><img src="https://i.ytimg.com/vi/DF_2-VGVQKk/hqdefault.jpg" alt="" width="480" height="360" fetchpriority="high"><span class="yt-facade__play">Play: When AI tests pass but prove nothing, 6 minutes</span></a></div>

When AI tests pass but prove nothing: a claimed pass becomes Incomplete under Enforce, and goes green once the test checks what it reports.
{ .wo-video-caption }

!!! info "For product owners and CTOs"

    A green result now means the test run proved what it checked, not just that the AI agent said so. When the run cannot show the proof, the result is held back as Incomplete instead of counting as a pass. Incomplete is not a bug in your app; it tells your team which test needs one more check.

## What this page covers

The idea behind verdict integrity, the three verdicts, the two project modes, where you see the result, a reference of every gate with its usual causes and fixes, and what to do when a run is flagged. For how the agent interacts with your app and what an assertion is, see [Tools & Assertions](tools-and-assertions.md).

---

## How it works

After every agent test run, Wopee.io compares the agent's claim with the record of the run: which steps really happened, which assertions really ran, which inputs really reached the page, and which values in the report were actually recorded. When the record does not support the claim, an **integrity check** flags the run and states why.

Runs in the [Strict and Hybrid run modes](run-modes.md) are not part of this, whatever the project setting is. No agent draws a conclusion there: the verdict is what the saved steps themselves returned, so there is no claim to check.

<figure markdown="span">
  [![Flow diagram: an agent run that claims Passed goes through integrity checks. If the evidence supports it, the run stays Passed. If evidence is missing, the pass is flagged: in Report only it stays Passed with an amber ring and a Verdict Integrity section in the report; in Enforce it becomes Incomplete, or Failed if one of the run's own assertions failed.](../img/concepts/verdict-integrity/verdict-flow.svg#only-light){ width="720" height="500" }](../img/concepts/verdict-integrity/verdict-flow.svg)
  [![Flow diagram: an agent run that claims Passed goes through integrity checks. If the evidence supports it, the run stays Passed. If evidence is missing, the pass is flagged: in Report only it stays Passed with an amber ring and a Verdict Integrity section in the report; in Enforce it becomes Incomplete, or Failed if one of the run's own assertions failed.](../img/concepts/verdict-integrity/verdict-flow-dark.svg#only-dark){ width="720" height="500" }](../img/concepts/verdict-integrity/verdict-flow-dark.svg)
  <figcaption>What happens to a claimed pass after the integrity checks, in each mode.</figcaption>
</figure>

The integrity checks fall into a few categories. Typical examples:

- **A step or assertion that never happened** – the test case defines a step or an assertion, but the run skipped it or it changed nothing on the page.
- **A run that asserted nothing** – the agent clicked and typed through the app but never verified anything.
- **Input that never reached the page** – a key press the app provably never received, even after a retry.
- **A report on values nothing recorded** – the report quotes a number or text that no assertion, no recorded visual check and no test input backs up. The agent saying it saw the value is not enough.

The set of integrity checks is improved continuously, so new runs may be judged by checks this page does not name. The report always names the check that fired. In the report and in tooltips, integrity checks are called **gates**. Every gate is described in the [Gate reference](#gates).

## Three verdicts

<figure markdown="span">
  [![The three verdicts: Passed in green, the run established the result the test asks for. Failed in red, the run found evidence that the app does not behave as the test expects. Incomplete in amber, the run did not establish its result or could not finish, which is not a defect in your app and counts with the failures.](../img/concepts/verdict-integrity/verdicts.svg#only-light){ width="720" height="250" loading="lazy" }](../img/concepts/verdict-integrity/verdicts.svg)
  [![The three verdicts: Passed in green, the run established the result the test asks for. Failed in red, the run found evidence that the app does not behave as the test expects. Incomplete in amber, the run did not establish its result or could not finish, which is not a defect in your app and counts with the failures.](../img/concepts/verdict-integrity/verdicts-dark.svg#only-dark){ width="720" height="250" loading="lazy" }](../img/concepts/verdict-integrity/verdicts-dark.svg)
  <figcaption>Passed, Failed and Incomplete at a glance.</figcaption>
</figure>

| Verdict        | Color | Meaning                                                                                                         |
| -------------- | ----- | --------------------------------------------------------------------------------------------------------------- |
| **Passed**     | Green | The run established the result the test asks for.                                                               |
| **Failed**     | Red   | The run found evidence that the app does not behave as the test expects, for example an assertion that failed. |
| **Incomplete** | Amber | The run did not establish the result it claimed, or could not finish. It is not a defect in your app.           |

Incomplete also covers runs that could not finish, for example when the test browser was lost mid-run; the report then lists the cause apart from app issues (see [Test-environment problems](#test-environment-problems-are-listed-apart)). In totals, pass rates and filters, Incomplete is counted with the failures, so it never raises a pass rate.

A fourth result, **Not run**, belongs to the [Strict run mode](run-modes.md#not-run): the test needs AI, so it was not started. It is neither a pass nor a failure.

In Report only mode, a pass the integrity checks dispute stays **Passed** and carries an amber ring. See below.

## Report only and Enforce

Each agent project chooses what happens when an integrity check disagrees with the agent's verdict. Project admins change it under **More › Settings › Verdict** (the **Verdict Enforcement** setting) and save; other members see the setting read-only. The setting applies to future runs.

| Mode                      | What happens to a flagged verdict                                                                                                                                                                                                                                                                                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Report only** (default) | The verdict stays as the agent reported it and every count stays the same. The report gets a **Verdict Integrity** section with the result of the integrity checks, and a flagged pass carries an amber ring so you know to look.                                                                                                                                      |
| **Enforce**               | A flagged pass becomes **Incomplete**. If one of the run's own assertions failed, it becomes **Failed** instead. Enforce also works the other way: a Failed verdict that nothing in the run's record supports becomes **Incomplete**, so you are not sent hunting for a defect the run never showed. The report names the integrity check that caused the change and why. |

Start with Report only: watch the amber rings for a few runs and fix the tests they point to. Switch to Enforce when you rely on pass rates, or when Wopee.io results gate a release or a CI pipeline, so that an unproven pass can never count as green. For a step-by-step plan, see [Roll out Enforce in 2 weeks](../guides/roll-out-enforce.md).

<figure markdown="span">
  ![Verdict Enforcement setting with the Report only and Enforce options, Enforce chosen, and a description of when a pass is downgraded to incomplete](../img/concepts/verdict-integrity/settings-verdict.webp){ width="670" height="250" loading="lazy" }
  <figcaption>More › Settings › Verdict, with Enforce selected.</figcaption>
</figure>

## Where you see it

- **Run report** – The report of every test run includes a **Verdict Integrity** section near the end: the mode, what was checked, which integrity checks fired (listed as **Gates triggered**) and the verdict the evidence supports (**Shadow verdict**).
- **Analysis, Scenarios and Runs tabs** – In Report only, a flagged pass shows as a green dot with an amber ring. Hover it and the tooltip names the integrity check that disagreed. In Enforce, the run's status dot or icon is amber and reads Incomplete; to see which integrity check caused the change, open the run report. Pass/fail charts and tallies count Incomplete with the failures.

<figure markdown="span">
  ![Analysis tab of a demo project: the checkout test's card has an amber dot and reads "Test incomplete · 6 steps"; its tooltip says "Test incomplete" with the last run marked amber](../img/concepts/verdict-integrity/incomplete-run.webp){ width="560" height="248" loading="lazy" }
  <figcaption>In an Enforce project the agent claimed a pass; the Analysis tab shows the run as Incomplete in amber. The tooltip does not name the integrity check, the report does.</figcaption>
</figure>

<figure markdown="span">
  ![End of the same run report: the final analysis quotes the Backpack price ($29.99) and tax ($2.40) and ends with the agent's own "Verdict: PASSED". The Verdict Integrity section below shows Enforce mode, the flagged report values "29.99" and "2.40" (unverified), the gate that fired, the shadow verdict INCOMPLETE and the line explaining the downgrade. Internal identifiers are blurred.](../img/concepts/verdict-integrity/report-verdict-integrity.webp){ width="726" height="476" loading="lazy" }
  <figcaption>The report quoted prices no assertion recorded, so the pass became Incomplete. Gates triggered names the integrity check; Shadow verdict is the verdict the evidence supports; the last line explains the change.</figcaption>
</figure>

## Keep the result as evidence { #evidence }

Every agent run leaves a record you can keep: the Verdict Integrity section of the report, and the same result as fields through the [Wopee.io MCP server](../guides/wopee-mcp/index.md).

### What the report section lists

The Verdict Integrity section at the end of each run report has these lines:

| Line                   | What it holds                                                                                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Enforcement mode`     | The project's mode for this run: `REPORT_ONLY` or `ENFORCE`.                                                                                                             |
| `Defined assert steps` | Every assertion the test case defines: its step ID (for example `TS004`), its type (for example `TEXT_ASSERT`) and what happened to it (see the table below), or `none`. |
| `Assertion records`    | How many assertions the run recorded, followed by **Flagged report values**: values the report quotes that no assertion recorded.                                        |
| `Gates triggered`      | Each integrity check that fired, with its evidence, or `none`.                                                                                                           |
| `Shadow verdict`       | The verdict the evidence supports. In Report only, when it differs from the run's verdict, the line says the verdict was left unchanged.                                 |

Some runs add a line for a repeated-action goal or for the test's objective.

What can happen to a defined assertion:

| Outcome                 | Meaning                                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ |
| `dispatched_passed`     | The assertion ran and passed.                                                                                |
| `dispatched_failed`     | The assertion ran and failed.                                                                                |
| `errored`               | The assertion ran but ended with an error, so it proved nothing.                                             |
| `skipped`               | The assertion never ran.                                                                                     |
| `downgraded_to_other`   | The step ran as an action instead of a check, for example a click.                                           |
| `covered_type_fallback` | No assertion could be tied to this step, so a recorded assertion of the same type is counted as covering it. |

### The same result through MCP or the API

`wopee_fetch_executed_test_cases` returns every run of one analysis, each with these fields:

| Field                     | What it holds                                                                                                                                                                                         |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `uuid`                    | The run's ID.                                                                                                                                                                                         |
| `createdAt`, `finishedAt` | When the run was created and when it finished, as UTC timestamps.                                                                                                                                     |
| `agentReportStatus`       | The run's verdict as stored: `PASSED`, `FAILED` or `INCOMPLETE`.                                                                                                                                      |
| `agentReport`             | The full report text, including the Verdict Integrity section.                                                                                                                                        |
| `verdictIntegrity`        | A JSON string, for example `{"shadowVerdict":"INCOMPLETE","gates":[{"gate":"defined-assert-completeness","evidence":"..."}]}`. It is `null` when no integrity check fired.                            |
| `integrityFlagged`        | `true` when the shadow verdict differs from the stored verdict, which happens in Report only. Under Enforce the stored verdict already is the shadow verdict, so it is `false`. `null` on older runs. |

The mode and the per-assertion outcomes are not separate fields: read them from the Verdict Integrity section in `agentReport`. For a quick overview, `wopee_fetch_test_inventory` marks a flagged pass with `verdictGateDisagreed: true`.

## Gate reference { #gates }

With Wopee.io, a pass the agent cannot prove never counts as a clean green. In Report only it carries an amber ring; in Enforce it becomes Incomplete. And every flag comes with a reason in plain words and a concrete fix, so your team knows what to change instead of re-running and hoping.

Each check has a short ID, its **gate**. You see it in the tooltip on the run (for example _Verdict gate disagreed: defined-assert-completeness_), in the **Gates triggered** line of the report and in `verdictIntegrity.gates`. Below is one section per gate: what the run could not prove, how the evidence reads in the report (examples are shortened), the usual causes and the usual fix.

Every fix names what to change:

- **The test case's description or steps.** Editing the description of a test that has recorded steps does not change the steps: the next run replays their old wording until the steps are generated again. See [Change what a scripted test checks](intent-and-scripted-tests.md#change-what-a-scripted-test-checks).
- **The project context**, for a rule that holds for every test. See [Project context](../guides/project-context.md).
- **An added assertion**: a check step in the test case, or an expected result in its description that the agent has to verify.
- **Not the test**: the app or the test environment. Re-run.

What a gate does to the verdict:

- In **Report only**, no gate changes the verdict. The report lists the gate, and the **Shadow verdict** line says what Enforce would have done. A disputed pass stays Passed with an amber ring.
- In **Enforce**, most gates turn a claimed pass into **Incomplete**. `unsupported-failure` turns a failure nothing supports into Incomplete. `prose-assertion-conflict` and `observed-value-conflict` turn a claimed pass into **Failed**, because a check the run itself made disagreed.
- `objective-coverage`, `guard-prescribed-assertion` and `self-flagged-discrepancy` are informational only: they appear in the report and never change the verdict, in either mode.

### A saved assertion did not run (defined-assert-completeness) { #defined-assert-completeness }

- **What it means:** the agent reported Passed, but a check step the test case defines (Text assert, Visual assert, Verify visibility, Verify state, Verify count or URL assert) never ran to a result: it was `skipped`, `errored` or `downgraded_to_other` (see the outcome table above). Only claimed passes are checked. A test case without steps defines no checks, so this gate never fires for it; `evidence-floor` and the other gates still apply. In Enforce the run becomes Incomplete.
- **In the report:** `defined step TS004 (TEXT_ASSERT) "Check the order total"`, followed by what happened, for example `never dispatched as an assert` or `dispatched as CLICK instead of an assert`.
- **Usual causes:** the text or element the check names changed on the page; the agent ran out of steps or stopped early; it clicked the element instead of checking it; the check itself errored.
- **Usual fix:** if the app changed on purpose, update the check in the test case's **steps**. If the app changed by mistake, it is **not the test**: report the app defect. If the check errored once, re-run.

### A test step did not happen (defined-step-completeness) { #defined-step-completeness }

- **What it means:** the agent reported Passed, but a step the test case defines that is not a check (a click, a fill, a navigation) was never attempted, every attempt errored, or every click changed nothing on the page. A step retried until it worked counts as done. In Enforce the run becomes Incomplete.
- **In the report:** `defined step TS006 "Open the shopping cart"`, followed by `never attempted`, `3 attempt(s), none of which changed the page` or `2 attempt(s), all of which errored`.
- **Usual causes:** the flow changed and the step is no longer needed or is in a new place; a cookie banner or a dialog covers the element; the app ignores the click (a disabled button, a slow page).
- **Usual fix:** if the flow changed on purpose, update or delete the step in the test case's **steps**, or delete all steps and generate them again. If a banner or dialog gets in the way of every test, say how to close it in the **project context** (**Always and never**). If the app ignores a valid click, it is **not the test**.

### A value in the report was never checked (fabrication) { #fabrication }

- **What it means:** the agent reported Passed, and its report quotes a value that nothing in the run backs: no assertion recorded it, no test input supplied it, and no verified screenshot shows it. The gate also flags a screenshot the report cites that was never attached (`artifact`), a value the report ties to a field whose own check recorded something else (`misattribution`), and a claim that two fields match when their checks recorded different values (`unsupported-match`). Tests that only open a page or sign in are exempt. In Enforce the run becomes Incomplete.
- **In the report:** `PASSED verdict with 2 assertion record(s) and 2 unverified value(s): "29.99", "2.40"`. The **Assertion records** line lists the same values under **Flagged report values**.
- **Usual causes:** the test checks the total, but the report also quotes the item price and the tax; the agent read a number off the screen without a check; the report cites a screenshot by a number that does not exist.
- **Usual fix:** add an **assertion** for every value the report should state, for example assert the item price and the tax, not only the total. If the report should not quote such values, say which results count in the test case's **description**. A `misattribution` can also be a real app defect: the app shows the value in the wrong field.

### The run checked nothing (evidence-floor) { #evidence-floor }

- **What it means:** the agent reported Passed after clicking and typing through the app, but no assertion passed, so the pass rests only on the agent's own words. A wait that never confirmed does not count. Tests whose goal only opens a page or signs in (it starts with "Navigate to", "Open", "Go to", "Log in", "Sign in" or "Setup" and asks to verify nothing) are exempt, and so are runs that never interacted with the app. In Enforce the run becomes Incomplete.
- **In the report:** `PASSED verdict with substantive interactions and no passing assertion (0 record(s) held)`.
- **Usual causes:** the description says what to do but not what to check; the expected result is vague, such as "the checkout works".
- **Usual fix:** add a concrete expected result to the test case's **description** (for example: PASSES WHEN the confirmation "Order placed" is shown), or add a check step to its **steps**. For a rule that holds for every test, use **How to judge a test** in the **project context**.

### Input never reached the page (undelivered-input) { #undelivered-input }

- **What it means:** the agent reported Passed, but at least one key press or typed input never reached the page, even after Wopee.io retried it. Any step reported as done with that input did not happen. In Enforce the run becomes Incomplete.
- **In the report:** `PASSED verdict with 2 input(s) the browser never received.`
- **Usual causes:** the keys went to a canvas, an iframe or an overlay that does not take focus; the page was still loading or covered by a dialog; a game or canvas app needs a click before it takes keys.
- **Usual fix:** often **not the test**: re-run. If it repeats, add a step that clicks the target before the key presses to the test case's **description or steps**, or describe how the app takes focus in the **project context**. See [Test canvas apps and games](../guides/test-canvas-apps-and-games.md).

### Fewer repetitions than the test asks for (iteration-shortfall) { #iteration-shortfall }

- **What it means:** the test case states an explicit count of iterations, cycles, spins, rounds or repetitions (for example "play 10 rounds"), the agent reported Passed, and the run shows fewer. Only repetitions the run can show count; the agent's own count in its report is not enough. In Enforce the run becomes Incomplete.
- **In the report:** `PASSED verdict on an explicit objective of 10 round(s) with evidence of only 3 completed`, followed by how the repetitions were counted.
- **Usual causes:** the agent stopped early or ended the run with a summary; the repetitions have no check between them, so nothing shows each one happened.
- **Usual fix:** in the test case's **description or steps**, keep the count and add a check after each repetition, for example "after each round, assert the round counter". If the app repeats by itself, say so in the description ("the game plays the 10 rounds automatically"); then no count is enforced.

### A failure nothing in the run supports (unsupported-failure) { #unsupported-failure }

- **What it means:** the agent reported Failed, but nothing the run recorded supports it: every assertion passed and none failed or errored, every defined step and check happened, every input arrived, any required count was met, and the report quotes no unchecked value and raises no issue. An issue that the run's own actions disprove is not counted. The stated reason may be a criterion the test never set. In Enforce the run becomes Incomplete, not Passed; in Report only it stays Failed.
- **In the report:** `FAILED claim unsupported by any recorded evidence: 4 passing assertion(s), 0 failed, 0 errored, no reported issue, no unverified values, no undelivered input`. In Enforce, the report also says `verdict claim withdrawn by integrity gate: FAILED → INCOMPLETE`.
- **Usual causes:** the agent judged the run on something the test does not ask, such as the page it ended on; the description names an expectation that no check covers.
- **Usual fix:** if the reason matters, add an **assertion** for it. If it does not, make the expected result in the test case's **description** explicit, or record the behaviour under **By design (not a bug)** in the **project context**.

### A check was made on an element nobody identified (unproven-target) { #unproven-target }

- **What it means:** the agent reported Passed, and a passing assertion was made on an element the run could not identify for sure, for example one of several identical elements picked by its position. The element may be the right one; nothing showed it is. A later check of the same step on an identified element clears it, and clicks alone never trigger it. In Enforce the run becomes Incomplete.
- **In the report:** `PASSED verdict with 1 passing assertion(s) taken on an element whose identity was never proven: "Verify the Buy button is visible"`, followed by the element the agent used.
- **Usual causes:** the page has several elements with the same label (one "Buy" button per product card, a hidden copy for mobile); the step names the element too loosely.
- **Usual fix:** name the element uniquely in the test case's **description or steps**, by its section, card or nearby text ("the Buy button in the Backpack card"). Describe repeated elements in the **project context** (**Key pages**, **Stable locators**). In the app, unique accessible names or test IDs remove the guess for every test.

### A check ended with an error (errored-acceptance) { #errored-acceptance }

- **What it means:** the agent reported Passed, but an assertion errored before it produced a result. An errored check means unknown, not success. It also covers checks the agent added on its own and tests without steps. A retry of the same check that reached a result clears it; a wait that never confirmed is not counted. In Enforce the run becomes Incomplete.
- **In the report:** `PASSED verdict with 1 acceptance assertion(s) that errored before producing a result: "Check the order total" (visualAssert: ...)`.
- **Usual causes:** a network problem or timeout mid-run; the page closed or navigated away during the check.
- **Usual fix:** **not the test**: the test environment. Re-run. If the same check errors on every run, make it smaller or more specific in the test case's **steps**.

### A claimed change in a value does not match the readings (movement-claim-conflict) { #movement-claim-conflict }

- **What it means:** the agent reported Passed and claims that an amount moved ("the balance decreased by 50.00"), or the test case states it as a formula (opening balance minus a variable), but no two readings the run checked on the same field differ by that amount. It applies only when the run read a field at least twice with different amounts. The run cannot tell what moved the value, so in Enforce it becomes Incomplete, not Failed.
- **In the report:** `PASSED verdict with 1 claimed movement(s) no pair of asserted readings supports: ...`, followed by `Asserted readings:` and the values the checks recorded.
- **Usual causes:** the agent submitted the action twice, for example after a slow response, so the value moved twice; the app moved a different amount (a fee, rounding); something else changed the value during the run.
- **Usual fix:** watch the run video. If the agent submitted twice, add "submit once; if nothing happens, wait, do not submit again" to the test case's **description**, or to **Always and never** in the **project context** for every test. If the app moved the wrong amount, it is **not the test**: report the app defect.

### The run's own check failed (prose-assertion-conflict) { #prose-assertion-conflict }

- **What it means:** the agent's report says Passed, but an assertion the run made itself ran and failed. The report does not get to overrule it. A wait that never confirmed is not counted. In Enforce the run becomes **Failed**; in Report only it stays Passed with an amber ring.
- **In the report:** `PASSED verdict with 1 acceptance assertion(s) that ran and failed: "Check the cart shows 2 items" (textAssert: ...)`.
- **Usual causes:** a real app defect; the expected value in the check is out of date because the app changed on purpose; the check ran before the page updated.
- **Usual fix:** if the app is wrong, it is **not the test**: report the app defect. If the app changed on purpose, update the expected value in the test case's **steps** (or the description, then generate the steps again). If the check ran too early, add a wait for the result before the check in the **steps**.

### A visual check passed although nothing changed (observed-value-conflict) { #observed-value-conflict }

- **What it means:** a visual assertion asked to confirm a change graded itself passed, but the value it saw is the same as the one it should differ from: the change never happened. In Enforce the run becomes **Failed**; in Report only it stays Passed with an amber ring.
- **In the report:** `PASSED verdict with 1 visual assertion(s) that reported "passed" while their observed value matches the reference`, followed by the element and the value it saw.
- **Usual causes:** the action before the check did not take effect (an ignored click, a failed request); the check ran before the page updated; an app defect.
- **Usual fix:** if the action should have changed the value, it is **not the test**: check the app and re-run. If the check ran too early, add a wait before it in the test case's **steps**, and state the expected new value in the check.

### The checks do not answer the test's comparison (objective-coverage) { #objective-coverage }

- **What it means:** the test's goal asks for a comparison (matches, equals, changed, increased), the agent reported Passed, and an automatic review found that none of the assertions makes that comparison: they checked something else, such as that an element is visible, or compared with a number the agent remembered. Informational only: the verdict does not change. Before the run ends, Wopee.io can ask the agent for the missing check.
- **In the report:** `PASSED verdict on a comparison objective ("The balance in the popup matches the account list") with 2 assertion record(s), none of which performs the comparison`, followed by the reason.
- **Usual causes:** the comparison needs two readings and the run checked only one; the value it compared with came from the agent's memory, not from a check.
- **Usual fix:** add an **assertion** for each side of the comparison. In the test case's **description**, name both places and the expected relation ("the balance in the popup equals the balance in the account list").

### A check was made only because Wopee.io asked for it (guard-prescribed-assertion) { #guard-prescribed-assertion }

- **What it means:** one or more checks ran only because Wopee.io asked the agent for them before the run could end, usually the missing comparison from `objective-coverage`. A check that could not be answered from the screen (`unanswerable`) measured nothing and is left out of the verdict. A check that produced a real result (`disagreed`) counts like any other. Informational only, on any verdict.
- **In the report:** `1 acceptance check(s) were dispatched only because an advisory stop guard asked for them: visualAssert "..." (unanswerable).`, then `Advisory: this gate changes no verdict.`
- **Usual causes:** the test's comparison was not checked, so Wopee.io asked for it; the question named a value that was no longer on the screen.
- **Usual fix:** add the comparison as its own **assertion**, or name it as an expected result in the test case's **description**, so the run checks it without being asked. If the check `disagreed` and the run failed, read it like any failed check.

### The report flags its own discrepancy (self-flagged-discrepancy) { #self-flagged-discrepancy }

- **What it means:** the agent reported Passed, but its report contains a sentence that flags a problem: it mentions a discrepancy, says something "should be investigated", or says a value "does not match the expected" one. Informational only: the same words also describe harmless notes, so the verdict does not change.
- **In the report:** `PASSED report flags its own discrepancy: "The total does not match the expected amount."`, then `Advisory: the verdict is unchanged.`
- **Usual causes:** the agent saw a real problem and still passed the run; a harmless note about the run itself, such as a retried click.
- **Usual fix:** read the sentence. If it describes the app behaving wrongly, add an **assertion** for it so the run fails on it. If it is harmless, nothing to do. To say which differences count as defects in every test, use **How to judge a test** in the **project context**.

## When a run is flagged or Incomplete

A flag means the pass was not proven, not that it was wrong: the app may be fine.

- Open the run report and read the **Verdict Integrity** section. It names what the run did not prove.
- Find each gate listed under **Gates triggered** in the [Gate reference](#gates). It gives the usual causes and the usual fix.
- If the test should check that value or step, add an assertion for it (for example, assert the item price and the tax, not only the total) and run the test again.
- If the report lists a test-environment problem, such as a lost browser connection or an expired login session, run the test again. It says nothing about your app.

## Explain or fix a flagged run with the Assistant { #assistant }

Ask the **Assistant**, or your coding agent through the [Wopee.io MCP server](../guides/wopee-mcp/index.md), in plain words, for example "Why was the last checkout run flagged?" or "Propose a fix for this Incomplete run". For assistants answering a tester: say what the run could not prove in the words of the gate's heading above, and quote the value or step from the evidence. Avoid internal terms such as "shadow verdict", "integrity gate" or a bare gate ID; give the gate ID at most in brackets. Offer 1 to 3 fixes, each naming its target: the test case's description or steps, the project context, an added assertion, or not the test (the app or the test environment; re-run). When a fix edits the description of a test that has recorded steps, say that the steps keep their old wording until they are generated again, and offer **Generate steps for** that test.

## Test-environment problems are listed apart

Some problems come from the test browser, not from your app: a dropped click, a browser action that timed out, a slow page read or an expired login session. The agent does not report these as issues in your app. The report lists them in their own **Test environment (not the application)** section, so a flaky runner is never mistaken for a bug. If the browser connection is lost mid-run, the report says so in a separate note, and the run is recorded as Incomplete when it could not reach its result.

## Related topics

- [Roll out Enforce in 2 weeks](../guides/roll-out-enforce.md)
- [Read a run and debug a failure](../guides/debug-a-run.md)
- [Tools & Assertions](tools-and-assertions.md)
- [Self-Healing](self-healing.md)
- [Intent-driven and Scripted Tests](intent-and-scripted-tests.md)
- [Analysis Process](analysis-process.md)
- [Quickstart](../ai-agent.md)
