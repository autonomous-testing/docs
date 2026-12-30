---
title: "Troubleshooting: find your symptom"
description: "Find the Wopee.io message or symptom you see and its fix: first analysis, runs, traces and logs, the GitHub repository, app access, MCP, SDKs, limits."
type: Reference
updated: 30 December 2026
---

# Troubleshooting: find your symptom

Find what you see in the left column, then follow the link. Messages are quoted as they appear on screen, so you can search this page for the words you see. This page only routes: the cause and the fix are on the linked page.

!!! info "For product owners and CTOs"

    Most first-day problems are one of three: the agent cannot reach the app, the agent cannot sign in, or the plan's steps ran out. The first three tables and the last one cover them.

## Creating a project and first analysis { #project-and-first-analysis }

_Also called: new project, sign-up, first crawl, exploration failed, analysis failed._

| What you see | Where it is explained |
| --- | --- |
| _"Enter a full URL, for example https://example.com"_ | [Enter a full URL](commander.md#enter-a-full-url) |
| _"The app returned an error or is not reachable."_ | [The app returned an error or is not reachable.](commander.md#app-not-reachable) |
| _"This address is on a private network, so Wopee can't check it from the cloud."_ | [This address is on a private network](commander.md#private-network) |
| _"The URL couldn't be checked right now."_ | [The URL couldn't be checked right now.](commander.md#url-check-failed) |
| _"Your session expired. Sign in again to continue."_ | [Your session expired](commander.md#session-expired) |
| A full page _"We couldn't check your app's URL"_ after sign-up | [We couldn't check your app's URL](commander.md#couldnt-check-url) |
| _"Project limit reached"_, a lock icon on a project, or _"Try demo projects for free"_ | [Project limit reached](commander.md#project-limit-reached) |
| _"The project was created, but exploring could not start. You can start it from the project."_ | [Exploring could not start](commander.md#exploring-could-not-start) |
| _"We could not create the project. Try again."_ | [We could not create the project](commander.md#could-not-create-project) |
| _"Waiting for a live browser session…"_ in the **Live** tab | [Waiting for a live browser session…](commander.md#waiting-for-live-browser) |
| _"Agent needs your input"_, or a browser tab title that starts with _"(Waiting for you)"_ | [Agent needs your input](commander.md#agent-needs-your-input) |
| _"Handoff timed out after 60 minutes with no user response."_ in the logs | [Agent needs your input](commander.md#agent-needs-your-input) |
| A red _"Crawling failed"_ box | [Crawling failed](commander.md#crawling-failed) |
| _"The crawl ran out of time."_ | [The crawl ran out of time.](commander.md#crawl-ran-out-of-time) |
| _"The crawl never started."_ | [The crawl never started.](commander.md#crawl-never-started) |
| _"The run was cancelled."_ | [The run was cancelled.](commander.md#run-cancelled) |
| _"Starting URL unreachable."_ | [Starting URL unreachable.](commander.md#starting-url-unreachable) |
| _"Starting URL is not valid."_ | [Starting URL is not valid.](commander.md#starting-url-not-valid) |
| _"Login failed."_ | [Login failed.](commander.md#login-failed) |
| _"The agent could not finish exploring."_ | [The agent could not finish exploring.](commander.md#agent-could-not-finish) |
| _"The agent reported a problem."_ | [The agent reported a problem.](commander.md#agent-reported-a-problem) |
| _"The agent needed your help and nobody answered."_ | [The agent needed your help and nobody answered.](commander.md#crawling-stopped-no-answer) |
| _"The agent stopped unexpectedly."_ | [The crawl stopped before it could report.](commander.md#crawl-stopped-before-report) |
| _"The crawl stopped before it could report."_ | [The crawl stopped before it could report.](commander.md#crawl-stopped-before-report) |
| _"Crawling stopped"_ | [Crawling stopped](commander.md#crawling-stopped) |
| _"Image processing blocked due to content policy violation"_ in the logs | [Content policy](commander.md#content-policy) |
| The first board is mostly red, or only 4 tests ran | [Why the first board is red](../first-green-test/read-your-first-results.md#why-the-first-board-is-red) |
| Tests of a demo app are red | [Why demo tests go red](../get-started/demo-apps.md#why-demo-tests-go-red) |
| Every test stops at the sign-in page | [Test an app behind a login](../first-green-test/test-behind-a-login.md#add-a-test-account) |
| You signed in with **Take control**, and the tests still fail at the login | [Take control is not saved for later runs](../first-green-test/test-behind-a-login.md#take-control-is-not-saved) |
| The test typed `${TESTING_USERNAME}` into the field | [The test typed ${TESTING_USERNAME}](../first-green-test/test-behind-a-login.md#placeholder-typed-literally) |
| The app signs in with Google, SSO, MFA or a one-time code | [Google sign-in, SSO and MFA](../first-green-test/test-behind-a-login.md#sso-mfa) |

## Runs and test plans { #runs-and-test-plans }

_Also called: test failed, red test, queue, order, test plan did not run, amber dot._

| What you see | Where it is explained |
| --- | --- |
| A red test, and you do not know whether it is a bug | [Three kinds of red](../first-green-test/read-your-first-results.md#three-kinds-of-red) and [Bug or test problem?](../guides/debug-a-run.md#triage) |
| The app shows a message that is intended, and the test fails on it | [Mark a tolerated message as not a failure](../guides/debug-a-run.md#not-a-failure) |
| A steady amber dot, _"Test incomplete"_ | [Incomplete and the amber ring](../first-green-test/read-your-first-results.md#incomplete-and-amber) |
| A green dot with an amber ring, _"Test passed · verdict gate disagreed"_ | [Incomplete and the amber ring](../first-green-test/read-your-first-results.md#incomplete-and-amber) |
| A red dot, _"Execution stopped"_ | [No result](../first-green-test/read-your-first-results.md#no-result) |
| A green test that only checked the login page | [Green tests on the login page](../first-green-test/read-your-first-results.md#green-on-the-login-page) |
| _"This test needs AI, so it cannot run in Strict"_, or a test shows **Not run** after a run | [Which tests can run in Strict](../concepts/run-modes.md#strict-ready) |
| A scripted test fails since the app was changed on purpose | [Repair a test after your app has changed](../concepts/run-modes.md#repair) |
| A passing run turned an intent test into a scripted test | [Ways to start a run](../guides/run-tests.md#ways-to-start) |
| Running several tests in the legacy view asks you to upgrade | [Ways to start a run](../guides/run-tests.md#ways-to-start) |
| A test plan runs its tests in the wrong order | [Order and queue](../guides/run-tests.md#order-and-queue) |
| Two tests pass alone and fail together in a plan | [Tests that depend on each other](../guides/run-tests.md#dependent-tests) |
| _"This test plan has no test cases"_ or _"None of this test plan's test cases are available any more"_ | [Limits](../guides/run-tests.md#limits) |
| You stopped a test, and it finished anyway | [Stop runs](../guides/run-tests.md#stop-runs) |
| No e-mail came when a scheduled plan failed | [Daily runs](../guides/run-tests.md#daily-runs) and [Notifications](../first-green-test/after-your-first-analysis.md#notifications) |
| Tests ran at the same time although the project is **Sequential** | [Tests ran at the same time](../guides/agent-skills.md#tests-ran-at-the-same-time-although-the-project-is-sequential) |
| The queue stopped although no test failed | [The queue stopped](../guides/agent-skills.md#the-queue-stopped-although-no-test-failed) |
| The queue is stuck on one test | [The queue is stuck on one test](../guides/agent-skills.md#the-queue-is-stuck-on-one-test) |
| Parallel runs fail randomly | [Parallel runs fail randomly](../guides/agent-skills.md#parallel-runs-fail-randomly) |
| A test created real records on a live app | [If a test created records](../first-green-test/test-a-live-app-safely.md#created-records) |

## Project context and skills { #context-and-skills }

_Also called: rule ignored, context not used, skill not loaded, settings greyed out._

| What you see | Where it is explained |
| --- | --- |
| The project context is not applied, or headings show `\#` | [The context is not applied](../guides/project-context.md#the-context-is-not-applied) |
| The agent does not follow a rule from the project context | [A rule is not followed](../guides/project-context.md#a-rule-is-not-followed) |
| The **Skills** tab is missing | [The Skills tab is missing](../guides/agent-skills.md#the-skills-tab-is-missing) |
| The controls on the **Skills** tab are greyed out | [The controls are greyed out](../guides/agent-skills.md#the-controls-are-greyed-out) |
| **Save** is disabled in Project Settings | [Save is disabled](../guides/agent-skills.md#save-is-disabled) |
| `Skills: OFF`, or the agent does not use your skill | [The agent does not use my skill](../guides/agent-skills.md#the-agent-does-not-use-my-skill) |
| Your hand edit of a skill was overwritten | [My hand edit was overwritten](../guides/agent-skills.md#my-hand-edit-was-overwritten) |
| `Skills update skipped` or `Skills update failed` in the logs | [Auto-update does not commit anything](../guides/agent-skills.md#auto-update-does-not-commit-anything) |
| Results got worse after a skill change | [Results got worse after a skill change](../guides/agent-skills.md#results-got-worse-after-a-skill-change) |

## Traces, logs and reports { #traces-logs-reports }

_Also called: no log, no trace, step numbers don't match, Trace Viewer._

| What you see | Where it is explained |
| --- | --- |
| The report shows 8 steps and the **Steps** list shows 30 | [Why the report and the steps count differently](../guides/debug-a-run.md#two-numberings) |
| A ⚠️ or ⏭️ mark on a step in the report | [Why the report and the steps count differently](../guides/debug-a-run.md#two-numberings) |
| **Logs** is greyed out | [The full log](../guides/debug-a-run.md#full-log) |
| _"Logs are not ready yet. The run may still be in progress."_ | [The full log](../guides/debug-a-run.md#full-log) |
| _"These logs are not available from GitHub."_ | [The full log](../guides/debug-a-run.md#full-log) |
| **Copy** reads **Copy (truncated)** | [The full log](../guides/debug-a-run.md#full-log) |
| _"Trace is still uploading"_ | [The trace](../guides/debug-a-run.md#trace) |
| _"Trace expired. Traces are kept for 3 days"_ | [The trace](../guides/debug-a-run.md#trace) |
| _"No trace was stored for this run"_ | [The trace](../guides/debug-a-run.md#trace) |
| The report has a **Verdict Integrity** section that flags the run | [When a run is flagged or Incomplete](../concepts/verdict-integrity.md#when-a-run-is-flagged-or-incomplete) |
| The report has a **Test environment (not the application)** section | [Test-environment problems are listed apart](../concepts/verdict-integrity.md#test-environment-problems-are-listed-apart) |
| There is no **Create GitHub issue** on a failed run | [The run panel](../guides/debug-a-run.md#the-run-panel) |

## The project repository on GitHub { #project-repository }

_Also called: repo, GitHub invitation, GitHub team, access denied, Repository not found, cannot push._

| What you see | Where it is explained |
| --- | --- |
| GitHub shows a 404 page for the project repository, or `git clone` says `Repository not found` | [The repository shows 404](../ai-agent.md#repository-404) |
| No GitHub invitation arrived for a new project | [Get access to the project repository](../ai-agent.md#repository-access) |
| **GitHub Invite** opens GitHub, and there is nothing to accept | [Get access to the project repository](../ai-agent.md#repository-access) |
| **Connect GitHub Account**, **Repository access pending** or **No repository access** after **More** › **Repo** | [Check your access](../ai-agent.md#check-repository-access) |
| **No GitHub linked**, **Not on team** or **Sync failed** in **Users** | [Check your access](../ai-agent.md#check-repository-access) |

## Reaching your app (localhost, firewalls) { #reaching-your-app }

_Also called: localhost, private network, VPN, tunnel, deployment protection, CAPTCHA, basic auth._

| What you see | Where it is explained |
| --- | --- |
| You are not sure the agent can open your app | [Check from outside your network](../guides/test-localhost.md#check-from-outside) |
| A warning under the URL field in **NEW PROJECT** | [What Commander's URL check means](../guides/test-localhost.md#url-check) |
| The warning shows, but your app is up | [Create anyway](../guides/test-localhost.md#create-anyway) |
| The app runs on `localhost` | [Localhost](../guides/test-localhost.md#localhost) |
| The app has a name that only resolves inside your network | [Internal DNS](../guides/test-localhost.md#internal-dns) |
| The app is on a non-standard port or behind an IP allowlist | [Non-standard port or IP allowlist](../guides/test-localhost.md#port-or-ip-allowlist) |
| **Starting URL unreachable.** with `net::ERR_CONNECTION_REFUSED` or `net::ERR_NAME_NOT_RESOLVED` | [Troubleshooting](../guides/test-localhost.md#troubleshooting) |
| **Starting URL unreachable.** with `net::ERR_CERT_AUTHORITY_INVALID` | [Internal DNS](../guides/test-localhost.md#internal-dns) |
| A Vercel or Netlify login or password page | [Vercel and Netlify deployment protection](../guides/test-localhost.md#vercel-netlify-protection) |
| _"Verify you are human"_, a Cloudflare check or a CAPTCHA | [Cloudflare, bot checks and CAPTCHA](../guides/test-localhost.md#cloudflare-captcha) |
| The browser asks for a username and password before any page | [Basic auth](../guides/test-localhost.md#basic-auth) |
| JSON, an API description or a 404 instead of the app | [An API host instead of the app](../guides/test-localhost.md#api-host) |
| An app store, marketplace or download page instead of the app | [A store or download page instead of the app](../guides/test-localhost.md#store-page) |
| `Blocked request. This host (…) is not allowed.` or `Invalid Host header` | [Allow the tunnel host in your dev server](../guides/expose-local-app.md#allow-the-tunnel-host-in-your-dev-server) |
| Cloudflare _"502: Bad gateway"_, or host not found right after the tunnel started | [Expose a local app: Troubleshooting](../guides/expose-local-app.md#troubleshooting) |
| _"You are about to visit…"_ with a **Visit Site** button, or `ERR_NGROK_3200` | [Expose a local app: Troubleshooting](../guides/expose-local-app.md#troubleshooting) |
| The page loads, but lists and data stay empty | [Expose a local app: Troubleshooting](../guides/expose-local-app.md#troubleshooting) |
| The tunnel address changed | [When the URL changes, update the project](../guides/expose-local-app.md#when-the-url-changes-update-the-project) |
| The app must stay behind a VPN or a firewall | [Enterprise Connectivity](../security/enterprise-connectivity.md) |

## MCP and coding agents { #mcp-and-coding-agents }

_Also called: MCP server, Claude Code, Cursor, Copilot, Codex, ChatGPT, not connected, AUTH_ERROR, Not Authorised._

| What you see | Where it is explained |
| --- | --- |
| The server does not show up after you added it | [Not visible until restart](../guides/wopee-mcp/troubleshooting.md#not-visible-until-restart) |
| The server works from the terminal but not from a GUI app | [GUI apps do not see your shell environment](../guides/wopee-mcp/troubleshooting.md#gui-apps-do-not-see-your-shell-environment) |
| The server is listed as **Disabled**, or the project config is ignored | [Project servers start disabled or need trust](../guides/wopee-mcp/troubleshooting.md#project-servers-start-disabled-or-need-trust) |
| `Wopee.io is not connected: no WOPEE_API_KEY ...`, or in older versions `[AUTH_ERROR] WOPEE_API_KEY or WOPEE_AUTH_TOKEN must be set` | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) |
| `Wopee.io is not connected: no WOPEE_PROJECT_UUID ...` or `WOPEE_PROJECT_UUID is not set` | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) |
| `[AUTH_ERROR] Not Authorised!`, or in older versions `[GRAPHQL_ERROR] Not Authorised!` | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) |
| `[NETWORK_ERROR]` or timeouts | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) |
| `unable to get local issuer certificate` or `self-signed certificate` | [Corporate proxy with TLS inspection](../guides/wopee-mcp/troubleshooting.md#corporate-proxy-with-tls-inspection) |
| `npx: command not found` or `spawn npx ENOENT` | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) |
| `[HTTP_ERROR] HTTP 503: ...` | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) |
| `[RATE_LIMITED]` | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) |
| `Failed to create GitHub issue. Make sure the project has a GitHub repository linked.` | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) |
| No **API Keys** in **More** › **Settings** | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) and [Find your API key and project UUID](../guides/api-keys.md) |
| The agent reports a started run but no verdict | [Error messages](../guides/wopee-mcp/troubleshooting.md#error-messages) |
| `[USAGE_LIMIT_EXCEEDED]` or `Usage limit reached` | [Usage limit right after the first analysis](../guides/wopee-mcp/troubleshooting.md#usage-limit-right-after-the-first-analysis) |
| Sign-in from Claude or ChatGPT starts over, or shows _"invalid_client"_ | [Claude and ChatGPT](../guides/wopee-mcp/troubleshooting.md#claude-and-chatgpt) |
| The chat reads results but does not offer to run tests | [Claude and ChatGPT](../guides/wopee-mcp/troubleshooting.md#claude-and-chatgpt) |
| The run fails to load an app on `localhost` | [`localhost` URLs do not work](../guides/wopee-mcp/troubleshooting.md#localhost-urls-do-not-work) |

## Visual testing SDKs { #visual-testing-sdks }

_Also called: Playwright, Cypress, WebdriverIO, Robot Framework, plugin error, baseline stays new._

| What you see | Where it is explained |
| --- | --- |
| Playwright: `There is no Scenario started, and no scenarioName provided` | [Playwright troubleshooting](../playwright-visual-testing.md#troubleshooting) |
| Playwright: `Wopee is not configured` | [Playwright troubleshooting](../playwright-visual-testing.md#troubleshooting) |
| Cypress: `Class extends value undefined is not a constructor or null` | [Cypress troubleshooting](../cypress/01-getting-started.md#troubleshooting) |
| Cypress: `Cypress.env() was removed in Cypress version 16.0.0` | [Cypress troubleshooting](../cypress/01-getting-started.md#troubleshooting) |
| Cypress: `cy.wopeeTrack is not a function` or `There is no Suite and no Scenario started` | [Cypress troubleshooting](../cypress/01-getting-started.md#troubleshooting) |
| Cypress: `[wopee.cy] Fonts or images still loading after 5000 ms` | [Cypress troubleshooting](../cypress/01-getting-started.md#troubleshooting) |
| WebdriverIO: `Failed to initialise service @wopee-io/wopee.wdio` | [WebdriverIO troubleshooting](../webdriverio-visual-testing.md#troubleshooting) |
| WebdriverIO: `browser.trackScreen is not a function` | [WebdriverIO troubleshooting](../webdriverio-visual-testing.md#troubleshooting) |
| WebdriverIO: `ZodError ... Expected object, received null` | [WebdriverIO troubleshooting](../webdriverio-visual-testing.md#troubleshooting) |
| Robot Framework: `No module named 'wopee_sdk'` or `No module named 'Browser'` | [Robot Framework troubleshooting](../robot-framework/02-manual-setup.md#troubleshooting) |
| Robot Framework: the test passes and nothing appears in Commander | [Robot Framework troubleshooting](../robot-framework/02-manual-setup.md#troubleshooting) |
| Robot Framework: `API key and project UUID are required` | [Robot Framework troubleshooting](../robot-framework/02-manual-setup.md#troubleshooting) |
| Robot Framework: `There is no Suite started` or `There is no Scenario started` | [Robot Framework troubleshooting](../robot-framework/02-manual-setup.md#troubleshooting) |
| `must be an absolute URL including the scheme` | [Playwright](../playwright-visual-testing.md#troubleshooting) or [WebdriverIO](../webdriverio-visual-testing.md#troubleshooting) troubleshooting |
| Robot Framework: `Not Authorised!` or `You are not authorized to get this resource.` | [Robot Framework troubleshooting](../robot-framework/02-manual-setup.md#troubleshooting) |
| All runs end up in one entry in **Runs** | [How visual testing works](../visual-testing.md#how-it-works) |
| A step stays `new` on the second run | The troubleshooting table of your framework: [Playwright](../playwright-visual-testing.md#troubleshooting), [Cypress](../cypress/01-getting-started.md#troubleshooting), [Robot Framework](../robot-framework/02-manual-setup.md#troubleshooting) |
| A step is `unresolved` on every run without a visible change | [Wait for fonts and images before tracking](../visual-testing.md#wait-for-fonts-and-images-before-tracking) |
| A baseline you added by hand is never compared with your runs | [Baselines and branches](../visual-testing.md#baselines-and-branches) |

## Limits { #limits }

_Also called: step limit, usage limit, rate limit, project limit, trial ending._

| What you see | Where it is explained |
| --- | --- |
| _"Step limit reached: 47/50 steps used"_ | [Step limit reached](commander.md#step-limit-reached) and [The 5-hour window](../get-started/plans-and-limits.md#five-hour-window) |
| `[USAGE_LIMIT_EXCEEDED]` in your coding agent | [Usage limit right after the first analysis](../guides/wopee-mcp/troubleshooting.md#usage-limit-right-after-the-first-analysis) |
| _"Dispatch rate limit exceeded, please wait N seconds before dispatching again"_ | [Limits](../guides/run-tests.md#limits) |
| _"Project limit reached"_ or a lock icon on a project | [Two open projects](../get-started/plans-and-limits.md#two-projects) |
| The second analysis used your steps | [Only the first analysis is free](../get-started/plans-and-limits.md#first-analysis-is-free) |
| An e-mail says your trial is ending | [The free plan never expires](../get-started/plans-and-limits.md#free-plan) |
| You want every number in one place | [Supported environments and limits](../reference/environments-and-limits.md) |

## Still stuck?

Write to [help@wopee.io](mailto:help@wopee.io) with the message you see, the project name and the time, or ask in the [Community Q&A](https://github.com/orgs/Wopee-io/discussions/categories/q-a).

## Related topics

- [Troubleshooting Commander](commander.md)
- [Troubleshooting the Wopee.io MCP server](../guides/wopee-mcp/troubleshooting.md)
- [Read a run and debug a failure](../guides/debug-a-run.md)
- [Can the agent reach your app?](../guides/test-localhost.md)
- [Expose a local app](../guides/expose-local-app.md)
- [Plans and limits](../get-started/plans-and-limits.md)
- [Glossary](../glossary.md)
