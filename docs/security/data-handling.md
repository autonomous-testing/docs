---
title: Security and data handling
description: "What Wopee.io accesses when it tests your app, where tests and results are kept, data residency and deletion, AI models and training, bring your own LLM account, test credentials, API keys, roles, MCP access, network paths and compliance status."
type: Reference
updated: 13 December 2026
---

# Security and data handling

This page is for the person who reviews Wopee.io before a team starts to use it. It says what the testing agent touches, where your tests and results are kept, which AI models see your data, and who can access a project. Each section links to the page with the details.

!!! info "For product owners and CTOs"

    The agent sees what a signed-in tester would see, and it records it. Give it a staging environment, a dedicated test account and variables for every secret. What Wopee.io hosts is stored in the EU by default, and your data is never used to train models.

## What this page covers

This page covers the cloud service at [cmd.wopee.io](https://cmd.wopee.io/login){: target="\_blank"}. Dedicated instances, self-hosted runners and on-premise deployments are named where they change the answer. The public overview for security reviews is at [wopee.io/security](https://wopee.io/security/){: target="\_blank"}.

## What Wopee.io accesses { #what-wopee-accesses }

_Also called: scope of access, what the agent sees, data collected._

The testing agent works in a real browser. It clicks, fills in forms and submits them, exactly like a user.

- **It starts at the project URL.** From there it follows the links and redirects of your app, for example to an SSO or payment page, and opens any address a test step names.
- **Only what the internet can reach.** By default the agent runs on Wopee.io's cloud runners, not on your machine. It reaches what a stranger's browser on the internet reaches, and nothing more.
- **Everything it sees is recorded.** Screenshots, video and a trace of each run are kept in the project. Use test data and a test account.
- **It can create real records.** The agent has no built-in rule against orders, payments or sign-ups. It follows the rules you give it. See [Test a live app safely](../first-green-test/test-a-live-app-safely.md).
- **Not your source code.** The Wopee.io MCP server does not read your repository by itself. It sends only the arguments of the tool calls your coding agent makes. The one file it reads is the screenshot (and page HTML) that your agent passes to a visual check.

Point the agent only at apps that you own or have the owner's permission to test. See [Test only apps you own](../guides/test-localhost.md#own-apps-only).

## Where tests and results are kept { #where-data-lives }

_Also called: data flow, data inventory, what is stored where._

| Data                                                                      | Where it is kept                                                                                   |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| User flows, scenarios with their steps and Playwright locators            | The project's GitHub repository. Each analysis has its own branch, and every change is a commit.   |
| Project context, agent skills, test files in the `data` directory         | The same repository, on its default branch.                                                        |
| Run results, screenshots, traces and reports                              | Commander, in the Wopee.io cloud (the trace for 3 days).                                           |
| Complete run logs                                                         | The GitHub Actions run in the project's repository. A headed run usually runs on Wopee.io's runners, and its log is kept in Commander.                                                |
| API key for your own LLM account, if you set one                          | Wopee.io, stored encrypted.                                                                        |
| Project variables, such as the test account                               | Wopee.io. A password variable is masked in Commander and in run logs.                              |
| Saved browser session (`auth.json`)                                       | The `data` directory of the project's repository. Anyone with access to the repository can read it. |
| Files a test downloads                                                    | The run's results in Commander.                                                                    |
| Prompts and page content sent to the model during a run                   | The LLM provider: Wopee.io's, or your own account if you set one.                                  |

Every project gets its own private GitHub repository. Project members get access through the project's GitHub team: see [Get access to the project repository](../ai-agent.md#repository-access). Open the repository with **Repo** in the **More** menu. See [Your tests in your repository](../ai-agent.md#9-your-tests-in-your-repository).

## Data residency, isolation and deletion { #residency-and-deletion }

_Also called: data location, region, retention, tenant separation, offboarding._

- **Residency.** What Wopee.io hosts (Commander, run results, reports and variables) is stored in the EU by default. A custom region or a full on-premise deployment is available. The project repository and its Actions logs are on GitHub, and model calls go to the LLM provider, so their terms apply to that part.
- **Encryption.** Wopee.io's cloud infrastructure uses encryption at rest and in transit.
- **Deletion.** When an engagement ends, all exchanged data is deleted from Wopee.io systems within 30 days, unless otherwise agreed in writing. For a pilot, this means within 30 days of the pilot ending.

| Deployment    | How your data is separated                                    |
| ------------- | ------------------------------------------------------------- |
| Public cloud  | Logical isolation via user permissions and access controls    |
| Private cloud | Dedicated instance with full environment separation           |
| On-premises   | Complete isolation within customer-controlled infrastructure  |

## AI models and your data { #ai-models }

_Also called: LLM, model training, bring your own model, BYO LLM, EU AI Act._

- **No training on your data.** We never train models on your code, test data, or screenshots.
- **No self-learning.** The system does not self-learn or modify model weights from your inputs.
- **What the model receives.** The agents call an LLM provider at runtime with prompts built from your app context. Secrets are sent as variable names, not values: see [Credentials and test accounts](#credentials).
- **Bring your own LLM account.** On request (Enterprise), a project admin can set your own LLM account (Azure OpenAI, Google Vertex AI, Anthropic, or OpenAI), so that model usage stays under your contract.
- **EU AI Act roles.** Under the EU AI Act, Wopee.io is the provider and you are the deployer.

## Credentials and test accounts { #credentials }

_Also called: secrets, passwords, variables, masking, test user._

Give the agent a dedicated test account as project variables, under **More** › **Settings** › **Environment Variables**.

- **The agent receives names, not stored values.** It writes `${TESTING_USERNAME}` and `${TESTING_PASSWORD}`, and the stored value is filled in when the run types it, so the generated sign-in steps keep the variable names. This does not hide what the app itself shows: a user name on the page, a value the app echoes back or an error message can still reach the agent in its next step.
- **Run results record what the app showed.** Reports, assertions in generated tests, step screenshots, video and traces capture the app as it was during the run. If the app displays a value, they can contain it.
- **Passwords are masked.** Commander shows dots for a password variable. When the run types a password, the log shows a mask instead of the value, and the values of password variables are replaced in the run's text logs. Some error messages are not covered, and values shorter than four characters are not replaced. Keys Commander treats as secret, such as `TESTING_PASSWORD` or `ADMIN_PASSWORD`, are masked the same way.
- **Do not type a password into instructions.** If you write it into **Test instructions**, the test generator can copy it into the generated tests, and the tests are stored in the project's repository.
- **Take control is not stored.** What you type in the live browser during **Take control** is not kept for later runs.
- **Saved sessions hold cookies.** A saved browser session (`auth.json`) contains the cookies and local storage of a signed-in browser. Only project admins can upload it, and it is committed to the project's repository, where anyone with access to the repository can read it.
- **Use a limited account.** Not your personal account, not an admin, and with no stored card or real payment method.

Details: [Test an app behind a login](../first-green-test/test-behind-a-login.md).

## Access to your project { #access }

_Also called: roles, permissions, API keys, tokens, MCP consent, least privilege._

**Roles.** A project has members and project admins. Only project admins see **API Keys**, upload a saved session, change the project URL, and change the verdict and agent settings. Members get push access to the project's repository through its GitHub team.

**API keys.** A key works for one project and acts with the rights of the user who created it. It is shown only once. Use one key per person and per place, keep keys out of chats and committed files, and delete a key under **Existing keys** to revoke it. See [Find your API key and project UUID](../guides/api-keys.md).

**AI coding agents and chat clients (MCP).** A client connects with a project API key, or with OAuth through the remote server, which needs no key. With OAuth you pick one project and one access level in Commander:

| Access             | What the client can do                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------- |
| **Read only**      | Read tests and results. Wopee.io refuses runs and changes.                                  |
| **Read and write** | Also start runs and change tests. Only someone who administers the project can choose it.   |

No MCP tool deletes suites, test cases or variables. With **Read and write**, a client can still replace the tests of a suite and their run history: see the warning _Generations that replace your tests_ in the [Tools reference](../guides/wopee-mcp/tools-reference.md). A member disconnects their own client under **More** › **Settings** › **MCP Connections**, and a project admin can disconnect any client in the project. See [Wopee.io MCP server: Security](../guides/wopee-mcp/index.md#security).

## Network paths { #network-paths }

_Also called: firewall, allowlist, VPN, self-hosted runner, on-premise._

| Path                         | How it works                                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------------------------ |
| Cloud                        | Agents run from the Wopee.io cloud and reach your application over the internet.                 |
| IP allowlisting              | Your application stays behind your firewall, and you allow Wopee.io's cloud addresses.           |
| Secure tunnel (Enterprise)   | A VPN or SSH tunnel between the Wopee.io cloud and your internal network.                        |
| Self-hosted runner (Enterprise) | Agents run inside your network. The Wopee.io cloud stays the control plane.                      |

You open Commander in your browser over HTTPS. For the addresses to allowlist, write to [help@wopee.io](mailto:help@wopee.io). For a one-time test of a local app through a tunnel, read [Expose it for a moment](../guides/expose-local-app.md#expose-it-for-a-moment) first. All options: [Enterprise Connectivity](enterprise-connectivity.md).

## Compliance status { #compliance }

_Also called: certifications, SOC 2, ISO 27001, GDPR, DPA, data processing agreement._

- SOC 2 and ISO 27001 are on our roadmap.
- A Data Processing Agreement is available today.
- The agreement is between wopee labs s.r.o. and Wopee.io clients.

## Ask for a security review { #security-review }

_Also called: security questionnaire, vendor assessment, supplier review, contact._

We answer security questionnaires directly. Bring yours.

- **E-mail:** write to [help@wopee.io](mailto:help@wopee.io).
- **Call:** [book a call](https://wopee.io/book-demo/){: target="\_blank"}.
- **Pilot:** we are happy to complete your supplier security questionnaire before the pilot starts. See [Pilot projects](../pilot-projects.md#security-and-data).

## Related topics

- [Enterprise Connectivity](enterprise-connectivity.md)
- [Test a live app safely](../first-green-test/test-a-live-app-safely.md)
- [Test an app behind a login](../first-green-test/test-behind-a-login.md)
- [Find your API key and project UUID](../guides/api-keys.md)
- [Wopee.io MCP server](../guides/wopee-mcp/index.md)
- [Can the agent reach your app?](../guides/test-localhost.md)
- [Verdict Integrity](../concepts/verdict-integrity.md)
- [Pilot projects](../pilot-projects.md)
