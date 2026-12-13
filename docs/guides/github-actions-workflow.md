---
title: Customize the project's GitHub Actions workflow
description: "Add your own steps to the GitHub Actions workflow that runs the Wopee.io testing agent: agent.yml and repository_dispatch, the client_payload and the variables of each run, reading a variable in your step, what is safe to edit, a Slack or Teams message when a run ends, and scheduled runs."
type: How-to
updated: 13 December 2026
---

# Customize the project's GitHub Actions workflow

Every agent project has a GitHub repository with a GitHub Actions workflow that runs the testing agent. Your team can add its own steps to that workflow, for example a chat message when a test ends or a script that prepares test data. This page is for automation engineers who know GitHub Actions. It shows the workflow, what Wopee.io sends to each run, how to read a variable in your own step, what is safe to edit, and two examples.

!!! info "For product owners and CTOs"

    Your team can connect its own tools to every test run without waiting for a Wopee.io feature. The steps it adds live in your project's repository, and Wopee.io does not overwrite them. Your team owns them: a broken extra step can stop a test from running, so treat changes to the workflow like any other code change.

## What this page covers

This page covers the repository and its workflow files, how Wopee.io starts a run, what each run receives, how to read a variable in your own step, what Wopee.io changes in the repository, a message to Slack or Teams when a run ends, and scheduled runs. To start runs from Commander, see [Run tests and test plans](run-tests.md).

## The repository and its workflows { #repository }

_Also called: project repo, pw repository, agent.yml, workflow file, GitHub Actions, CI of the project._

