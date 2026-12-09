---
title: HTTP Request Tool
description: "Call an API from inside a Wopee.io test with an HTTP request step: the Url and Options JSON fields, which hosts a request may reach, keeping a token from the response with captureHeaders and captureBody, limits and troubleshooting."
type: How-to
updated: 8 December 2026
---

# HTTP Request Tool

An **HTTP request** step calls an API from inside a test. Use it to prepare test data before the UI part of a test, to sign in through your login API, or to read back what the UI saved.

## Before you start

- You have a test in [Commander](https://cmd.wopee.io/login) that you can edit.
- You know the address of the API, the method and the body it expects.
- Secrets the request needs, such as an API key, are set as variables under **More** › **Settings** › **Environment Variables**.

## How it works { #how-it-works }

_Also called: API call, API testing, REST request, fetch, backend check._

An HTTP request is a step of a test, next to clicks and checks. It has two fields:

| Field | What goes in |
| --- | --- |
| **Url** | The full address, starting with `http://` or `https://` |
| **Options JSON** | The request options as JSON: `method`, `headers`, `body`. They follow the standard [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/RequestInit){: target="\_blank"} options of `fetch` |

When the step runs, the test runner sends the request and the agent gets the response: the status, the headers and the body. The agent uses them for the checks the test asks for.

By default, three rules decide what a request may do:

- **Only a test with an HTTP request step can send requests.** In a test without such a step, the agent is refused and told to use the app's UI. Writing "call the API" in a description is not enough.
- **Only two kinds of hosts can be reached.** Any host on the app's domain (for `app.example.com`, also `api.example.com`), and the exact host of an HTTP request step in the same test. So your API can live on another domain, as long as a step names its address. A request to any other host is refused.
- **Credentials in the response stay hidden.** The values of headers such as `Set-Cookie`, `Authorization` and `X-Auth-Token` come back to the agent as `[redacted]`. To use such a value later, [capture it](#captures).

`${NAME}` variables are filled in inside **Url** and **Options JSON**, so a request can send `${TESTING_USERNAME}` or an API key without the value being written in the test.

## Add an HTTP request step { #add-a-step }

1. Open the test and click **Edit**.
2. Click **Add test step** and choose **HTTP request** under **Action**.
3. Enter the address in **Url**.
4. Replace the example in **Options JSON** with your options. `body` is a string, so JSON inside it is escaped.
5. Click **Save** and run the test.

**Result:** the run sends the request at that point of the test.

## Keep a value from the response { #captures }

_Also called: token, bearer token, session cookie, pass a value to the next step, chain requests._

Two extra options in **Options JSON** keep a value from the response under a name:

| Option | Keeps | Example |
| --- | --- | --- |
| `captureHeaders` | A response header | `{"x-auth-token": "AUTH_TOKEN"}` |
| `captureHeaders` with `set-cookie:<cookie>` | The value of one cookie | `{"set-cookie:session": "SESSION"}` |
| `captureBody` | A field of a JSON body, by its dotted path | `{"data.token": "ACCESS_TOKEN"}` |

Later steps of the same run use the value as `${AUTH_TOKEN}`: in a header of the next request, in an **Add cookie** step, in a field or in an address. The agent learns the name and the length of the value, not the value itself. A captured value shorter than four characters is not masked in the response text the step shows.

A capture name is written in capitals, digits and underscores, starts with a letter and is 2 to 41 characters long. It must differ from the names of your variables.

## Example: sign in through the API { #example }

The first step signs in and keeps the token. **Url**: `https://api.example.com/login`. **Options JSON**:

```json
{
  "method": "POST",
  "headers": { "Content-Type": "application/json" },
  "body": "{\"email\": \"${TESTING_USERNAME}\", \"password\": \"${TESTING_PASSWORD}\"}",
  "captureBody": { "data.token": "AUTH_TOKEN" }
}
```

A later step reads the orders of that user. **Url**: `https://api.example.com/orders`. **Options JSON**:

```json
{
  "method": "GET",
  "headers": { "Authorization": "Bearer ${AUTH_TOKEN}" }
}
```

`api.example.com` is not the app's own domain, but both steps name it, so the requests are allowed.

## Limits { #limits }

- **The request does not come from the browser.** The test runner sends it, so it carries no cookies of the browser session, and a cookie in the response does not sign the browser in. Capture the cookie and set it with an **Add cookie** step.
- **Redirects.** Up to 5 redirects are followed. Each one must lead to an allowed host. A redirect to another host is not followed, and the agent gets the redirect response with the reason.
- **Captured values last for one run.** A test cannot hand them to another test.
- **Body captures need JSON.** `captureBody` reads only a JSON response, and only a text or a number at the given path.
- **Project variables that widen the rules.** A project variable `WOPEE_ALLOW_HTTP_REQUEST_ACTION` set to `true` lets the agent send requests in every test, even without an HTTP request step. `WOPEE_HTTP_ALLOWED_HOSTS` takes a comma-separated list of extra hosts or domains, for example `api.partner.com,payments.example.net`. Add them under **More** › **Settings** › **Environment Variables**, and only when your tests need it.
- **Reachability.** The runner must be able to reach the API. An API on `localhost` or inside your network is not reachable from the cloud. See [Can the agent reach your app?](test-localhost.md).

## Troubleshooting

| Message in the run | Cause and fix |
| --- | --- |
| _"httpRequest is not available in this run"_ | The test has no HTTP request step. Add one, see [Add an HTTP request step](#add-a-step), or set the project variable from [Limits](#limits). |
| _"httpRequest refused: ... is not the site under test"_ | The host is neither on the app's domain nor the host of an HTTP request step in this test. Add a step that names this address, or add the host to `WOPEE_HTTP_ALLOWED_HOSTS`. |
| _"is not an absolute URL"_ | **Url** has no `https://`, or a variable in it was not filled in. Check that the variable exists. |
| _"Invalid options JSON string for HTTP request action"_ | **Options JSON** is not valid JSON. Check quotes and commas, and escape the JSON inside `body`. |
| _"NOT captured: the response has no ..."_ | The header, cookie or body path is not in the response. Check the name and, for `captureBody`, that the response is JSON. |
| _"is a configured variable"_ | The capture name is already the name of a variable. Choose another name. |
| The API rejects a request that sends `${API_KEY}` | The variable does not exist, so the text `${API_KEY}` was sent as written. Add it under **More** › **Settings** › **Environment Variables**. |

## Related topics

- [Tools & Assertions](../concepts/tools-and-assertions.md)
- [Log in through your API](../first-green-test/test-behind-a-login.md#api-login)
- [Variables](../concepts/intent-and-scripted-tests.md#variables)
- [Browser local storage](browser-local-storage.md)
- [Read a run and debug a failure](debug-a-run.md)
