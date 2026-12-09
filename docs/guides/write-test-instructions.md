---
title: Write test instructions
description: "What to type into Test instructions, Additional instructions and a test's Description in Wopee.io: the GOAL, PASSES WHEN, MUST NOT, DATA format, good and bad examples, and why passwords go into variables."
type: How-to
updated: 8 December 2026
---

# Write test instructions

Commander has three places where you tell the agent what to test in plain words. This page shows what to type in each one, with examples. The rule is the same everywhere: **say what the user wants and what must be true afterwards, not which buttons to click.**

## Before you start

- You have an account in [Commander](https://cmd.wopee.io/login).
- If your app needs a sign-in, read [Test an app behind a login](../first-green-test/test-behind-a-login.md) first. The test account goes into variables, not into these fields.

## The three places { #three-places }

_Also called: prompt, prompting, instructions for the agent, what to write._

| Where | What it steers | What to type |
| --- | --- | --- |
| **Test instructions** in the **NEW PROJECT** form (optional) | The first analysis of the project | One or two sentences that name the flows or risks to focus on |
| **Additional instructions** under **Overview** › **Generate scenarios** | Scenario generation in one analysis. They are saved for the analysis and sent with every later generation in it | One focus for this generation |
| A test's **Description**, for example in **+ New test** | One test, on every run | The whole test: GOAL, PASSES WHEN, MUST NOT, DATA |

Rules that every test shares, such as roles, test data and never-do rules, belong in none of these. Put them once into the [project context](project-context.md).

## Test instructions { #test-instructions }

1. Click **NEW PROJECT** and paste the URL of your app.
2. Under **Test instructions**, name the flows that matter most. The chips **Login**, **Sign-up**, **Checkout**, **Smoke tests** and **Visual issues** add a ready-made sentence.
3. Click **Create project and generate tests**.

**Result:** the first analysis starts with your focus. Leave the field empty and the agent decides what to cover.

| | Example |
| --- | --- |
| Bad | _Test the application._ |
| Good | _Sign in with the test account, add an item to the cart and complete checkout. Do not test the newsletter sign-up._ |

The good example names a flow, its end and what to leave out.

## Additional instructions { #additional-instructions }

1. In the analysis, click **Overview** and open **Generate scenarios**.
2. Pick the scope: every user story, or only the ones you select.
3. Type one focus into **Additional instructions**, for example _add coverage for checkout with an expired card_. To cover a requirement, paste the text of the user story with its acceptance criteria.
4. Leave **Keep existing scenarios** on. The generator then evolves the current scenarios, and they keep their steps and run history unless your instructions name them. Turned off, it replaces all scenarios in the scope, after you confirm.
5. Click **Generate scenarios**.

**Result:** the generator writes or improves scenarios with your focus. A hint under the field says that the instructions are saved for this analysis and sent with every generation. Click the clear icon in the field when the focus no longer applies.

**User flows** under **Variables & Knowledge** has its own **Additional instructions** field, for regenerating the user flows.

## A test's Description { #test-description }

1. On the board, click **+ New test**.
2. Fill in **Name** and **Description**. Leave the steps empty for an intent-driven test.
3. Click **Create**.

**Result:** the test appears on the board and the agent reads its name and description on every run.

Write the description with four labels in capitals. The full guide is [Write a good intent test](../concepts/intent-and-scripted-tests.md#write-a-good-intent-test).

Bad: _Click Login, type the user name, click Cart, click Checkout, check it works._

Good:

```text
GOAL: A signed-in customer buys one in-stock product and pays by card.
PASSES WHEN:
- A confirmation page with an order number is shown.
- The order appears once in My orders with status "Paid".
MUST NOT:
- The order is placed as a guest.
DATA: Sign in with ${TESTING_USERNAME} and ${TESTING_PASSWORD}.
```

The bad example is a click list that breaks on the next UI change, and "it works" proves nothing. The good one names a goal, facts the agent can check, a route that counts as failure and the data to use.

## Do not type passwords { #no-passwords }

Never type a password, token or card number into any of the three fields. The text can be copied into the generated tests, and the tests are stored in your project's repository.

Add the value as a variable under **More** › **Settings** › **Environment Variables** and write its name instead, for example `${TESTING_PASSWORD}`. The agent receives the name, not the stored value. See [Add a test account](../first-green-test/test-behind-a-login.md#add-a-test-account) and [Variables](../concepts/intent-and-scripted-tests.md#variables).

## Rules that hold in every field { #rules }

- **Be specific.** Name the flow and its end, not "test the search".
- **Set boundaries.** Say what to leave out, for example _do not test the login again_.
- **State what is already true,** for example _the user is signed in_.
- **Use the words on the screen.** Name a button by its visible label, not by a selector or an ID.
- **Do not contradict yourself.** "Test the login but do not sign in" cannot be followed.
- **One focus at a time.** Several focused generations give better tests than one instruction that asks for everything.

## Related topics

- [Intent-driven and Scripted Tests](../concepts/intent-and-scripted-tests.md)
- [Project context](project-context.md)
- [Test an app behind a login](../first-green-test/test-behind-a-login.md)
- [Analysis process](../concepts/analysis-process.md)
- [Run tests and test plans](run-tests.md)
