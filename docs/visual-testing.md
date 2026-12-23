---
title: Visual testing with your own tests
description: "Add Wopee.io visual checks to existing Playwright, Cypress, WebdriverIO or Robot Framework tests: projects, API keys, baselines, branches and the GraphQL API."
type: How-to
updated: 23 December 2026
---

# Visual testing with your own tests

--8<-- "repo-setup-callout.md"

Keep your tests in your framework and add visual checks to them. At the points you choose, your test sends a screenshot to Wopee.io. Wopee.io compares it with the approved baseline, and you approve or reject every difference in [Commander](https://cmd.wopee.io/login){: target="\_blank"}.

| Framework | Package | Guide |
| --- | --- | --- |
| Playwright | `@wopee-io/wopee.pw` (npm) | [Playwright](playwright-visual-testing.md) |
| Cypress | `@wopee-io/wopee.cy` (npm) | [Cypress](cypress/01-getting-started.md) |
| WebdriverIO | `@wopee-io/wopee.wdio` (npm) | [WebdriverIO](webdriverio-visual-testing.md) |
| Robot Framework | `wopee_rf` (PyPI) | [Robot Framework](robot-framework/01-getting-started.md) |
| Anything else | GraphQL API | [Any other framework](graphql-api.md) |

Every guide uses the same example: log in to [Sauce Demo](https://www.saucedemo.com){: target="\_blank"}, track the **Login page** and the **Products** page, approve both, then run again as `visual_user` to see a real visual difference.

## Watch it done

<div class="yt-facade"><a href="https://youtu.be/jLA-rA1AHd0" data-yt="jLA-rA1AHd0" data-title="It passed, but it looks broken: visual checks"><img src="https://i.ytimg.com/vi/jLA-rA1AHd0/hqdefault.jpg" alt="" width="480" height="360" loading="lazy"><span class="yt-facade__play">Play: visual checks, 2:08</span></a></div>

A test passes although the page looks broken. A visual check catches the difference. 2:08.
{ .wo-video-caption }

## How it works

Results are organised in three levels:

- **Suite**: one run of your tests. It appears as one entry in **Runs**.
- **Scenario**: usually one test. It groups the screenshots of that test.
- **Step**: one tracked screenshot, compared with its baseline.

A **baseline** is the approved screenshot of a step. It is identified by `<scenario name>-<step name>` together with the **branch** (default `master`) and the optional labels for OS, browser, viewport, device and custom tags. Keep scenario and step names stable between runs: renaming either one starts a new baseline.

A suite is reused when a suite with the same name already exists on the same branch, so the next run adds to the old entry in **Runs**. Put a timestamp or a CI build number into the suite name to get one entry per run.

Each tracked step returns a status:

| Status | Meaning |
| --- | --- |
| `new` | There is no baseline yet. Approve the screenshot to make it the baseline. |
| `ok` | The screenshot matches the baseline. |
| `unresolved` | The screenshot differs from the baseline. Approve it as the new baseline or reject it as a bug. |
| `autoApproved` | Approved automatically, for example when a matching baseline exists on another branch and auto-approve is on. |

After your review, Commander shows the step as **Approved** or **Failed** (rejected).

!!! note "A visual difference never fails your test"

    The test passes even when a step is `unresolved`. You review differences in Commander. To fail the test as well, check the status the track call returns (each guide shows how) or use the framework's soft-assert switch where there is one.

## 1. Create a project

1. In Commander, click **NEW PROJECT** and paste the **App URL**.
2. Open **Advanced settings** and choose the **Test framework**: Playwright, Cypress, Robot Framework or WebdriverIO. You cannot change it after the project is created.
3. Switch off **Explore the app and generate tests**. You bring your own tests, so the AI exploration is not needed. Automatic test generation is available for Playwright only; for the other frameworks the switch is already off.
4. Click **Create project**.

![Test framework picker in the New project dialog](img/visual-testing/new-project-framework.webp){ width="440" height="520" }

![New project with Cypress selected and test generation off](img/visual-testing/new-project.webp){ width="440" height="470" loading="lazy" }

## 2. Get the API key

1. In the project, open **More** › **Settings** › **API Keys**. The section shows `WOPEE_API_URL` and `WOPEE_PROJECT_UUID`.
2. Enter a name and click **Generate a new key**. The dialog shows `WOPEE_API_KEY` **only once**: copy it right away. If you lose it, generate a new one and delete the old one under **Existing keys**.

![API Keys in project settings](img/visual-testing/api-keys.webp){ width="600" height="433" loading="lazy" }

![The new key is shown once](img/visual-testing/api-key-generated.webp){ width="420" height="186" loading="lazy" }

Put the three values into a `.env` file in your test project:

```shell
WOPEE_API_URL=https://api.wopee.io
WOPEE_PROJECT_UUID=your-project-uuid
WOPEE_API_KEY=your-api-key
```

`https://api.wopee.io` is the API of the cloud at `cmd.wopee.io`. Self-hosted instances show their own URL in **API Keys**. Add `.env` to `.gitignore` and never commit the key. In CI, set the same variables as secrets.

## 3. Review in Runs

Open the project and go to **Runs**. Select the run on the left, then a step of the scenario. The **Comparison view** shows the current screenshot; when a baseline exists, the baseline is shown next to it.

![Comparison view with a new step](img/visual-testing/runs-comparison.webp){ width="1600" height="775" loading="lazy" }

- **Approve** makes the screenshot the baseline of the step.
- **Reject** (the red button next to it) marks the screenshot as a bug. The baseline stays as it was.
- To decide many steps at once, select them in the scenario list and approve or reject them together.
- The difference overlay highlights the changed pixels. The line under the image shows the difference in percent, the tolerance, the resolution, the branch and the baseline branch.

On the next run, matching steps are `ok` and changed steps are `unresolved`:

![Unresolved step: current screenshot with the difference overlay next to the baseline](img/visual-testing/runs-diff.webp){ width="1600" height="775" loading="lazy" }

## Baselines and branches

- Set the branch of a run with `WOPEE_BRANCH_NAME` (or the `branchName` option of the plugin). The SDKs default to `master`.
- Approved baselines are listed under **More** › **Baselines**. There you can delete baselines and merge the baselines of one branch into another (**Merge Branches**), for example after a feature branch is merged.
- **Add Baseline** in **More** › **Baselines** defaults to the branch `main`, while the SDKs default to `master`. Use the same branch name in both places, or a baseline you add by hand is never compared with your runs.

## Check a screenshot in the Assistant { #check-in-the-assistant }

_Also called: visual check in the chat, compare an attached image._

You can compare a screenshot with its baseline without writing a test. You need to be a project admin.

1. In the project, open the **Assistant** and attach the screenshot, or paste it into the message. One message takes up to 5 files.
2. Ask for a visual check and say what the screenshot shows, for example:

    ```text
    Run a visual check on this screenshot. Scenario: Cart. Step: Cart page.
    ```

3. The Assistant answers with the status of each screenshot, the difference in percent and a link to the step in **Runs**.
4. The first check of a step is `new`. Open the link and [approve the screenshot](#3-review-in-runs) to make it the baseline. The Assistant cannot approve or reject for you.

Every message that asks for a check opens its own entry in **Runs**, named `Chat check` with the date and time in UTC.

- **Use the same names every time.** The scenario and the step decide which baseline is used. Without names in your message, the Assistant takes them from an earlier check in the chat or from your description.
- **Send PNG.** JPEG and WebP images are converted to PNG first. Their compression changes pixels, so they are often `unresolved` against a PNG baseline although the page looks the same.
- **Keep the size the same.** Take the screenshot in the same browser window size as the baseline. Another size shows up as a difference.
- **To compare with a baseline of your tests,** give its name as listed under **More** › **Baselines**, its branch when it is not `master`, and any labels it has for OS, browser, viewport or device. When one of them does not match, the check returns `new`. A baseline with custom tags cannot be used here.

This works in the Assistant in Commander, not in Slack or Microsoft Teams. To check screenshots from your coding agent, use the [Wopee.io MCP server](guides/wopee-mcp/tools-reference.md).

## Wait for fonts and images before tracking

A screenshot taken while web fonts or images are still loading shows up as a difference on the next run, or worse, becomes a baseline with missing text and pictures. Wait until the page is complete before each track call:

```javascript
// Runs in the page. Forces every web font to load and every image to decode.
await Promise.all([
  ...[...document.fonts].map((font) => font.load()),
  ...[...document.images].map((img) => img.decode().catch(() => {})),
]);
```

`document.fonts.status` and `document.fonts.ready` are not enough: they can report `loaded` while font faces the page uses are still `unloaded`. The Cypress plugin runs this wait inside `cy.wopeeTrack()` from 4.13.4, see [Cypress › Wait for fonts and images](cypress/03-install-plugin.md#wait-for-fonts-and-images). In the other frameworks, wait for the content you want to capture (for example the product list) before tracking.

## Any other framework (GraphQL API)

All SDKs talk to the same GraphQL API, so you can send screenshots from any language or tool, for example Selenium, TestCafe, Appium or Puppeteer. Your test starts a suite and a scenario, sends each screenshot as a step, and stops the scenario and the suite at the end. Authenticate with the API key in the `x-api-key` header.

[Any other framework: the GraphQL API](graphql-api.md) is the full reference: every mutation with its fields, a `curl` walk-through, a Python example, retries and tolerance.
