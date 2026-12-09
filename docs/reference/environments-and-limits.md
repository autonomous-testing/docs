---
title: Supported environments and limits
description: "Wopee.io on one page: where the testing agent runs, browsers and device emulation, viewport 1280x720 by default, headed and headless runs, what your app must be, and every limit: steps per 5 hours, open projects, one start per 10 seconds, trace kept 3 days, skill and file sizes."
type: Reference
updated: 8 December 2026
---

# Supported environments and limits

One page of tables: where the testing agent runs, what it needs from your app, and every number the docs state, each with a link to the page that explains it.

!!! info "For product owners and CTOs"

    Wopee.io tests web apps from the cloud, so your app needs an address the cloud can open. The free plan gives 50 steps every 5 hours and 2 open projects. The rest of this page is detail for the people who set it up.

## Where the agent runs { #where-the-agent-runs }

_Also called: supported browsers, cloud runner, headless, headed, mobile, viewport, screen size._

| What | Value | Source |
| --- | --- | --- |
| Where tests run | In a browser on Wopee.io's cloud runners, not on your machine | [`localhost` URLs do not work](../guides/wopee-mcp/troubleshooting.md#localhost-urls-do-not-work) |
| Own infrastructure | A self-hosted runner inside your network (Enterprise) | [Enterprise Connectivity](../security/enterprise-connectivity.md) |
| Browser | Chosen per analysis with the built-in variable `WOPEE_BROWSER`. Commander offers **Chrome**, **Firefox** and **Safari** | [Variables & Knowledge](../concepts/analysis-process.md#workspace-knowledge) |
| Device emulation | Chosen per analysis with the built-in variable `WOPEE_DEVICE`: a device from a list, such as `iPhone 15`, `Galaxy S24`, `iPad Pro 11` or `Desktop Chrome` | [Variables & Knowledge](../concepts/analysis-process.md#workspace-knowledge) |
| Device and browser together | **Firefox** is not offered with a phone or a tablet. Where the runners do not have the Safari engine, **Safari** is not offered, and an iPhone or iPad runs in Chrome with the device's screen, touch and user agent emulated | The browser list and the hint under it in Commander |
| Viewport of agent runs | 1280x720 by default. A device set with `WOPEE_DEVICE` uses that device's screen, and a `VIEWPORT` project variable such as `1440x900` sets another size | [How a point is written](../guides/test-canvas-apps-and-games.md#how-a-point-is-written) |
| Viewport during a test | The agent can change it mid-test with **Resize viewport**, for example to `1024x768` | [Tools & Assertions](../concepts/tools-and-assertions.md) |
| Headed run | **Interactive run (headed)** on: a visible browser you can watch live and take over. It usually runs on Wopee.io's own runners, not in GitHub Actions, and always in Chrome, whatever `WOPEE_BROWSER` says. A device's screen, touch and user agent still apply | [Ways to start a run](../guides/run-tests.md#ways-to-start) |
| Headless run | **Interactive run (headed)** off | [Ways to start a run](../guides/run-tests.md#ways-to-start) |
| Each run's browser | Every run starts in a fresh browser. What you do in a live browser helps only that run | [Watch and steer the live agent](../concepts/analysis-process.md#workspace-live) |

## What your app must be { #what-your-app-must-be }

_Also called: requirements, supported apps, prerequisites, can Wopee.io test my app._

| Requirement | Detail | Source |
| --- | --- | --- |
| A web app with a full web address | The project URL starts with `http://` or `https://` (HTTPS recommended) | [Starting URL is not valid.](../troubleshooting/commander.md#starting-url-not-valid) |
| Reachable from the internet | `localhost`, private addresses and names that resolve only inside your network do not work from the cloud. Use a deployed URL, a tunnel, an IP allowlist or your own runner | [Can the agent reach your app?](../guides/test-localhost.md#check-from-outside) |
| No wall in front of the app | Deployment protection, bot checks, CAPTCHA and basic auth need a setting or test keys | [Vercel and Netlify](../guides/test-localhost.md#vercel-netlify-protection), [Cloudflare and CAPTCHA](../guides/test-localhost.md#cloudflare-captcha), [Basic auth](../guides/test-localhost.md#basic-auth) |
| The app itself, not an API host or a store page | The agent needs pages to open | [An API host](../guides/test-localhost.md#api-host), [A store page](../guides/test-localhost.md#store-page) |
| Sign-in with a user name and password | Works with `TESTING_USERNAME` and `TESTING_PASSWORD`. SSO buttons, MFA, one-time codes and CAPTCHA on the sign-in page do not work in unattended runs; a saved session or a test setup is needed | [Google sign-in, SSO and MFA](../first-green-test/test-behind-a-login.md#sso-mfa) |
| An app you own or may test | Test only apps you own or are authorised to test | [Test only apps you own](../guides/test-localhost.md#own-apps-only) |
| Canvas apps and games | Supported, with their own guide | [Test canvas apps and games](../guides/test-canvas-apps-and-games.md) |

## Plans: steps and projects { #plans }

_Also called: step limit, usage limit, project limit, free plan, pricing limits._

| Plan | Steps every 5 hours | Open projects |
| --- | --- | --- |
| Free | 50 | 2 |
| Starter | 150 | 10 |
| Basic | 500 | 100 |
| Premium | 1,000 | Unlimited |
| Enterprise | By agreement | Unlimited |

Source: [Paid plans](../get-started/plans-and-limits.md#paid-plans).

| Limit | Value | Source |
| --- | --- | --- |
| Window the steps count in | 5 hours, fixed, not rolling | [The 5-hour window](../get-started/plans-and-limits.md#five-hour-window) |
| A run is refused below | Steps left: Free 5, Starter 10, Basic 50, Premium 100 | [The free plan never expires](../get-started/plans-and-limits.md#free-plan) |
| Steps of a typical test run | 5 to 10 | [What a step is](../get-started/plans-and-limits.md#what-a-step-is) |
| Free analysis | The first one, once per account | [Only the first analysis is free](../get-started/plans-and-limits.md#first-analysis-is-free) |
| Demo projects | Not counted towards open projects, never locked | [Two open projects](../get-started/plans-and-limits.md#two-projects) |
| Free plan duration | No end date | [The free plan never expires](../get-started/plans-and-limits.md#free-plan) |

## Runs and analyses { #runs-and-analyses }

_Also called: rate limit, timeout, how long, how many tests, queue._

| Limit | Value | Source |
| --- | --- | --- |
| Starts per project | One every 10 seconds. Test plans and the scenarios run after a crawl are not held back | [Limits](../guides/run-tests.md#limits) |
| Tests run on their own after a crawl | Up to 4: up to 3 most likely to find a bug, plus one main flow. Always one by one | [What gets generated](../concepts/analysis-process.md#workspace-generation) |
| Scenario generation | Usually 20 to 35 seconds per user story | [What gets generated](../concepts/analysis-process.md#workspace-generation) |
| Agent waits for your input | Up to 60 minutes, then it stops the run | [Agent needs your input](../troubleshooting/commander.md#agent-needs-your-input) |
| Poll assert | Repeats until it passes, up to 4 minutes | [Assertion tools](../concepts/tools-and-assertions.md#assertion-tools) |
| Intent test that checked nothing | Sent back up to 2 times to assert the acceptance criteria | [Intent-driven test](../concepts/intent-and-scripted-tests.md#intent-driven-test) |
| Run that never reports back | Closed as **Incomplete** a few minutes after GitHub reports it completed; after about 15 minutes if GitHub never created a workflow run | [Runs that never report back](../guides/run-tests.md#runs-that-never-report-back) |
| Order of a test plan | The order the tests were added. No reordering, no partial run | [Order and queue](../guides/run-tests.md#order-and-queue) |
| Data passed between tests | Not possible yet | [Tests that depend on each other](../guides/run-tests.md#dependent-tests) |
| Commander's URL check | Waits 3 seconds for an answer | [What Commander's URL check means](../guides/test-localhost.md#url-check) |

## Evidence { #evidence }

_Also called: retention, how long are traces kept, log size._

| Limit | Value | Source |
| --- | --- | --- |
| Playwright trace | Kept for 3 days | [The trace](../guides/debug-a-run.md#trace) |
| Data after an engagement ends | Deleted from Wopee.io systems within 30 days, unless otherwise agreed in writing | [Data residency, isolation and deletion](../security/data-handling.md#residency-and-deletion) |
| Full log in Commander | A very long log shows only its last part. For a run in GitHub Actions, the whole log is there. A headed run on Wopee.io's runners keeps only the last part | [The full log](../guides/debug-a-run.md#full-log) |

## Project context, skills and files { #context-skills-files }

_Also called: token budget, skill size, file size, context size, upload limit._

| Limit | Value | Source |
| --- | --- | --- |
| Project context | No character limit. Aim for one to two screens of text | [Size](../guides/project-context.md#size) |
| Skill preload budget | 24,000 estimated tokens, about 96,000 characters, for the whole catalog | [Limits and defaults](../concepts/agent-skills.md#limits-and-defaults) |
| Skills loaded per `loadSkill` call | 1 to 5 | [Limits and defaults](../concepts/agent-skills.md#limits-and-defaults) |
| Skills written per Auto-update run | At most 1 | [Limits and defaults](../concepts/agent-skills.md#limits-and-defaults) |
| Skill name | At most 64 characters (warning only) | [Limits and defaults](../concepts/agent-skills.md#limits-and-defaults) |
| Skill description | At most 1024 characters (warning only) | [Limits and defaults](../concepts/agent-skills.md#limits-and-defaults) |
| Size of `SKILL.md` | No hard limit. Keep it under about 500 lines | [Limits and defaults](../concepts/agent-skills.md#limits-and-defaults) |
| Skill reference file | `.md` only, up to 256 KiB each | [Limits and defaults](../concepts/agent-skills.md#limits-and-defaults) |
| File a test uploads | From the `data` folder of the project repository only. Wopee.io does not restrict the type or size; GitHub refuses a single file over 100 MB | [Where test files live](../guides/upload-files.md#where-files-live) |

## MCP server and SDKs { #mcp-and-sdks }

_Also called: Node.js version, wopee-mcp version, supported frameworks, Python version._

| What | Value | Source |
| --- | --- | --- |
| Node.js for `wopee-mcp` | 20.18 or newer, 22 recommended | [Requirements](../guides/wopee-mcp/index.md#requirements) |
| `wopee-mcp` version | 1.32.0 or newer | [Requirements](../guides/wopee-mcp/index.md#requirements) |
| Remote server `https://mcp.wopee.io/mcp` | Wopee.io cloud only. Dedicated and self-hosted instances use the local server | [Remote server (OAuth)](../guides/wopee-mcp/index.md#remote-server-oauth) |
| Dispatches through MCP | One every 10 seconds per project. The server retries by itself | [How test runs work](../guides/wopee-mcp/index.md#how-test-runs-work) |
| `wopee_wait_for_execution` | Each call waits up to 50 seconds, 200 at most | [How test runs work](../guides/wopee-mcp/index.md#how-test-runs-work) |
| Screenshot for an MCP visual check | A PNG up to 25 MB | [Tools reference](../guides/wopee-mcp/tools-reference.md) |
| Not possible through MCP | Starting a test plan, stopping a run, approving baselines and more | [What is not possible through MCP](../guides/wopee-mcp/index.md#what-is-not-possible-through-mcp) |
| Visual testing frameworks | Playwright, Cypress, WebdriverIO, Robot Framework. Anything else through the GraphQL API | [Visual testing with your own tests](../visual-testing.md) |
| Automatic test generation | Playwright projects only | [Create a project](../visual-testing.md#1-create-a-project) |
| Python for `wopee_rf` | 3.11 or newer | [Robot Framework troubleshooting](../robot-framework/02-manual-setup.md#troubleshooting) |
| Repeated GraphQL step | The same step payload within 10 minutes does not create a second screenshot | [Duplicate steps and retries](../graphql-api.md#duplicate-steps-and-retries) |

## Tunnels from other providers { #tunnels }

These limits belong to the tunnel provider, not to Wopee.io. They matter because an analysis loads many pages.

| Tunnel | Limit | Source |
| --- | --- | --- |
| Cloudflare quick tunnel | Up to 200 requests at a time, no Server-Sent Events, no uptime guarantee | [Option 2: Cloudflare quick tunnel](../guides/expose-local-app.md#option-2-cloudflare-quick-tunnel) |
| ngrok free plan | 20,000 requests and 1 GB a month, and a warning page before the app | [Option 3: ngrok](../guides/expose-local-app.md#option-3-ngrok) |

## Out of scope { #out-of-scope }

_Also called: not supported, limitations, what Wopee.io does not do._

| Not covered | Source |
| --- | --- |
| RNG, RTP and game fairness of casino games | [Limits of canvas testing](../guides/test-canvas-apps-and-games.md#limits) |
| Generating MFA codes, reading SMS or e-mail codes and magic links | [Google sign-in, SSO and MFA](../first-green-test/test-behind-a-login.md#sso-mfa) |
| A Jira or Figma connector. Paste or upload the content instead | [Analysis inputs](../concepts/analysis-inputs.md) |
| An e-mail when a scheduled test plan fails | [Daily runs](../guides/run-tests.md#daily-runs) |

## Related topics

- [Plans and limits](../get-started/plans-and-limits.md)
- [Can the agent reach your app?](../guides/test-localhost.md)
- [Enterprise Connectivity](../security/enterprise-connectivity.md)
- [Security and data handling](../security/data-handling.md)
- [Agent Skills and Run Queue](../concepts/agent-skills.md)
- [Troubleshooting: find your symptom](../troubleshooting/index.md)
- [Glossary](../glossary.md)
