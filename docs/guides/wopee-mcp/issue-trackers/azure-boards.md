---
title: Test an Azure Boards work item with Wopee.io and the Azure DevOps MCP server
description: "Let Claude Code, Cursor or Codex test an Azure Boards work item with Wopee.io via the Azure DevOps MCP server, post the verdict and a child Bug."
type: How-to
updated: 21 December 2026
---

# Test an Azure Boards work item

Ask your coding agent to test an Azure Boards work item. It reads the acceptance criteria through Microsoft's Azure DevOps MCP server, runs one Wopee.io test per criterion in a real browser, and posts the verdict on the same work item: a results comment, a tag, a state and, for every criterion that failed, a child Bug with the failing step and the run link.

This page follows the [recipe for every tracker](index.md) and adds what is specific to Azure Boards. It covers Azure DevOps Services. Azure DevOps facts and tool names on this page were checked on 21 Dec 2026 against Microsoft's [remote MCP server documentation](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server){: target="\_blank"} and the [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp){: target="\_blank"} repository, version 2.11.1. Microsoft changes them often, so follow the links when something does not match.

!!! warning "Not verified in a real run yet"

    The tool names and parameters on this page were read in Microsoft's documentation and in the server's source code. The full loop has not been run against Azure Boards yet. Items marked **not verified** below are the ones to check in your first run.

## What lands on the work item

- **A comment** with the count ("2 of 3 acceptance criteria passed"), where it was tested, one row per criterion and a link to each run in Commander.
- **A tag**: `wopee-passed` or `wopee-failed`.
- **A state**: "QA passed" or "QA failed", when your process has them.
- **A child Bug** for every criterion that did not pass, filed by the agent through the Azure DevOps MCP server, with the failing step, expected versus actual and a link to the run.

The agent does not close the work item.

