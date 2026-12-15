---
title: "Analysis - Inputs"
description: Give Wopee.io your requirements, designs and app crawl data to generate higher-quality test cases. There is no Jira or Figma connector; paste or upload the content.
updated: 8 December 2026
type: Concept
---

# Analysis - Inputs

First go to strategy for test analysis is to use our AI Testing Agent to analyze the application and generate test cases. Apart from crawling, you can also use Jira stories, Figma designs, or any other artifact to generate test cases. Actually, this is a more efficient way to generate test cases, because the AI Testing Agent can use only information from your crawling instruction / prompt and context from collected screenshots and HTML.

## Input Types which will improve quality of your test analysis

### 1. Jira Stories

- **User Stories** - Business requirements and acceptance criteria
- **Bug Reports** - Defect descriptions and reproduction steps
- **Feature Requests** - New functionality specifications
- **Epics** - High-level feature groupings

### 2. Figma Designs

- **UI Mockups** - Visual design specifications
- **Prototypes** - Interactive design flows
- **Design Systems** - Component libraries and patterns
- **Wireframes** - Low-fidelity layout concepts

### 3. Draft Test Cases

- **Manual Test Scripts** - Existing test documentation
- **Test Plans** - Testing strategy documents
- **Bug Reports** - Known issues and edge cases
- **Requirements Documents** - Business specifications

## Examples

### Jira Story Example

**Example Jira Story**:

```
Title: User can send secure messages
Description: As a user, I want to send secure messages to other users so that I can communicate privately.

Acceptance Criteria:
- User can compose a new message
- User can select recipients from contact list
- User can attach files up to 10MB
- User can mark message as urgent
- User receives confirmation when message is sent
- User can view sent message in outbox

Technical Notes:
- Messages are encrypted end-to-end
- File upload supports: PDF, DOC, JPG, PNG
- Maximum 5 recipients per message
```

Step 1: In the [Test Cases](analysis-process.md#legacy-test-cases) step of the analysis, click **Add user story** and enter its name and category.

Step 2: Open the side drawer, pick the new user story as the scope, paste the story's text into **Additional instructions** and click **Generate test cases**.

Step 3: Test case generated:

![Test case generated](../img/concepts/analysis-inputs/tests-generated.webp){ width="1020" height="295" loading="lazy" }

### Figma Frame Example

**Upload Requirements**:

- **Format**: Export your Figma frame as PNG and upload it with **Manual upload**
- **Context**: Include relevant UI states (empty, filled, error)
- **Instructions**: Add all important information for complex interactions into instructions.

### Draft Test Case Example

**Example Test Case Example**:

```
Test Case: TC-001 - User can compose a new message
Preconditions: User is logged in
Steps:
1. Navigate to Messages page
2. Click "Compose" button
3. Fill recipient field with "recipient@example.com"
4. Enter subject line
5. Type message body
6. Click "Send" button
7. Verify message is sent successfully
Expected Result: Message is sent successfully and is visible in outbox
```

## Artifact Mapping Table

Wopee.io has no Jira or Figma connector. Paste stories and documents into Commander as text, and upload designs as exported images. A coding agent with the Atlassian and Wopee.io MCP servers can read a Jira story and test it for you: [Test a Jira ticket](../guides/wopee-mcp/issue-trackers/jira.md).

| Artifact Type        | What Wopee.io Extracts                                    | Affects User Stories        | Affects Tests                  |
| -------------------- | --------------------------------------------------------- | --------------------------- | ------------------------------ |
| **Jira Story**       | Title, description and acceptance criteria you paste      | ✅ Creates/updates stories  | ✅ Generates test scenarios    |
| **Figma Design**     | UI elements and states shown in the exported images       | ✅ Adds visual context      | ✅ Creates visual tests        |
| **Draft Test Case**  | Steps, expected results, preconditions                    | ✅ Validates requirements   | ✅ Generates test code         |
| **Bug Report**       | Issue description, steps to reproduce                     | ✅ Creates regression tests | ✅ Generates negative tests    |
| **Requirements Doc** | Business rules, constraints, workflows                    | ✅ Creates user stories     | ✅ Generates integration tests |

## Best Practices

### ✅ Do

- **Provide context** - Add descriptions to all artifacts
- **Use consistent naming** - Standardize artifact IDs
- **Include multiple states** - Upload different UI states
- **Validate extracted data** - Review what Wopee.io extracts
- **Update artifacts** - Keep inputs current with application changes

### ❌ Don't

- **Upload outdated designs** - Ensure artifacts match current state
- **Skip validation** - Always review generated output
- **Ignore conflicts** - Resolve contradictions between sources
- **Forget versioning** - Track changes to artifacts over time
