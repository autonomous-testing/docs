---
title: AI Testing Agents for your web apps
description: Wopee.io AI testing agents explore your web app, generate test cases, and self-heal when your UI changes. No coding required.
template: home.html
hide:
  - navigation
  - toc
  - feedback
---

## What do you want to do?

Pick a path. Every card leads to the page that finishes the job.
{ .wo-lead }

<div class="grid cards wo-cards" markdown>

- :material-console:{ .lg } **[Set up my repository](agent-setup/index.md)**

    Run `npx -y @wopee-io/init@latest` in your repository, or ask your coding agent to. After you approve in Commander, it connects the Wopee.io MCP server to Claude Code, GitHub Copilot, Cursor, Codex and OpenCode.

    Coding agents
    { .wo-meta }

- :material-rocket-launch:{ .lg } **[Run my first test](ai-agent.md)**

    Sign in, create a project, let the agent explore your app and read the verdicts.

    5 min · Quickstart
    { .wo-meta }

- :material-puzzle:{ .lg } **[Add it to my existing tests](visual-testing.md)**

    Visual checks for Playwright, Cypress, WebdriverIO and Robot Framework.

    Integrations
    { .wo-meta }

- :material-source-branch:{ .lg } **[Run it in CI](ci/index.md)**

    Secrets, branches and suite names for any CI system.

    CI
    { .wo-meta }

- :material-lightbulb-on:{ .lg } **[Understand how it works](concepts/analysis-process.md)**

    The analysis process, tools and assertions, self-healing.

    Concepts
    { .wo-meta }

- :material-play-circle:{ .lg } **[Run my tests day to day](guides/run-tests.md)**

    Start runs, test plans, the order and the queue, daily schedules.

    Day to day
    { .wo-meta }

- :material-lifebuoy:{ .lg } **[Fix a problem](troubleshooting/index.md)**

    Find the cause of an error or a failed run, and its fix.

    Troubleshooting
    { .wo-meta }

- :material-book-open-page-variant:{ .lg } **[Look something up](graphql-api.md)**

    GraphQL API, glossary, enterprise connectivity.

    Reference
    { .wo-meta }

</div>

## Four steps from URL to verdict

What the [quickstart](ai-agent.md) walks you through.
{ .wo-lead }

<ol class="wo-steps">
<li><strong>Sign in</strong><span>With GitHub, GitLab or Google at cmd.wopee.io.</span></li>
<li><strong>Create a project</strong><span>Paste your app's URL, or pick a demo app.</span></li>
<li><strong>Watch the agent explore</strong><span>It clicks through your app and writes user stories and test scenarios.</span></li>
<li><strong>Read the verdict</strong><span>Every run has a report: the verdict, each step and a screenshot.</span></li>
</ol>

<div class="wo-video" markdown>

<div class="yt-facade"><a href="https://youtu.be/X4vKIrlauik" data-yt="X4vKIrlauik" data-title="Wopee.io in 2 minutes: an AI agent that tests your web app"><img src="https://i.ytimg.com/vi/X4vKIrlauik/hqdefault.jpg" alt="" width="480" height="360" loading="lazy"><span class="yt-facade__play">Play: Wopee.io in 2 minutes</span></a></div>

<div markdown>

## See it in 2 minutes

An AI agent tests a web app, from the URL to the verdict.
{ .wo-lead }

<!-- TODO(backlog#5060): point "set up with one prompt" at the one-prompt setup launch film once it is public on YouTube. -->

More walkthroughs: [quick start in 6 minutes](https://youtu.be/o5ThjRddZfw), [set up with one prompt](agent-setup/index.md), [Codex with the MCP server](https://youtu.be/I3E5c1pg1YY), [your tests in your repo](https://youtu.be/7yLnLJBpBB4), [test an app on localhost](https://youtu.be/2xLDkZYCiWE).

</div>

</div>

## Bring your own framework

Visual checks inside the tests you already have.
{ .wo-lead }

<div class="wo-chips" markdown>

[Playwright](playwright-visual-testing.md)
[Cypress](cypress/01-getting-started.md)
[WebdriverIO](webdriverio-visual-testing.md)
[Robot Framework](robot-framework/01-getting-started.md)
[Any stack: GraphQL API](graphql-api.md)

</div>

What's new: see the [changelog](https://wopee.io/changelog/){: target="\_blank"}. Which version you are on: [About Wopee.io Commander](troubleshooting/commander.md#which-version).
{ .wo-small }

Limited support also exists for mobile apps, PDFs, desktop apps and images your application generates. [Contact us](mailto:help@wopee.io) for details.
{ .wo-small }
