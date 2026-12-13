---
title: "Files in tests: upload and download"
description: "Test file upload and download in Wopee.io: where test files live (the data folder of the project repository), the Upload file step, naming a file in a test description, and what the agent can check about a downloaded file."
type: How-to
updated: 13 December 2026
---

# Files in tests: upload and download

Many apps let users attach a file or export one. This page shows how a Wopee.io test uploads a file into your app, and what a test can check when your app starts a download.

## Before you start

- You have a project in [Commander](https://cmd.wopee.io/login) with at least one analysis.
- You have access to the project's GitHub repository. See [Get access to the project repository](../ai-agent.md#repository-access).
- The files are safe to share with everyone who can read that repository. Do not use real customer documents.

## Where test files live { #where-files-live }

_Also called: test data, attachments, fixtures, data directory._

A test can upload only files from the `data` folder of the project's GitHub repository. Commander has no control for attaching a test file to a project or to a test: you add the file on GitHub or with git.

1. Open the project's repository on GitHub.
2. Add the file to the `data` folder on the default branch, for example `data/invoice.pdf`. Create the folder if it does not exist. Subfolders work, for example `data/documents/invoice.pdf`.
3. Commit the change.

**Result:** the next run finds the file. A test refers to it by its path inside `data`: `invoice.pdf` or `documents/invoice.pdf`.

Limits:

- **Only `data`.** A file name that points outside the `data` folder, such as `../config.json`, is refused.
- **Exact name.** Write the name exactly as it is in the repository, with its extension.
- **Type and size.** Wopee.io does not restrict the file type or size. GitHub refuses a single file over 100 MB in the repository.
- **`data/auth.json` is reserved.** That path holds the project's saved browser session. See [Browser local storage](browser-local-storage.md).

## Upload a file in a test { #upload }

_Also called: file upload, attach a file, file input, choose file._

The agent uploads a file by setting it on the page's file input. It does not use the file dialog of the operating system. There are two ways to ask for an upload.

### In an intent-driven test

Name the file in the test's **Description**:

```text
GOAL: A signed-in user attaches an invoice to a new expense.
PASSES WHEN:
- The expense detail lists the attachment "invoice.pdf".
MUST NOT:
- An error message appears at any point.
DATA: Upload the file invoice.pdf. Sign in with ${TESTING_USERNAME} and ${TESTING_PASSWORD}.
```

How to write such a description: [Write test instructions](write-test-instructions.md).

### In a scripted test

1. Open the test and click **Edit**.
2. Click **Add test step** and choose **Upload file** under **Action**.
3. In **Locator**, enter the locator of the file input.
4. In **File name**, enter the path inside `data`, for example `invoice.pdf`. A variable works too, for example `${INVOICE_FILE}`.
5. Click **Save** and run the test.

**Result:** the run sets the file on the input. Add a step after it that checks what your app shows, such as the file name in a list.

## Check a download { #download }

_Also called: file download, export, print to PDF, save as, downloaded file._

When a click starts a download, the agent is told the name and the size of the file, and the file is saved with the run's result files. The agent stays on the page it was on.

A document that your app opens in a new tab, such as a PDF invoice, can end the same way: the headless browser cannot display a PDF, so the tab becomes a download and is closed.

What a test can check:

| Check | Works? |
| --- | --- |
| A download started after the click | Yes |
| The name of the downloaded file | Yes |
| The text or data inside the file | No. The agent cannot read the file |

Write the check as a fact about the file name:

```text
GOAL: A signed-in user exports the order list.
PASSES WHEN:
- Clicking "Export CSV" starts a download of a file whose name ends with ".csv".
```

To prove what the export contains, check the same data on the page before you export it.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| The upload step fails because the file is not found | The file is not in `data` on the default branch, or the name differs. Compare the name in the step with the repository, including capital letters and the extension. |
| _"fileUpload refused: ... resolves outside the test data directory"_ | The file name leaves the `data` folder. Give the path relative to `data`. |
| The upload fails on a file named `${INVOICE_FILE}` | The variable does not exist. Add it under **More** › **Settings** › **Environment Variables**. |
| The agent reports that it cannot read a downloaded document | The test asks for the contents of the file. Change the check to the file name. |

## Related topics

- [Write test instructions](write-test-instructions.md)
- [Tools & Assertions](../concepts/tools-and-assertions.md)
- [Intent-driven and Scripted Tests](../concepts/intent-and-scripted-tests.md)
- [Browser local storage](browser-local-storage.md)
- [Read a run and debug a failure](debug-a-run.md)