Wopee.io creates the repository when you create an agent project. It is named `pw-` followed by the project UUID, and it is a copy of Wopee.io's Playwright template. If you linked an existing repository when you created the project, that repository is used instead. Open it with **Repo** in the Commander **More** menu. To push to it, you need to be on the project's GitHub team: see [Get access to the project repository](../ai-agent.md#repository-access).

| File                           | Workflow `name:`               | Started for                                                | What it runs                                    |
| ------------------------------ | ------------------------------ | ---------------------------------------------------------- | ----------------------------------------------- |
| `.github/workflows/agent.yml`  | AI Agent for software testing  | Event types `agent` (a test run) and `crawl` (an analysis) | The testing agent, `Wopee-io/run-agent@v1`      |
| `.github/workflows/tests.yml`  | Run Playwright tests           | Event types `run` and `code`                               | Playwright tests, `Wopee-io/run-playwright@v1` |
| `.github/workflows/.env`       |                                | Read by every agent run                                    | `KEY=VALUE` lines added to the job's environment |

The agent runs in `agent.yml`, so that is the file to change. A new repository's `agent.yml` looks like this:

```yaml
name: AI Agent for software testing
run-name: ${{ github.event.client_payload.runName }}

on:
  repository_dispatch:
    types: [agent, crawl]

jobs:
  test:
    name: ${{ github.event.action}}
    runs-on: [self-hosted, wopee]
    steps:
      - uses: Wopee-io/run-agent@v1
        env:
          WOPEE_API_KEY: ${{ secrets.WOPEE_API_KEY }}
```

In a repository outside the `Wopee-io` organization, the `uses:` line names that organization instead. A repository made from an older template can say `runs-on: self-hosted`. A `release.yml` in the same folder belongs to the template and does nothing in your repository.

## How Wopee.io starts a run { #how-runs-start }

_Also called: repository_dispatch, workflow_dispatch, trigger, inputs, client_payload, event type._

Wopee.io starts the workflow with a `repository_dispatch` event. The workflow has no `workflow_dispatch` trigger and no inputs: everything a run needs arrives in the event's `client_payload`. `github.event.action` holds the event type, `agent` or `crawl`. GitHub always runs the workflow file from the repository's default branch.

Each test is its own event and its own workflow run. The run's title in GitHub Actions is the run name Wopee.io sends, so you can find a test's run by its name. These starts all go through `agent.yml`:

- a test started with ▶ or **Run**, and several tests started with **Run (N)** in **Scenarios**;
- test plans, run with **Run now** or by their schedule;
- runs started by the **Assistant** or by a coding agent through the Wopee.io MCP server;
- a queued test, when its turn comes;
- a headless analysis, with the event type `crawl`.

**Headed runs usually skip GitHub Actions.** An **Interactive run (headed)** and an interactive analysis usually run on Wopee.io's own runners, not in GitHub Actions, so your workflow and your extra steps do not run for them. The tests the agent runs right after an analysis are headed runs too. When a headed run does run in GitHub Actions, `AGENT_MODE` is `interactive`. See [the full log](debug-a-run.md#full-log) for how to tell where a run ran.

### What a test run receives { #client-payload }

For the event type `agent`, `client_payload` holds:

| Field                                           | What it is                                                  | In the job's environment as                  |
| ----------------------------------------------- | ----------------------------------------------------------- | -------------------------------------------- |
| `runName`                                       | The run's name, also the title of the workflow run          | Not set. Read `github.event.client_payload.runName` |
| `testCase.userStoryId`, `testCase.testCaseId`   | The test, for example `US001` and `TC002`                   | `WOPEE_USER_STORY_ID`, `WOPEE_TEST_CASE_ID`  |
| `suite.uuid`, `suite.name`                      | The run in Commander that this test belongs to              | `WOPEE_SUITE_UUID`, `WOPEE_SUITE_NAME`       |
| `analysisSuiteUuid`                             | The analysis the test comes from                            | `WOPEE_ANALYSIS_SUITE_UUID`                  |
| `env`                                           | The variables of the run, see the next table                | One environment variable each                |

For the event type `crawl`, there is no `testCase`, `suite` is the analysis, and `WOPEE_ANALYSIS_SUITE_UUID` is the analysis too.

`client_payload.env` holds:

| Variable                                                                                         | Value                                                                                       |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `WOPEE_API_URL`, `WOPEE_PROJECT_UUID`, `WOPEE_PROJECT_URL`                                       | The Wopee.io API, the project UUID and the app URL of the project                           |
| `WOPEE_EXECUTED_TEST_CASE_UUID`                                                                  | The ID of this run of this test                                                             |
| `AGENT_MODE`                                                                                     | `headless`, or `interactive` for a headed run                                               |
| `WOPEE_UNATTENDED`                                                                               | `true` when Wopee.io started the run on its own, for example a test plan run. Absent otherwise |
| `WOPEE_STARTING_URL`, `WOPEE_INSTRUCTIONS`, `TESTING_COOKIE_CONSENT`, `TESTING_USERNAME`, `TESTING_PASSWORD`, `WOPEE_BROWSER`, `WOPEE_DEVICE` | The analysis settings, when they are set                                                    |
| Your variables                                                                                   | Every [variable](../concepts/intent-and-scripted-tests.md#variables) of the project and of the analysis, with its value for this run |
| `WOPEE_CUSTOM_VARIABLE_KEYS`                                                                     | The names of your variables, comma-separated                                                |

How the values are chosen:

- A variable of the analysis overrides a project variable with the same name. The values Wopee.io sets, such as `WOPEE_PROJECT_UUID`, override both.
- A generated value, such as a fake name, an AI prompt value or a row of a CSV file, is generated again for every run.
- A variable whose name the runner or Wopee.io itself uses is not sent, for example `PATH`, `HOME`, `HTTP_PROXY`, `AGENT_MODE`, `WOPEE_PROJECT_UUID` and any name starting with `GITHUB_`, `RUNNER_`, `ACTIONS_`, `NODE_` or `GIT_`.
- The lines of `.github/workflows/.env` are added after the variables from Commander. For the same name, the file wins.

The project API key does not travel in the payload. It is the repository secret `WOPEE_API_KEY`, and the template passes it to the `run-agent` step only.

## Read a variable in your own step { #read-a-variable }

`Wopee-io/run-agent@v1` writes every variable of the run to the job's environment. In every step after it, read a variable like any environment variable:

```yaml
    steps:
      - uses: Wopee-io/run-agent@v1
        env:
          WOPEE_API_KEY: ${{ secrets.WOPEE_API_KEY }}

      - name: Show which test ran
        if: always()
        run: echo "Test $WOPEE_USER_STORY_ID/$WOPEE_TEST_CASE_ID against $WOPEE_STARTING_URL"
```

- In a `run:` script, use `$NAME`. In an expression, use `${{ env.NAME }}`.
- A step before `run-agent`, or a value you want in an `if:`, can read the payload directly: `${{ github.event.client_payload.env.NAME }}`.
- After `run-agent`, `WOPEE_AGENT_REPORT` holds the agent's report as text.
- Add `if: always()` to a step that must run whatever happened before it. Without it, the step is skipped when the agent step fails.
- A failed test does not fail the job: the verdict **Failed** is a result, and the agent step still succeeds. The step fails when the agent itself fails, and the run then usually ends **Incomplete**. To act on the verdict, read it from Wopee.io as in the [example below](#notify-a-chat).
- `agent.yml` also runs for analyses. To run a step for test runs only, add `github.event.action == 'agent'` to its `if:`.
- Values of variables whose name contains `PASS`, `PWD`, `SECRET`, `TOKEN`, `CREDENTIAL`, `PRIVATE` or `KEYTAB`, or ends in `_KEY`, are masked in the log. Other values show in the log of every later step. Do not print `github.event.client_payload`: it holds every value of the run, and the masking starts only inside the `run-agent` step.
- A step needs the API key only to call the Wopee.io API. Give it the secret in its own `env:`, as the template does for `run-agent`.

## What Wopee.io changes in the repository { #safe-to-edit }

_Also called: sync, upgrade, overwrite, template update, regenerate, safe to edit._

Wopee.io writes your workflow files only when it sets the repository up:

- **A new repository:** Wopee.io copies the template, points the `uses:` lines at the organization that holds the repository, and commits the project's values into `.env.example` and `.github/workflows/.env`. It also sets the `WOPEE_API_KEY` secret and the Actions variables `WOPEE_PROJECT_UUID`, `WOPEE_API_URL`, `WOPEE_PROJECT_URL` and `WOPEE_EMAILS`.
- **A linked repository:** Wopee.io sets the same secret and variables and tries the same commit of `.env.example` and `.github/workflows/.env`. It does not change your workflow files.

After that, the repository does not follow the template: Wopee.io does not copy template changes into it. Changes to how the agent runs reach you through the action `Wopee-io/run-agent@v1`, which Wopee.io updates in place. Your steps around it stay as you wrote them. When Wopee.io moves its runners, it can change the `runs-on` line of `agent.yml` and `tests.yml`, but only while that line is still the template's.

While you work in Commander, Wopee.io also commits to the `wopee` and `data` folders: tests, skills, the [project context](project-context.md) and test files. These are not workflow files.

Safe to change in `agent.yml`:

- add steps before or after the `uses: Wopee-io/run-agent@v1` step;
- add `env:` entries, `timeout-minutes` or `concurrency`;
- add more workflow files.

Keep as they are:

- `on: repository_dispatch` with the types `agent` and `crawl`. Without them, Wopee.io cannot start runs;
- the `runs-on` line. It sends the job to Wopee.io's runners;
- the `uses: Wopee-io/run-agent@v1` step with its `WOPEE_API_KEY` secret;
- `run-name`. Wopee.io finds a test's run by it.

Commit your change to the default branch: GitHub runs `agent.yml` from there. Your steps run on Wopee.io's runner in the same job, so keep them short. If a step before `run-agent` fails, the test does not run, and Wopee.io closes it as **Incomplete** (see [Runs that never report back](run-tests.md#runs-that-never-report-back)).

## Example: post the result to Slack or Teams { #notify-a-chat }

_Also called: notification, webhook, Teams message, Slack message, alert when tests fail._

This step posts one message when a test run ends: the verdict, the run's name and a link to the GitHub Actions run. It reads the verdict from the Wopee.io API with the project's API key.

1. Create an incoming webhook for the channel. In Slack, an incoming webhook. In Microsoft Teams, a workflow that posts to a channel when a webhook request is received.
2. Store its URL as the repository secret `CHAT_WEBHOOK_URL` (**Settings** › **Secrets and variables** › **Actions** › **New repository secret**). Adding a secret needs admin access to the repository. Project members have push access to a repository Wopee.io created, so ask [help@wopee.io](mailto:help@wopee.io) to add the secret there. Or store the URL as a project variable under **More** › **Settings** › **Environment Variables** with a name that is masked, such as `CHAT_WEBHOOK_SECRET`, and use `$CHAT_WEBHOOK_SECRET` in the step instead of the secret.
3. Add the step after the `run-agent` step in `agent.yml`, with the message format of your chat tool:

=== "Slack"

    ```yaml
          - name: Post the result to Slack
            if: always() && github.event.action == 'agent'
            env:
              WOPEE_API_KEY: ${{ secrets.WOPEE_API_KEY }}
              CHAT_WEBHOOK_URL: ${{ secrets.CHAT_WEBHOOK_URL }}
              RUN_NAME: ${{ github.event.client_payload.runName }}
              RUN_URL: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
            run: |
              REQUEST=$(jq -n --arg project "$WOPEE_PROJECT_UUID" --arg analysis "$WOPEE_ANALYSIS_SUITE_UUID" '{
                query: "query($input: FetchExecutedTestCasesInput!) { fetchExecutedTestCases(input: $input) { executedTestCases { uuid agentReportStatus } } }",
                variables: { input: { projectUuid: $project, analysisSuiteUuid: $analysis } }
              }')
              VERDICT=$(curl -sS --max-time 30 "$WOPEE_API_URL" \
                -H "Content-Type: application/json" -H "x-api-key: $WOPEE_API_KEY" -d "$REQUEST" \
                | jq -r --arg run "$WOPEE_EXECUTED_TEST_CASE_UUID" \
                  '[.data.fetchExecutedTestCases[]?.executedTestCases[]? | select(.uuid == $run) | .agentReportStatus][0] // "NO VERDICT"') \
                || VERDICT="NO VERDICT"
              jq -n --arg text "$VERDICT: $RUN_NAME $RUN_URL" '{text: $text}' \
                | curl -sS --max-time 30 -H "Content-Type: application/json" -d @- "$CHAT_WEBHOOK_URL"
    ```

=== "Microsoft Teams"

    ```yaml
          - name: Post the result to Teams
            if: always() && github.event.action == 'agent'
            env:
              WOPEE_API_KEY: ${{ secrets.WOPEE_API_KEY }}
              CHAT_WEBHOOK_URL: ${{ secrets.CHAT_WEBHOOK_URL }}
              RUN_NAME: ${{ github.event.client_payload.runName }}
              RUN_URL: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
            run: |
              REQUEST=$(jq -n --arg project "$WOPEE_PROJECT_UUID" --arg analysis "$WOPEE_ANALYSIS_SUITE_UUID" '{
                query: "query($input: FetchExecutedTestCasesInput!) { fetchExecutedTestCases(input: $input) { executedTestCases { uuid agentReportStatus } } }",
                variables: { input: { projectUuid: $project, analysisSuiteUuid: $analysis } }
              }')
              VERDICT=$(curl -sS --max-time 30 "$WOPEE_API_URL" \
                -H "Content-Type: application/json" -H "x-api-key: $WOPEE_API_KEY" -d "$REQUEST" \
                | jq -r --arg run "$WOPEE_EXECUTED_TEST_CASE_UUID" \
                  '[.data.fetchExecutedTestCases[]?.executedTestCases[]? | select(.uuid == $run) | .agentReportStatus][0] // "NO VERDICT"') \
                || VERDICT="NO VERDICT"
              jq -n --arg text "$VERDICT: $RUN_NAME $RUN_URL" '{
                type: "message",
                attachments: [{
                  contentType: "application/vnd.microsoft.card.adaptive",
                  content: {
                    type: "AdaptiveCard", version: "1.4",
                    body: [{ type: "TextBlock", text: $text, wrap: true }]
                  }
                }]
              }' | curl -sS --max-time 30 -H "Content-Type: application/json" -d @- "$CHAT_WEBHOOK_URL"
    ```

The verdict is `PASSED`, `FAILED` or `INCOMPLETE`, as in Commander. `NO VERDICT` means the agent did not report one, for example because the run broke off. To post only failures, end the script early when `$VERDICT` is `PASSED`. To post only for test plans, add `env.WOPEE_UNATTENDED == 'true'` to the `if:`.

The runner must reach your chat tool's webhook address. If your test environment allows only some outgoing addresses, check this first.

## Scheduled runs { #scheduled-runs }

_Also called: on schedule, cron, nightly run from GitHub, start without Commander, workflow_dispatch._

Do not add `on: schedule` or `workflow_dispatch` to `agent.yml`. The agent needs the test and the variables that Wopee.io sends with each run, and a run started by GitHub's scheduler or by hand has none.

**Schedule a test plan instead.** It needs no code: create a test plan, then set its schedule on the plan's **Settings** tab. See [Daily runs](run-tests.md#daily-runs). A test plan's runs go through `agent.yml`, so your own steps, such as the chat message above, run for them too.

**When the schedule must live in GitHub,** add a separate workflow that asks Wopee.io to start the tests. Wopee.io then starts `agent.yml` for each test as usual. Save this as `.github/workflows/scheduled-run.yml`:

```yaml
name: Scheduled Wopee.io run

on:
  schedule:
    - cron: "0 5 * * 1-5" # 05:00 UTC, Monday to Friday
  workflow_dispatch: # also start it by hand from the Actions tab

jobs:
  start:
    runs-on: [self-hosted, wopee] # the same line as in your agent.yml
    steps:
      - name: Ask Wopee.io to run the tests
        env:
          WOPEE_API_KEY: ${{ secrets.WOPEE_API_KEY }}
          WOPEE_API_URL: ${{ vars.WOPEE_API_URL }}
          WOPEE_PROJECT_UUID: ${{ vars.WOPEE_PROJECT_UUID }}
          ANALYSIS_SUITE_UUID: put-the-analysis-uuid-here
        run: |
          jq -n --arg project "$WOPEE_PROJECT_UUID" --arg analysis "$ANALYSIS_SUITE_UUID" '{
            query: "mutation($input: TestCasesInput!) { dispatchAgent(input: $input) { uuid } }",
            variables: { input: {
              projectUuid: $project,
              suiteUuid: $analysis,
              analysisIdentifier: "",
              testCases: [
                { userStoryId: "US001", testCaseId: "TC001" },
                { userStoryId: "US002", testCaseId: "TC003" }
              ]
            } }
          }' > request.json
          curl -sS --max-time 60 "$WOPEE_API_URL" \
            -H "Content-Type: application/json" -H "x-api-key: $WOPEE_API_KEY" \
            -d @request.json | tee response.json
          jq -e '.errors == null and (.data.dispatchAgent | length) > 0' response.json
```

- **Which tests.** `ANALYSIS_SUITE_UUID` and the IDs in `testCases` are the values of `WOPEE_ANALYSIS_SUITE_UUID`, `WOPEE_USER_STORY_ID` and `WOPEE_TEST_CASE_ID`. To find them, open an earlier GitHub Actions run of the test: the **Run agent** step lists them at its start. One call starts tests of one analysis.
- **Limits.** Wopee.io takes one start every 10 seconds per project. For tests of a second analysis, add a second call after `sleep 11`. The runs use steps like any other run, see [Limits](run-tests.md#limits).
- **Order.** The tests of one call are started together, so the project's Run Queue applies to them, see [Order and queue](run-tests.md#order-and-queue).
- **Time.** GitHub reads `cron` in UTC.
- **Results.** The runs show in Commander like runs you start yourself. They are not test plan runs, so the test plan's **Run history** does not list them.

## Related topics

- [Run tests and test plans](run-tests.md)
- [Read a run and debug a failure](debug-a-run.md)
- [Intent-driven and Scripted Tests: variables](../concepts/intent-and-scripted-tests.md#variables)
- [GraphQL API](../graphql-api.md)
- [Security and data handling](../security/data-handling.md)
