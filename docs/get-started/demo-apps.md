---
title: Demo apps
description: "What the E-shop, Website and Banking demos in Wopee.io are for, why some demo tests go red (planted bugs, frozen data), and how to move on to your own app."
type: How-to
updated: 30 November 2026
---

# Demo apps

The **NEW PROJECT** dialog offers three demo apps under **Demo app**: **E-shop demo**, **Website demo** and **Banking demo**. Each comes with its URL, test instructions and, where it needs one, a test account already filled in. They let you watch the agent explore, write tests and run them before you point it at your own app.

!!! info "For product owners and CTOs"

    A demo shows how Wopee.io works, not how well your app works. Some demo tests are meant to fail. Judge the product on your own app: one analysis of a staging URL with a test account tells you more than any demo.

## The three demos { #the-demos }

| Demo             | App                                                                                | Test account                                                                     | What to expect                                                                            |
| ---------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **E-shop demo**  | [SauceDemo](https://www.saucedemo.com){: target="\_blank"}, a public practice shop | Filled in for you as `TESTING_USERNAME` and `TESTING_PASSWORD` (`standard_user`) | Sign in, add to cart, check out. Mostly green; a red is usually a test problem            |
| **Website demo** | [Dronjo](https://dronjo.wopee.io){: target="\_blank"}, Wopee.io's own demo site    | Filled in for you (`demo@tesena.com`)                                            | Sign in and reach the home page. **It has bugs planted on purpose**, so some tests go red |
| **Banking demo** | The public demo of an internet bank                                                | None needed: the PIN is pre-filled on the page                                   | Sign in and look around. **Its data is frozen in 2019–2021**, so tests about dates go red |

The demo's test account is stored as project variables, the same way you add one for your own app. See [Test an app behind a login](../first-green-test/test-behind-a-login.md#add-a-test-account).

## Why demo tests go red { #why-demo-tests-go-red }

_Also called: demo failed, demo is broken, all demo tests red, Banking demo red, is Wopee.io broken._

Open the red test and read its report, as for any test: [Three kinds of red](../first-green-test/read-your-first-results.md#three-kinds-of-red). On the demos, the reason is usually one of these.

### Website demo: planted bugs { #planted-bugs }

Dronjo hides bugs on purpose, so you can see the agent find them without being told where to look. Two of them:

- **Placeholder text.** The home page shows "Lorem ipsum…" copy instead of real text.
- **The password in the address bar.** The sign-in form sends the e-mail and password in the page address, so after signing in they are visible in the URL.

A red test that names one of these is a **real bug**, found the way it would be in your app. That is the result you want.

### Banking demo: frozen data { #frozen-data }

The Banking demo shows the same seed data to every visitor: transactions from 2019, payment instructions from 2020, cards valid until 2020 or 2021. A test that checks this data against today's date fails, for example "the last 40 days list only recent payments" or "an expired card is not shown as Active".

This is a **test problem**, not a bug in the demo and not in your app. To stop the generator from writing such checks, add a line to the **By design (not a bug)** section of the [project context](../guides/project-context.md#optional-sections), for example: _"This is a static demo. Dates, card validity and statuses are frozen seed data and are not defects. Do not check them against today's date."_ Then fix or delete the date checks in the red tests and re-run them. Tests from a later analysis follow the line too, but a new analysis uses your steps.

### E-shop demo: a check the shop never promised { #eshop }

SauceDemo works with the `standard_user` account, so a red test there is most often a **test problem**: the test expects something the shop does not do, such as a search box or an image that loads later. Fix or delete the test; see [A test problem](../first-green-test/read-your-first-results.md#test-problem).

SauceDemo also offers accounts with planted bugs, such as `problem_user`, where every product shows the same picture. To see the agent catch them, change `TESTING_USERNAME` to that account under **More** › **Settings** › **Environment Variables** and re-run the tests.

## Demos and your free plan { #demos-and-the-free-plan }

_Also called: demo used my free analysis, demo took a project, project limit after the demo._

A demo is a full project, and the free plan treats it like one:

- **It uses your free first analysis.** Only the first analysis on your account is free. If it was the demo's, the first analysis of your own app counts against the 50 steps.
- **It takes one of your 2 open projects.** A demo project itself is never locked, but if you then create two projects of your own, the second one is locked.

Details: [Plans and limits](plans-and-limits.md). If you have not created a project yet and you have a staging URL, start with your own app.

## Move on to your own app { #your-own-app }

_Also called: test my own app, replace the demo, next step after the demo._

1. **Check the URL.** Open it in a private window on your phone's mobile data. If it opens without a VPN, a password page or a bot check, the agent can reach it. If not, see [Can the agent reach your app?](../guides/test-localhost.md)
2. **Make room if you need it.** With 2 projects already, delete the demo: **More** › **Settings** › **Danger Zone** › **Delete this project**.
3. **Prefer staging.** The agent clicks, fills forms and submits them for real. See [Test a live app safely](../first-green-test/test-a-live-app-safely.md).
4. **Create the project.** Click **NEW PROJECT**, choose **My app** and paste the URL. Under **Test instructions**, describe in one or two sentences the flow that matters most, for example _"Sign in, add a product to the cart and check the total."_ Do not type a password there.
5. **Give it a test account** if your app has a login: [Add a test account](../first-green-test/test-behind-a-login.md#add-a-test-account).

!!! tip "Set the account before or after the first exploration"

    The first analysis starts as soon as you create the project, before you can add a test account, so it may only see your sign-in page. That is usually fine: add the [test account](../first-green-test/test-behind-a-login.md#add-a-test-account) afterwards and re-run the tests it wrote. You can also open **Advanced settings** in the **NEW PROJECT** dialog, switch off **Explore the app and generate tests**, add the account and the [project context](../guides/project-context.md) first, then click **Create tests with AI** on the **Analysis** tab. On the free plan that exploration counts against your 50 steps: only the analysis the **NEW PROJECT** dialog starts is free.

## Related topics

- [Read your first results](../first-green-test/read-your-first-results.md)
- [Plans and limits](plans-and-limits.md)
- [Test an app behind a login](../first-green-test/test-behind-a-login.md)
- [Getting started](../ai-agent.md)
