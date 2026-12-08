---
title: Browser local storage
description: "Start Wopee.io runs already signed in with a Playwright storage state file (auth.json): capture it with playwright codegen, upload it at project or analysis level (user story level in the legacy view), the file shape Commander accepts, limits and troubleshooting."
type: How-to
updated: 8 December 2026
---

# Browser local storage

A saved browser session lets the agent start a run already signed in. You capture the cookies and local storage of a signed-in browser into one file, `auth.json`, and upload it to Commander. Use it when the test user cannot sign in with a user name and password alone, for example with SSO or MFA.

When a password login works, use a test account instead: [Test an app behind a login](../first-green-test/test-behind-a-login.md).

## Before you start

- You are a project admin. Only project admins can upload or remove the file.
- [Node.js](https://nodejs.org/){: target="\_blank"} is installed on your computer, to run Playwright.
- You have a test user you can sign in with by hand. Do not capture your personal account.

## How it works { #how-it-works }

_Also called: storage state, auth.json, saved session, cookies, logged-in state._

1. You capture a Playwright storage state file. It holds the cookies and the local storage of a signed-in browser.
2. You upload it in Commander. Commander commits it to the project's GitHub repository.
3. Every run, a crawl or a test, gets the file before it opens your app. The cookies are set in the browser, and the local storage values are set for each origin named in the file.

The file can exist at three levels. The most specific one wins, and it replaces the others as a whole file: nothing is merged.

| Level | Applies to | Stored as |
| --- | --- | --- |
| User story | The tests of one user story. Upload it in the legacy analysis view | `data/US00x/auth.json` on the analysis branch |
| Analysis | One analysis | `data/auth.json` on the analysis branch |
| Project | Every analysis and run | `data/auth.json` on the default branch |

## Capture the file { #capture }

1. In a terminal, run Playwright's code generator with the address of your app:

    ```bash
    npx playwright codegen --save-storage=auth.json https://app.example.com
    ```

2. A browser opens. Sign in as the test user.
3. Close the browser.

**Result:** `auth.json` is in the current folder.

To check it, open the app with the saved session:

```bash
npx playwright codegen --load-storage=auth.json https://app.example.com
```

The app should open already signed in.

## Upload the file { #upload }

### Project level

1. Open the project and go to **More** › **Settings** › **Authentication**.
2. Under **Authentication (auth.json)**, choose the file and click **Upload**.

**Result:** the **Project** chip shows _uploaded_ with the date. Every run in the project now starts with this session.

### Analysis level

1. Open the analysis. In **Variables & Knowledge**, click **Edit** next to the variables.
2. Expand **Authentication (auth.json)**, choose the file and click **Upload**.

**Result:** the **Analysis** chip shows _uploaded_ with the date. Runs of this analysis use this file instead of the project's.

### User story level

The upload for one user story is in the [legacy analysis view](../concepts/analysis-process.md#legacy-test-cases): in **4. Test Cases**, click the pencil icon of the user story and expand **Authentication (auth.json)**.

### Which file a run uses

The chips above the upload field list each level with _uploaded_ and a date, or _none_. When several levels have a file, the run uses the most specific one. Hover a chip to see the path of the file.

**Remove** deletes the file of that level. The agent then falls back to the next level, or runs without a saved session.

You can also commit the file to the repository by hand, at the path and branch from the table in [How it works](#how-it-works). It then shows in the matching chip.

## The file shape { #file-shape }

Commander accepts only a Playwright storage state: a JSON object with a `cookies` array, an `origins` array, or both. This is the file `--save-storage` writes, so you normally do not edit it.

```json
{
  "cookies": [
    {
      "name": "session_id",
      "value": "abc123",
      "domain": "app.example.com",
      "path": "/",
      "expires": 1798761600,
      "httpOnly": true,
      "secure": true,
      "sameSite": "Lax"
    }
  ],
  "origins": [
    {
      "origin": "https://app.example.com",
      "localStorage": [
        { "name": "access_token", "value": "eyJhbGciOi..." },
        { "name": "theme", "value": "dark" }
      ]
    }
  ]
}
```

A file with local storage at the top level, such as `{"localStorage": {"theme": "dark"}}`, is rejected as not a valid Playwright storage state. Put local storage values under `origins`, one entry per origin, each value as a `name` and `value` pair.

## Limits { #limits }

- **Sessions expire.** When your app's session ends, runs land on the sign-in page again. Capture a new file and upload it: it replaces the old one.
- **Cookies and local storage only.** Session storage is not part of a Playwright storage state, so it is not restored.
- **The origin must match.** Local storage is set only for the exact `origin` in the file, including `https://` and the port.
- **The sign-in page is skipped.** Tests that check the sign-in itself need a test account as [variables](../first-green-test/test-behind-a-login.md#add-a-test-account).
- **The file is a secret.** It holds live session cookies and tokens and is committed to the project repository. Everyone who can read the repository can use the session. Capture it with a test user only.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| The upload shows an error about an invalid Playwright storage state | The file is not a JSON object with `cookies` or `origins` arrays. Capture it again with `--save-storage`. See [The file shape](#file-shape). |
| The file input and **Upload** are missing | You are not a project admin. Commander shows _Only project admins can change this setting._ |
| The analysis-level upload is disabled | Commander shows _Available once the analysis has an identifier._ Upload the file at project level instead. |
| Runs still open the sign-in page | The session expired, or a more specific level has an older file. Check the dates on the chips, then capture and upload a new file at the most specific level that has one. |
| Cookies work but the app looks signed out | The app keeps its token in local storage and the `origin` in the file differs from the address the test opens. Capture the file on the same address. |
| You are not sure the file was used | Open the run's **Logs** and search for _Auth storage state_. The line names the level the file came from. |

## Related topics

- [Test an app behind a login](../first-green-test/test-behind-a-login.md)
- [Analysis process](../concepts/analysis-process.md)
- [HTTP Request Tool](http-tools.md)
- [Read a run and debug a failure](debug-a-run.md)
