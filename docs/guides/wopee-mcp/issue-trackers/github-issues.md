---
title: Test a GitHub issue with Wopee.io and the GitHub MCP server
description: "Let Claude Code, Cursor or Codex test a GitHub issue's acceptance criteria with Wopee.io via GitHub's MCP server, post the verdict and a bug sub-issue."
type: How-to
updated: 21 December 2026
---

# Test a GitHub issue

Ask your coding agent to test a GitHub issue. It reads the acceptance criteria through GitHub's MCP server, runs one Wopee.io test per criterion in a real browser, and posts the verdict on the same issue: a results comment, labels, a Project status and, for each defect it finds, one bug sub-issue that lists the criteria it fails, with the failing steps and the run links.

This page follows the [recipe for every tracker](index.md) and adds what is specific to GitHub. GitHub facts and tool names on this page were checked against the [github-mcp-server](https://github.com/github/github-mcp-server){: target="\_blank"} README, version 2.4.1, on 20 Dec 2026. GitHub changes them often, so follow the links when something does not match.

## What lands on the issue

- **A comment** with the count ("1 of 4 acceptance criteria passed"), where it was tested, one row per criterion and a link to each run in Commander. A second round edits this comment instead of adding a new one, and GitHub keeps the edit history.
- **A label**: `wopee-passed` or `wopee-failed`.
- **A Project status**: "QA passed" or "QA failed", when the issue is on a GitHub Project that has them.
- **A bug sub-issue** for each defect, filed by the agent through GitHub's MCP server. One bug lists every criterion the defect fails, with the failing step, expected versus actual, a caption of the failing screenshot and a link to each run. The picture stays in the Wopee.io run.

The agent does not close the issue.

!!! note "Why the screenshots stay in the run"

    GitHub has no API to attach a file to an issue or a comment, and GitHub's MCP server has no upload tool. A Wopee.io `screenshotUrl` stops working after about an hour. So neither the comment nor the bug carries the picture: the bug names the failing step and says what its screenshot shows, and the run link opens the screenshots, the video and the trace in Commander.

## Prerequisites

Everything in the [general prerequisites](index.md#prerequisites), and:

- **A repository with Issues on**, and an issue with acceptance criteria.
- **A Wopee.io project** for the app under test. It does not need a linked repository: the agent files the bugs with GitHub's own tools, not with `wopee_create_github_issue`.
- **A GitHub token** for the GitHub MCP server. Use a fine-grained personal access token for this repository only, with Issues (read and write) and Projects (read and write). Keep it in an environment variable or a git-ignored `.env`, never in a prompt or a committed file.
- **Labels** `wopee-passed` and `wopee-failed` in the repository, or let the agent create them.
- **A GitHub Project (v2) with a single-select field `Status`** that has the options "QA passed" and "QA failed" (and, if you use it, "Ready for QA"), and the issue added to it. Without it the agent leaves the status and says so.

## Connect both MCP servers

GitHub's hosted MCP server is at this URL ([installation guides](https://github.com/github/github-mcp-server/tree/main/docs/installation-guides){: target="\_blank"}):

```text
https://api.githubcopilot.com/mcp/
```

It signs in with a token in the `Authorization` header, not with a browser sign-in. The default toolsets are `context`, `repos`, `issues`, `pull_requests` and `users`. The Project status needs the `projects` toolset, so send the header `X-MCP-Toolsets: default,projects`.

=== "Claude Code"

    ```shell
    claude mcp add-json github '{"type":"http","url":"https://api.githubcopilot.com/mcp","headers":{"Authorization":"Bearer '"$GITHUB_PAT"'","X-MCP-Toolsets":"default,projects"}}'
    claude mcp add --transport http wopee https://mcp.wopee.io/mcp
    ```

    Run `/mcp`, select Wopee.io and sign in: pick the project and choose **Read and write**. For Claude Code before 2.1.1 the GitHub guide has a [legacy command](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-claude.md){: target="\_blank"}. The local Wopee.io server with an API key: [Claude Code](../claude-code.md).

=== "Cursor"

    Add both servers to `.cursor/mcp.json`:

    ```json title=".cursor/mcp.json"
    {
      "mcpServers": {
        "github": {
          "url": "https://api.githubcopilot.com/mcp/",
          "headers": {
            "Authorization": "Bearer ${env:GITHUB_PAT_TOKEN}",
            "X-MCP-Toolsets": "default,projects",
            "X-MCP-Features": "mcp_apps_disable_form_deferral"
          }
        },
        "wopee": {
          "url": "https://mcp.wopee.io/mcp"
        }
      }
    }
    ```

    Start Cursor from a terminal where `GITHUB_PAT_TOKEN` is set, so that it can read the variable. Open **Customize** › **MCPs**, switch both servers on and sign in to Wopee.io. More: [Cursor](../cursor.md).

    The `X-MCP-Features` header lets `issue_write` save labels and bugs directly. Without it, GitHub's server opens a form in Cursor and [waits for you to submit it](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md#mcp-apps){: target="\_blank"}. Leave the header out if you want to review each change in that form.

=== "OpenAI Codex"

    ```toml title="~/.codex/config.toml"
    [mcp_servers.github]
    url = "https://api.githubcopilot.com/mcp/"
    bearer_token_env_var = "GITHUB_PAT_TOKEN"
    http_headers = { "X-MCP-Toolsets" = "default,projects" }
    ```

    ```shell
    codex mcp add wopee --url https://mcp.wopee.io/mcp
    codex mcp login wopee
    ```

    Then start a new Codex session. More: [OpenAI Codex](../codex.md).

Check the connection before the first run:

```text
Run wopee_setup_check and tell me the project and its app URL. Then read GitHub issue acme/shop#42 and list its acceptance criteria. Do not change anything.
```

## The prompt

With the skill from [Wopee-io/github-qa-loop](https://github.com/Wopee-io/github-qa-loop){: target="\_blank"} in your repository, one sentence is enough. Copy its `skills/github-qa-loop` folder into `.claude/skills/` for Claude Code.

```text
Test acme/shop#42 with Wopee.io and post the result on the issue.
```

In an agent without the skill, paste the whole procedure. Replace the issue, the number and the URL:

```text
Test GitHub issue acme/shop#42 with Wopee.io and post the result on the issue. The app is deployed at https://staging.example.com.

1. Read the issue with issue_read. Take the acceptance criteria and the test data from its body. If it has no acceptance criteria, stop and tell me.
2. Run wopee_setup_check. If the project's app URL is not the app above, stop and ask me.
3. In Wopee.io, add the issue as one user story named "GH-42 <title>", with one test case per acceptance criterion named "GH-42 AC<n>: <title>", where the title is 2 to 5 words. Read the USER_STORIES artifact first and keep every existing user story in what you save. In each test case give the objective (quote the criterion), the preconditions, the steps and the expected result, with the exact values from the issue. Write what the issue asks for, not what the app does today. Do not write a URL into a test case.
4. Start the runs with wopee_dispatch_agent, then call wopee_wait_for_execution again until every run has a verdict. Never report a verdict before the run has one.
5. Post one comment with add_issue_comment: a hidden marker line <!-- wopee-results issue=42 -->, the count ("1 of 4 acceptance criteria passed"), a table with the criterion, the verdict and one sentence on what you saw, and the run links (runUrl). Do not paste a screenshotUrl. If a comment with the marker exists, change it with update_issue_comment instead of adding a new one.
6. Read the issue's labels with issue_read, then set them with issue_write: every existing label, plus wopee-failed or wopee-passed, without the other of the two.
7. Set the issue's Project status with projects_write (update_project_item): "QA failed" or "QA passed". If the issue is not on a Project, say so in the comment.
8. File one bug per defect, not per failed test case: issue_write (method create) with the repro steps, every failed criterion the defect explains, the run links (runUrl) and the screenshot references (the failing step each run shows). Take the new issue's id from the create response, then link it under this issue with sub_issue_write (method add; sub_issue_id is that id, not the issue number).

Do not close the issue. A run that ended INCOMPLETE or was flagged by a verdict gate is not a pass: report it as it is.
```

## The tool chain

GitHub tool names are the server's names as of 20 Dec 2026.

| Step | Server | Tool | What happens |
| --- | --- | --- | --- |
| 1 | GitHub | `issue_read` (`get`) | Reads the issue with its body |
| 2 | Wopee.io | `wopee_setup_check` | Names the project and its app URL |
| 3 | Wopee.io | `wopee_fetch_analysis_suites`, `wopee_fetch_artifact` (`USER_STORIES`), `wopee_update_artifact` (`USER_STORIES`) | Adds the issue as one user story with one test case per criterion, and keeps the existing stories |
| 4 | Wopee.io | `wopee_dispatch_agent`, then `wopee_wait_for_execution` | Starts the runs and waits for every verdict, see [Wait for the results](index.md#wait-for-the-results) |
| 5 | GitHub | `issue_read` (`get_comments`), then `add_issue_comment` or `update_issue_comment` | Finds the results comment by its marker and adds or edits it |
| 6 | GitHub | `issue_read` (`get_labels`), then `issue_write` (`update`) | Sets the full label list with the result label |
| 7 | GitHub | `projects_write` (`update_project_item`) | Sets the Project status field |
| 8 | GitHub | `issue_write` (`create`), then `sub_issue_write` (`add`) | Files one bug per defect, listing the criteria it fails, and links it under the issue by the `id` from the create response |

## Comment template

`add_issue_comment` takes Markdown. The template starts with a hidden marker so that the next round finds the same comment:

```markdown
<!-- wopee-results issue=42 -->
**Wopee.io: 1 of 4 acceptance criteria passed**

Tested on https://staging.example.com.

| Acceptance criterion | Verdict | What the agent saw |
| --- | --- | --- |
| AC1: Entering SUMMER15 shows "This code has expired" | Failed | The code was accepted and no error appeared |
| AC2: The total stays $17.44 | Failed | The total changed to $14.82 |
| AC3: FREESHIP still applies | Passed | The delivery fee came off and the total showed $14.45 |
| AC4: No promo line for SUMMER15 | Failed | The order summary listed "Promo SUMMER15" |

Runs in Commander: [AC1](<runUrl>), [AC2](<runUrl>), [AC3](<runUrl>), [AC4](<runUrl>)
Bug: #43 (one defect, AC1, AC2 and AC4)
```

The rules are the [same for every tracker](index.md#comment-template): the count first, one row per criterion, the run link, no `screenshotUrl`. On GitHub the comment is edited in place, so the history is in the comment's edit history and not in a list of comments.

## Labels and Project status

| Result | Label | Project status |
| --- | --- | --- |
| Every run `PASSED` | `wopee-passed` | "QA passed" |
| Anything else | `wopee-failed` | "QA failed" |

- **`issue_write` sets the whole label list.** The tool replaces the labels with the list it gets. The agent reads the current labels, removes the other result label, adds the new one and sends the full list.
- **`projects_write` needs the `projects` toolset.** It is not in the default set: send the header `X-MCP-Toolsets: default,projects`. The `Status` field must be a single-select field that has the option names, and the issue must be on the Project.
- **The agent stops at "QA passed".** It does not close the issue unless you ask.

## Bugs as sub-issues

The agent files one bug per defect, not one per failed criterion: when one wrong behaviour fails several criteria, a single bug lists them all. It files the bug itself with `issue_write` (`method: create`): the repro steps, every failed criterion the defect explains, expected versus actual, the run links (`runUrl`) and the screenshot references, that is the failing step and what its screenshot shows. It does not paste a `screenshotUrl`: the link stops working after about an hour, so the picture stays in the run. The create response gives the new issue's `id` and its URL, and the number is the last part of the URL. `sub_issue_write` (`method: add`) needs the **id**, which is not the number: the agent passes the parent's `issue_number` and that `id` as `sub_issue_id`.

## Lockdown mode

GitHub's lockdown mode hides issues and comments written by people without push access in public repositories. When it is on, `issue_read` can return an error for such an issue, or leave comments out of the list. It is a content filter against prompt injection, not an access control. If the agent cannot read the issue or the results comment, check whether lockdown is on and who wrote the issue.

## Re-run by issue

After the fix is deployed:

```text
Re-test acme/shop#42 with Wopee.io and post the result on the issue.
```

The agent finds the user story whose name starts with `GH-42`, runs its test cases again, edits the results comment, swaps the label and moves the status. Details: [Re-run by ticket key](index.md#re-run-by-ticket-key).

## Limits and access

- **Token scope.** A fine-grained token only works for the repositories you select, and Projects need their own permission. A 401 or 403 usually means the scope is missing.
- **Public repositories.** The comment and the bugs are public, with the failing step, the screenshot caption and the values the app showed. Use a demo app and synthetic data.
- **GitHub Enterprise.** The hosted server URL differs for GitHub Enterprise Cloud with data residency and for GitHub Enterprise Server. This recipe was run on github.com only. See the server's README.
- **Wopee.io limits.** A project accepts one dispatch every 10 seconds, and runs use steps from your plan. See [How test runs work](../index.md#how-test-runs-work).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The agent has no `projects_write` tool | The `projects` toolset is off. Send the header `X-MCP-Toolsets: default,projects` and restart the agent |
| `issue_read` returns an error or no comments for a public issue | Lockdown mode hides content from authors without push access. See [Lockdown mode](#lockdown-mode) |
| The issue lost its other labels | `issue_write` got only the new label. Tell the agent to send the full label list |
| `sub_issue_write` says the sub-issue was not found | The agent passed the bug's number. It needs the `id` from the `issue_write` create response |
| The bug has no picture | Expected: GitHub's MCP server cannot upload a file. The bug has the caption and the run link: open the run for the screenshot |
| The Project status did not change | The issue is not on the Project, or the `Status` field has no option with that name. Check the Project |
| 401 or 403 from the GitHub server | The token is missing, expired or has no access to the repository or the Project |
| Cursor shows a GitHub form, and the label or the bug is missing | `issue_write` waits for the form. Submit it, or send the header `X-MCP-Features: mcp_apps_disable_form_deferral` and restart Cursor |
| Cursor does not see `GITHUB_PAT_TOKEN` | Start Cursor from a terminal where the variable is set |

Problems on the Wopee.io side: [Issue trackers, Troubleshooting](index.md#troubleshooting).

## Related topics

- [Issue trackers](index.md)
- [Let a coding agent drive Wopee.io](../agent-workflows.md)
- [Tools reference](../tools-reference.md)
- [Wopee-io/github-qa-loop on GitHub](https://github.com/Wopee-io/github-qa-loop){: target="\_blank"}