!!! note "Why the screenshots stay in the run"

    The Azure DevOps MCP server can upload a file, but only as base64 text inside the tool call. A screenshot of 100 KB is about 135,000 characters that the agent has to send without a single wrong character, which is slow and costs many tokens. A Wopee.io `screenshotUrl` stops working after about an hour. So the comment and the Bug carry the failing step and the run link, and the run opens the screenshots, the video and the trace in Commander. To attach files anyway, see [Attach a screenshot](#attach-a-screenshot).

## Prerequisites

Everything in the [general prerequisites](index.md#prerequisites), and:

- **An Azure DevOps organization and project** with a work item that has acceptance criteria.
- **The Agile process, or a process inherited from it.** Agile has the Bug type and an **Acceptance Criteria** field (`Microsoft.VSTS.Common.AcceptanceCriteria`). The Basic process has no Bug type, and Microsoft's field list does not show Acceptance Criteria for its Issue type. (Not verified: that the field is on the Agile User Story form; Microsoft's field table lists it for Bug, Epic, Feature and Product Backlog Item. Check the form, or ask the agent to read the type with `wit_work_item` `get_type`.)
- **The states "QA passed" and "QA failed"**, if you want a state. Custom states need an inherited process, see [States and tags](#states-and-tags).
- **A Wopee.io project** for the app under test. The agent files the Bugs with Azure DevOps tools, not with Wopee.io.
- **A sign-in for the Azure DevOps MCP server**: a personal access token for the local server, or a Microsoft Entra sign-in for the remote server. See [Which server to use](#which-server-to-use).

## Which server to use

Microsoft offers the same work item tools two ways.

| | Remote server | Local server |
| --- | --- | --- |
| Address | `https://mcp.dev.azure.com/{organization}` | `npx -y @azure-devops/mcp {organization}` |
| Transport | Streamable HTTP, hosted by Azure DevOps | `stdio`, runs on your machine (Node.js 20 or newer) |
| Sign-in | Microsoft Entra ID only | Personal access token, Azure CLI, or a browser sign-in |
| Organization | Must be backed by a Microsoft Entra tenant. Organizations of a standalone Microsoft account are not supported | Any |
| Choose tools | Headers `X-MCP-Toolsets`, `X-MCP-Readonly`, `X-MCP-Tools` | Argument `-d` with domains |

Microsoft recommends the remote server. Not every agent can sign in to it:

- **VS Code with GitHub Copilot, Visual Studio, GitHub Copilot CLI**: sign in with your Entra account in the browser.
- **Claude Code and Cursor**: need a custom app registration in Microsoft Entra, with admin consent, before the browser sign-in. Microsoft's page has the steps for [Claude Code](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server#claude-code){: target="\_blank"} and [Cursor](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server#cursor){: target="\_blank"}.
- **OpenAI Codex and Claude Desktop**: cannot use the remote server today, because Entra does not support the dynamic client registration they need. Use the local server.

For Claude Code, Cursor and Codex this recipe uses the **local server with a personal access token**: no app registration and no browser sign-in.

## Connect both MCP servers

Create a personal access token in Azure DevOps (**User settings**, **Personal access tokens**, **New Token**): your organization only, scope **Work Items: Read & write**, a short expiry. The local server wants it base64-encoded together with any non-empty name:

```shell
export PERSONAL_ACCESS_TOKEN="$(printf '%s' "qa:$AZURE_DEVOPS_PAT" | base64)"
```

Keep `AZURE_DEVOPS_PAT` in an environment variable or a git-ignored `.env`, never in a prompt or a committed file. `ado_mcp_project` sets the default project, so the agent does not have to ask for it. The arguments `-d core work-items` load only the project and work item tools.

!!! warning "Not verified: the minimum token scope"

    Microsoft's README asks to always load the `core` domain, which lists projects and teams. Whether those tools work with a token that has only **Work Items: Read & write** is not verified. If the agent cannot list projects, add **Project and Team: Read** to the token, or drop `core` and keep `ado_mcp_project`.

=== "Claude Code"

    ```shell
    claude mcp add --transport stdio azure-devops -e ado_mcp_project=Shop -- npx -y @azure-devops/mcp acme -d core work-items --authentication pat
    claude mcp add --transport http wopee https://mcp.wopee.io/mcp
    ```

    Start Claude Code from a terminal where `PERSONAL_ACCESS_TOKEN` is set. Run `/mcp`, select Wopee.io and sign in: pick the project and choose **Read and write**. The local Wopee.io server with an API key: [Claude Code](../claude-code.md).

=== "Cursor"

    Add both servers to `.cursor/mcp.json`:

    ```json title=".cursor/mcp.json"
    {
      "mcpServers": {
        "azure-devops": {
          "command": "npx",
          "args": ["-y", "@azure-devops/mcp", "acme", "-d", "core", "work-items", "--authentication", "pat"],
          "env": {
            "PERSONAL_ACCESS_TOKEN": "${env:PERSONAL_ACCESS_TOKEN}",
            "ado_mcp_project": "Shop"
          }
        },
        "wopee": {
          "url": "https://mcp.wopee.io/mcp"
        }
      }
    }
    ```

    Start Cursor from a terminal where `PERSONAL_ACCESS_TOKEN` is set, so that it can read the variable. Open **Customize** › **MCPs**, switch both servers on and sign in to Wopee.io. More: [Cursor](../cursor.md).

=== "OpenAI Codex"

    ```toml title="~/.codex/config.toml"
    [mcp_servers.azure-devops]
    command = "npx"
    args = ["-y", "@azure-devops/mcp", "acme", "-d", "core", "work-items", "--authentication", "pat"]
    env = { "ado_mcp_project" = "Shop" }
    env_vars = ["PERSONAL_ACCESS_TOKEN"]
    ```

    ```shell
    codex mcp add wopee --url https://mcp.wopee.io/mcp
    codex mcp login wopee
    ```

    Then start a new Codex session from a terminal where `PERSONAL_ACCESS_TOKEN` is set. (Not verified: that `env_vars` passes the token to the server in your Codex version. If the server says the variable is empty, put it in `env` from a local, git-ignored config.) More: [OpenAI Codex](../codex.md).

=== "VS Code (remote server)"

    For an organization backed by Microsoft Entra:

    ```json title=".vscode/mcp.json"
    {
      "servers": {
        "ado-remote-mcp": {
          "url": "https://mcp.dev.azure.com/acme",
          "type": "http",
          "headers": {
            "X-MCP-Toolsets": "wit"
          }
        },
        "wopee": {
          "url": "https://mcp.wopee.io/mcp",
          "type": "http"
        }
      }
    }
    ```

    Open GitHub Copilot in agent mode and sign in with your Entra account when asked. `wit` loads the work item tools; `X-MCP-Readonly: true` would block every write, so leave it out for this loop. More: [GitHub Copilot](../github-copilot.md).

Replace `acme` with your organization and `Shop` with your project. Check the connection before the first run:

```text
Run wopee_setup_check and tell me the project and its app URL. Then read Azure Boards work item 42 in project Shop and list its acceptance criteria. Do not change anything.
```

## The prompt

In an agent without a saved skill, paste the whole procedure. Replace the work item ID, the project and the URL:

```text
Test Azure Boards work item 42 in project Shop with Wopee.io and post the result on the work item. The app is deployed at https://staging.example.com.

1. Read the work item with wit_work_item (action get) and the fields System.Title, System.Description, Microsoft.VSTS.Common.AcceptanceCriteria, System.State, System.Tags and System.Rev. Take the acceptance criteria and the test data from them. If there are no acceptance criteria, stop and tell me.
2. Run wopee_setup_check. If the project's app URL is not the app above, stop and ask me.
3. In Wopee.io, add the work item as one user story named "ADO-42 <title>", with one test case per acceptance criterion named "ADO-42 AC<n>: <title>", where the title is 2 to 5 words. Read the USER_STORIES artifact first and keep every existing user story in what you save. In each test case give the objective (quote the criterion), the preconditions, the steps and the expected result, with the exact values from the work item. Write what the work item asks for, not what the app does today. Do not write a URL into a test case.
4. Start the runs with wopee_dispatch_agent, then call wopee_wait_for_execution again until every run has a verdict. Never report a verdict before the run has one.
5. Add one comment with wit_work_item_comment_write (action add, format Markdown): the first line "Wopee.io results for ADO-42", the count ("2 of 3 acceptance criteria passed"), a table with the criterion, the verdict and one sentence on what you saw, and the run links (runUrl). Do not paste a screenshotUrl.
6. Set the tags and the state with wit_work_item_write (action update): System.Tags is one string with the tags separated by semicolons, so send every existing tag plus wopee-failed or wopee-passed, without the other of the two. Set System.State to "QA failed" or "QA passed". If the state does not exist, leave the state and say so in the comment.
7. For every failed test case, file a child Bug with wit_work_item_write (action add_child, workItemType Bug, parentId 42): the title, and as the description the repro steps, the failed criterion, expected versus actual, the run link (runUrl) and the failing step its screenshot shows.

Do not close the work item. A run that ended INCOMPLETE or was flagged by a verdict gate is not a pass: report it as it is.
```

With these steps saved as a skill or a rule in your repository, one sentence is enough:

```text
Test Azure Boards work item 42 with Wopee.io and post the result on the work item.
```

!!! note "Why the key is ADO-42"

    Azure Boards numbers work items across the whole organization and shows only the number. The prefix `ADO-` keeps the tests easy to find in Commander and in a re-run. Use any prefix you like, but keep it the same every time.

## The tool chain

Azure DevOps tool names are the server's names as of 21 Dec 2026. Most tools take an `action` parameter.

| Step | Server | Tool | What happens |
| --- | --- | --- | --- |
| 1 | Azure DevOps | `wit_work_item` (`get`) | Reads the title, description, acceptance criteria, state, tags and revision |
| 2 | Wopee.io | `wopee_setup_check` | Names the project and its app URL |
| 3 | Wopee.io | `wopee_fetch_analysis_suites`, `wopee_fetch_artifact` (`USER_STORIES`), `wopee_update_artifact` (`USER_STORIES`) | Adds the work item as one user story with one test case per criterion, and keeps the existing stories |
| 4 | Wopee.io | `wopee_dispatch_agent`, then `wopee_wait_for_execution` | Starts the runs and waits for every verdict, see [Wait for the results](index.md#wait-for-the-results) |
| 5 | Azure DevOps | `wit_work_item_comment_write` (`add`) | Adds the results comment |
| 6 | Azure DevOps | `wit_work_item_write` (`update`) | Sets the full tag list and the state in one JSON Patch |
| 7 | Azure DevOps | `wit_work_item_write` (`add_child`) | Files a Bug per failed criterion as a child of the work item |

Other tools on the way: `wit_work_item` (`list_comments`) lists the comments, `wit_work_item_comment_write` (`update`) edits one, and `wit_work_item_link_write` (`link`) links two existing work items, for example a Bug that already exists.

The update in step 6 is a JSON Patch:

```json
[
  { "op": "test", "path": "/rev", "value": 7 },
  { "op": "add", "path": "/fields/System.Tags", "value": "checkout; wopee-failed" },
  { "op": "add", "path": "/fields/System.State", "value": "QA failed" }
]
```

The `test` on `/rev` is optional: with the revision from step 1, Azure DevOps rejects the update if someone changed the work item in between.

## Comment template

`wit_work_item_comment_write` takes Markdown by default:

```markdown
Wopee.io results for ADO-42

**Wopee.io: 2 of 3 acceptance criteria passed**

Tested on https://staging.example.com.

| Acceptance criterion | Verdict | What the agent saw |
| --- | --- | --- |
| AC1: Under $25 of food, no 20% promotion | Failed | With $24.94 of food the row "20% OFF orders over $25" took $4.99 off; the total showed $24.44, not $29.43 |
| AC2: Over $25 of food, 20% off the food | Passed | With $28.94 of food the row showed -$5.79 and the total $27.64 |
| AC3: One dish, no promotion | Passed | With $12.95 of food no promotion row appeared and the total was $17.44 |

Runs in Commander: [AC1](https://cmd.wopee.io/...), [AC2](https://cmd.wopee.io/...), [AC3](https://cmd.wopee.io/...)
Bug: #43
```

The rules are the [same for every tracker](index.md#comment-template): the count first, one row per criterion, the run link, no `screenshotUrl`, one new comment per round.

!!! warning "No hidden marker on Azure Boards"

    The comment tool escapes `<`, `>` and `&` in Markdown text before it posts the comment (version 2.11.1). An HTML comment such as `<!-- wopee-results -->`, which the GitHub recipe uses, would show as text. That is why the first line is a visible "Wopee.io results for ADO-42". To edit the last results comment instead of adding a new one, the agent finds it by that line with `wit_work_item` (`list_comments`) and changes it with `wit_work_item_comment_write` (`update`, with the `commentId`). Not verified: how Azure Boards shows a table and links posted this way, and whether an `&` in a run link survives the escaping.

## States and tags

| Result | Tag | State |
| --- | --- | --- |
| Every run `PASSED` | `wopee-passed` | "QA passed" |
| Anything else | `wopee-failed` | "QA failed" |

- **Tags are one field.** `System.Tags` holds every tag in one string, separated by semicolons. The agent reads it first, removes the other result tag, adds the new one and writes the whole string. Tags are created the first time they are used. (Not verified: whether `add` on `System.Tags` replaces the list or adds to it. Writing the full list is right in both cases.)
- **States need an inherited process.** You cannot change the default Agile process. An organization admin (Project Collection Administrators) creates an inherited process: **Organization settings**, **Process**, the Agile process, **Create inherited process**. Then, in the inherited process, open **User Story**, **States**, **New state**, and move the project to the inherited process.
- **Pick the state categories.** "Ready for QA" and "QA failed" fit the **In Progress** category. Put "QA passed" in **Resolved**, so that it does not close the story: a person moves it to Closed. Only one state can be in the Completed category.
- **Update the board.** A new state needs a board column. A team admin maps it in the board settings.
- **The agent stops at "QA passed".** It does not close the work item unless you ask.

## Bugs as child work items

For a criterion that did not pass, the agent files a Bug with `wit_work_item_write` (`action: add_child`, `workItemType: "Bug"`, `parentId` the work item under test). For a Bug, the tool writes the description into the **Repro Steps** field (`Microsoft.VSTS.TCM.ReproSteps`) and links the Bug as a child. The description holds the repro steps, the failed criterion, expected versus actual, the run link and the failing step its screenshot shows. `add_child` takes a title, a description, an area path and an iteration path; to tag the Bug as well, the agent updates it afterwards with `wit_work_item_write` (`update`).

An existing Bug is linked with `wit_work_item_link_write` (`action: link`, `type: "child"` or `"parent"`).

## Attach a screenshot

The server has two tools for files:

1. `wit_work_item_attachment_upload` takes `fileName` and `content`, the file as base64, and returns an attachment URL. The remote server takes up to 20 MB.
2. `wit_work_item_attachment_link` adds that URL to the work item, with an optional `comment`.

The file must pass through the agent's context as base64, so keep it small (a cropped JPEG of a few tens of KB) or skip it and rely on the run link. A script that downloads the `screenshotUrl` and uploads it with the [Attachments REST API](https://learn.microsoft.com/en-us/rest/api/azure/devops/wit/attachments/create){: target="\_blank"} and the same token keeps the file out of the context. Not verified: both ways in a real run.

## Re-run by work item

After the fix is deployed:

```text
Re-test Azure Boards work item 42 with Wopee.io and post the result on the work item.
```

The agent finds the user story whose name starts with `ADO-42`, runs its test cases again, adds a new results comment, swaps the tag and moves the state. Details: [Re-run by ticket key](index.md#re-run-by-ticket-key).

## Azure Test Plans

The loop writes to the work item only: a comment, a tag, a state and child Bugs. It does not create test cases, suites or runs in Azure Test Plans. The server has `testplan_*` tools for that, and authoring test plans needs the Basic + Test Plans access level. This recipe does not use them.

## Limits and access

- **Token scope.** A token with **Work Items: Read & write** for one organization is enough for the work item tools. Set a short expiry. A 401 or 403 usually means the token expired or has no access to the project.
- **Remote server and Microsoft accounts.** The remote server needs an organization backed by Microsoft Entra. With an organization of a personal Microsoft account, use the local server.
- **Read-only mode blocks the loop.** The header `X-MCP-Readonly: true` on the remote server blocks every write, including the comment.
- **Untrusted content.** Microsoft warns that work item text can carry instructions meant for an AI agent. Run the loop on work items from people you trust, and keep the Wopee.io connection to one project.
- **Azure DevOps Server.** Microsoft's MCP server is for Azure DevOps Services. This recipe was not run with Azure DevOps Server.
- **Wopee.io limits.** A project accepts one dispatch every 10 seconds, and runs use steps from your plan. See [How test runs work](../index.md#how-test-runs-work).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The agent asks which project to use | Set `ado_mcp_project` for the local server, or name the project in the prompt |
| The acceptance criteria come back empty | The work item type has no Acceptance Criteria field (the Basic process), or the criteria are in the description. Name the field in the prompt |
| The comment shows `&lt;!-- ... --&gt;` | The tool escapes HTML in Markdown. Use a visible first line, see [Comment template](#comment-template) |
| The work item lost its other tags | The agent sent only the new tag. Tell it to send the full `System.Tags` string |
| The state did not change | The state does not exist for this work item type, or the project still uses the default process. See [States and tags](#states-and-tags) |
| The update fails with a revision error | Someone changed the work item after the agent read it. Ask the agent to read it again and retry |
| `PERSONAL_ACCESS_TOKEN is not set or empty` | Start the agent from a terminal where the variable is set. It must hold the base64 of `name:token`, not the raw token |
| Claude Code or Cursor cannot sign in to the remote server | They need a custom Entra app registration. Use the local server instead |
| Codex cannot sign in to the remote server | Not supported today. Use the local server |

Problems on the Wopee.io side: [Issue trackers, Troubleshooting](index.md#troubleshooting).

## Related topics

- [Issue trackers](index.md)
- [Test a GitHub issue](github-issues.md)
- [Let a coding agent drive Wopee.io](../agent-workflows.md)
- [Tools reference](../tools-reference.md)
- [Azure DevOps MCP Server on GitHub](https://github.com/microsoft/azure-devops-mcp){: target="\_blank"}
