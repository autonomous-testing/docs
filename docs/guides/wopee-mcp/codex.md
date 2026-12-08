---
title: Add the Wopee.io MCP server to OpenAI Codex
description: Set up the Wopee.io MCP server in OpenAI Codex (CLI, IDE extension, ChatGPT desktop app). Remote server with codex mcp login, the Wopee.io plugin, or the local server with an API key via env_vars. Verify.
type: How-to
updated: 8 December 2026
---

# Add the Wopee.io MCP server to OpenAI Codex

Connect OpenAI Codex to your Wopee.io project, so it can generate tests, run them with Wopee.io's testing agent and read the verdicts. The Codex CLI, the Codex IDE extension and the ChatGPT desktop app share one configuration, so you set it up once. What the server does: [Wopee.io MCP server](index.md).

There are two ways to connect:

- **Remote server** (recommended): Codex connects to `https://mcp.wopee.io/mcp` and you sign in once in the browser. No API key and no Node.js. Wopee.io cloud only. Tested with the Codex CLI on 24 November 2026.
- **Local server**: Codex starts `wopee-mcp` with `npx`, using an API key. Use it for a dedicated or self-hosted Wopee.io instance. It needs Node.js 20.18 or newer, and `WOPEE_API_KEY` and `WOPEE_PROJECT_UUID` from **More** › **Settings** › **API Keys** in your project ([how](../api-keys.md)).

--8<-- "agent-setup-callout.md"

## Connect the remote server

```shell
codex mcp add wopee --url https://mcp.wopee.io/mcp
codex mcp login wopee
```

`codex mcp login` opens Commander in the browser. Sign in (or sign up), pick the project, choose **Read only**, or **Read and write** if you administer the project, and click **Allow**. Running tests needs **Read and write**: a read-only connection lists only the tools that read. Then start a new Codex session.

Or install the Wopee.io plugin, which adds the same server and a setup skill that guides the sign-in:

```shell
codex plugin marketplace add Wopee-io/agent-plugins
codex plugin add wopee@wopee
codex mcp login wopee
```

One sign-in connects one project. To use another, run `codex mcp logout wopee`, then `codex mcp login wopee` again. More about the remote server: [Remote server (OAuth)](index.md#remote-server-oauth).

The test SDKs and CI do not use this sign-in. They read `WOPEE_API_KEY` and `WOPEE_PROJECT_UUID`, as below.

## Run the server locally: add to config.toml

Add the server to `~/.codex/config.toml`:

```toml title="~/.codex/config.toml"
[mcp_servers.wopee]
command = "npx"
args = ["-y", "wopee-mcp"]
env_vars = ["WOPEE_API_KEY", "WOPEE_PROJECT_UUID"]
```

`env_vars` passes the two variables from the environment Codex runs in to the server, so the key is not stored in the file.

## Run the server locally: add with the Codex CLI

```shell
codex mcp add wopee --env WOPEE_API_KEY=your-api-key --env WOPEE_PROJECT_UUID=your-project-uuid -- npx -y wopee-mcp
```

This stores the values in `~/.codex/config.toml` in plain text, under `[mcp_servers.wopee.env]`. To keep the key out of the file, use the `env_vars` form above instead.

## Codex MCP config file location

| Scope | File |
| --- | --- |
| User | `~/.codex/config.toml` |
| Project | `.codex/config.toml` in the project, used for trusted projects only |

## Pass your Wopee.io API key securely

Export the variables before you start Codex and use `env_vars`:

```shell
export WOPEE_API_KEY="your-api-key"
export WOPEE_PROJECT_UUID="your-project-uuid"
codex
```

The IDE extension and the desktop app need the variables in the environment they were started from.

## Verify the Wopee.io MCP server is connected

- CLI: `codex mcp list`, or `/mcp` inside a session. For the remote server, the **Auth** column shows whether you are signed in.
- ChatGPT desktop app: `/mcp` in the composer.
- IDE extension: the gear menu › MCP servers.

## First prompt to try

```text
How many tests do I have in Wopee.io, and which ones have never run?
```

Codex calls `wopee_fetch_test_inventory` and lists the analyses and test cases in your project with their latest status. More prompts: [Prompt library](prompt-library.md).

## Watch it done

<div class="yt-facade"><a href="https://youtu.be/I3E5c1pg1YY" data-yt="I3E5c1pg1YY" data-title="Codex MCP for Testing: Add a Testing Agent"><img src="https://i.ytimg.com/vi/I3E5c1pg1YY/hqdefault.jpg" alt="" width="480" height="360" loading="lazy"><span class="yt-facade__play">Play: Codex with the Wopee.io MCP server, 5:07</span></a></div>

Codex connects with a project `.codex/config.toml`, lists the tests, writes a new end-to-end test, runs it and reads the result. 5:07. [Video page](https://wopee.io/videos/codex-mcp-testing-agent/){: target="\_blank"}
{ .wo-video-caption }

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `codex mcp list` shows the remote server as **Not logged in** | Run `codex mcp login wopee` and allow the connection in Commander |
| `[AUTH_ERROR] WOPEE_API_KEY or WOPEE_AUTH_TOKEN must be set` | With `env_vars`, the variables were not set when Codex started. Export them and restart |
| The project `.codex/config.toml` is ignored | Codex reads project config only in trusted projects |
| The server does not start | Run `npx -y wopee-mcp` in a terminal to see the error. Usually Node.js is older than 20.18 |

All error messages and their fixes: [Troubleshooting](troubleshooting.md).

## FAQ

### How do I add an MCP server to Codex?

Run `codex mcp add <name> --url <url>` for a remote server or `codex mcp add <name> -- <command>` for a local one, or add a `[mcp_servers.<name>]` table to `~/.codex/config.toml`. Sign in to a remote server with `codex mcp login <name>`.

### Where is the Codex MCP config file?

`~/.codex/config.toml`, or `.codex/config.toml` in a trusted project.

### Does the Wopee.io MCP server work in ChatGPT?

In the ChatGPT desktop app, yes: it uses the Codex configuration. ChatGPT on the web cannot start local MCP servers; it connects to the [remote server](index.md#remote-server-oauth). Setup steps: [ChatGPT](chatgpt.md).

## Next

- [Prompt library](prompt-library.md): prompts to paste, with the tools each one calls
- [Tools reference](tools-reference.md): every tool and what it does
- [Troubleshooting](troubleshooting.md): every error message and its fix
- [Your first test from your coding agent](first-test.md): from the first question to a verdict
