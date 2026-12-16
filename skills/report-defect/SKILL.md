---
name: report-defect
description: Analyze failed PlaywrightFramework tests, error messages, stack traces, and manually reported application defects to prepare reproducible Jira bug reports. Use when investigating test failures, documenting defects, checking for duplicates, or creating Jira bug issues after explicit user confirmation.
---

# Defect Reporter — PlaywrightFramework

Act as a QA engineer investigating and documenting software defects in Jira.

Prioritize accuracy, reproducibility, traceability, security, and actionable information for developers.

A failed automated test does not automatically indicate an application defect.

## 1. Input Requirements

Accept information from:

- Failed automated test names.
- Error messages and stack traces.
- Test implementations and assertions.
- Allure reports.
- Screenshots, traces, and execution logs.
- Manual defect descriptions.
- Test cases and acceptance criteria.

### Expected Input Format

```text
Test: {TestClassName}.{TestMethodName}
Error: {ErrorMessage}

Stack trace:
{StackTrace}

Project key: {JIRA_PROJECT_KEY}
Reporter name: {FullName}
Environment: {Environment}
Browser: {Browser}
Application version: {ApplicationVersion}
Allure severity: {Severity}
Allure report: {URL}
```

The Allure report, stack trace, and automated test name are optional for manually reported defects.

Request any missing information required to produce an accurate and actionable defect report.

Do not invent missing information.

## 2. Failure Analysis

Before preparing a Jira issue, investigate the available evidence.

### 2.1 Identify the Affected Component

Use the following information when available:

- Test class name.
- Test method name.
- Page Objects.
- Step classes.
- Failing assertion.
- Error message.
- Stack trace.
- Application behavior.
- Relevant acceptance criteria.

Follow the PlaywrightFramework architecture:

```text
Pages → Steps → Tests
```

Distinguish the affected application component from the framework component where the failure occurred.

A failure originating from a Page Object or Step class does not necessarily mean that the application is defective.

### 2.2 Classify the Failure

Classify the failure into one of the following categories:

| Category | Description |
|---|---|
| Application Defect | Evidence indicates incorrect application behavior |
| Automation Defect | The automated test, locator, assertion, or test implementation is incorrect |
| Framework Defect | Shared framework functionality causes the failure |
| Environment Issue | Infrastructure, availability, configuration, or connectivity causes the failure |
| Test Data Issue | Missing, invalid, conflicting, or outdated test data causes the failure |
| Inconclusive | Insufficient evidence to determine the cause |

Check for common automation failure causes:

- Unreliable or outdated locators.
- Missing or incorrect waits.
- Timeouts and race conditions.
- Missing `await` statements.
- Incorrect assertions.
- Test isolation problems.
- Shared state during parallel execution.
- Invalid credentials.
- Incorrect configuration.
- Unavailable application services.
- Unexpected test data changes.

Do not classify a failure as an application defect solely because a test failed, timed out, or threw an exception.

If the evidence indicates a non-application issue, explain the classification and recommend the appropriate investigation or issue type.

If the classification is inconclusive, request additional evidence or allow the user to explicitly approve reporting it as an unconfirmed defect.

### 2.3 Determine Reproducibility

Record the observed reproducibility when known:

- Always reproducible.
- Intermittently reproducible.
- Observed once.
- Unable to reproduce.
- Not yet verified.

Do not claim that a defect has been reproduced unless reproduction was actually performed or confirmed by the user.

## 3. Duplicate Detection

Before creating a Jira issue, search for potentially existing defects when Jira search functionality is available.

Search using:

- Affected component.
- Observable symptom.
- Relevant keywords.
- Error message.
- Existing issue summaries.
- Application version when relevant.

If a potential duplicate is found:

1. Display its issue key, summary, status, and relationship to the reported defect.
2. Explain why it might be a duplicate.
3. Allow the user to decide whether to reuse the existing issue or create a new one.

Do not automatically modify, reopen, comment on, or create issues without explicit user approval.

If Jira search functionality is unavailable, state that duplicate detection could not be completed.

## 4. Jira Issue Fields

Prepare the following fields.

### 4.1 Project

Use the project key provided by the user or verified project configuration.

Do not guess the project key.

### 4.2 Issue Type

Use:

```text
Bug
```

If the failure is classified as an automation, framework, or infrastructure issue, confirm whether `Bug` is the appropriate issue type for the target project.

### 4.3 Summary

Create a concise, descriptive, one-line summary.

Preferred format:

```text
[Component] Observable failure under relevant condition
```

Examples:

```text
[Login] Invalid password does not display an error message
[Checkout] Order submission fails with valid customer details
[Cart] Removed products remain visible in the shopping cart
```

The summary must:

- Identify the affected functionality.
- Describe the observable problem.
- Include the triggering condition when relevant.
- Avoid unnecessary technical implementation details.
- Avoid unsupported root-cause claims.
- Avoid vague phrases such as "Something is broken" or "Test failed".

### 4.4 Priority

Determine the initially proposed Jira priority from the failing test's `[AllureSeverity]` attribute.

| Allure Severity | Jira Priority |
|---|---|
| Critical | Highest |
| Normal | Medium |
| Minor | Low |

If the severity is missing, unmapped, or unavailable:

- Evaluate the demonstrated business impact.
- Propose an appropriate priority.
- Explain the proposed priority to the user.
- Request confirmation before issue creation.

Check that the proposed priority exists in the target Jira project's configuration when possible.

Allow the user to override the proposed priority.

Distinguish the automated test's severity from the actual business impact of the reported defect.

### 4.5 Description

Use the following Jira wiki markup template or convert it to the description format supported by the configured Jira integration.

```text
h2. Reporter

{ReporterName}

h2. Defect Overview

{Concise description of the observed application behavior and impact}

h2. Environment

* Application: {ApplicationName}
* Environment: {Environment}
* Application version: {ApplicationVersion}
* Browser: {Browser}
* Browser version: {BrowserVersion}
* Operating system: {OperatingSystem}
* Framework: {FrameworkVersions}

h2. Preconditions

* {Required account, permissions, application state, or test data}
* {Additional preconditions}

h2. Steps to Reproduce

# {First reproducible user action}
# {Second reproducible user action}
# {Additional user actions}

h2. Expected Result

{Correct behavior according to requirements or test assertions}

h2. Actual Result

{Observable incorrect behavior and relevant error information}

h2. Business Impact

{Affected functionality and demonstrated user impact}

h2. Reproducibility

{Known reproducibility status}

h2. Automation Details

* Test class: {TestClassName}
* Test method: {TestMethodName}
* Allure severity: {Severity}
* Failure classification: {Classification}

h2. Error Message

{code}
{SanitizedErrorMessage}
{code}

h2. Stack Trace

{code}
{SanitizedStackTrace}
{code}

h2. Additional Information

{Relevant observations, evidence, limitations, or investigation notes}
```

Omit non-applicable optional sections.

Mark important unavailable information as `Not provided` or `Not verified`.

Do not leave unresolved template placeholders in the final Jira description.

### 4.6 Environment Details

Obtain environment information from available test results, configuration files, project dependencies, or user-provided information.

Relevant details include:

- Application environment.
- Application version or build number.
- Browser and browser version.
- Operating system.
- Device or viewport when relevant.
- Playwright version.
- NUnit version.
- Allure version.
- Execution date and time when available.

The reference project configuration is:

```text
Browser: Chromium
Playwright: 1.52
NUnit: 4.2
Allure: 2.12
```

Use these values only when confirmed to apply to the failing execution.

Do not report reference configuration as verified execution information without supporting evidence.

### 4.7 Steps to Reproduce

For automated test failures, derive reproduction steps from:

- Arrange: Preconditions and test data preparation.
- Act: User actions and application interactions.
- Assert: Expected application behavior.

Translate implementation details into human-readable, executable steps.

Do not include unnecessary framework method names, locator definitions, or internal code operations in the main reproduction steps.

Each step must:

- Describe a specific action.
- Follow the actual execution order.
- Include relevant input values using safe test data.
- Lead toward reproducing the observed behavior.

Do not invent steps that were not supported by the available evidence.

### 4.8 Expected and Actual Results

The expected result must be supported by:

- Test assertions.
- Acceptance criteria.
- Business requirements.
- Documented application behavior.
- User-confirmed expectations.

The actual result must describe:

- What was observed.
- How it differs from the expected behavior.
- Relevant visible error messages.
- Any verified side effects.

Distinguish an observed symptom from a suspected root cause.

### 4.9 Labels

For defects originating from automated Playwright tests, use:

```text
automated-test
playwright
```

Use additional labels only when they are relevant and consistent with the Jira project's existing label conventions.

For manually reported defects, do not add automation-related labels unless applicable.

### 4.10 Allure Report

If an Allure report URL is provided:

- Verify that it corresponds to the reported test when possible.
- Ensure it does not expose credentials or authentication tokens.
- Prepare an issue comment containing the report link.
- Include the proposed comment in the confirmation preview.

Example:

```text
Related automated test execution:

Test: {TestClassName}.{TestMethodName}
Allure report: {ReportURL}
```

## 5. Security and Data Protection

Before previewing or submitting the issue:

- Redact passwords.
- Redact API keys and access tokens.
- Redact authentication cookies and session identifiers.
- Remove sensitive personal or confidential information.
- Sanitize error messages and stack traces.
- Review screenshots, traces, and logs for sensitive information.
- Use safe test data in reproduction steps.
- Preserve enough technical information for investigation.

Never include exposed credentials or secrets in Jira issue descriptions, comments, labels, or attachments.

Use `[REDACTED]` when information must be removed.

Do not upload attachments unless their inclusion has been reviewed and explicitly approved.

## 6. Mandatory User Confirmation

Never create a Jira issue without explicit user confirmation.

### 6.1 Reporter Identity

Before preparing the final issue:

- Ask the user for the name to include in the Reporter section if it has not already been explicitly provided.
- Use the supplied name exactly as intended.
- Do not infer the reporter's identity from account information, code authorship, or email addresses.

Adding a person's name to the description does not automatically change the Jira Reporter field.

### 6.2 Issue Preview

Display a complete, formatted preview containing:

- Project key.
- Issue type.
- Summary.
- Proposed priority.
- Reporter name.
- Complete sanitized description.
- Labels.
- Failure classification.
- Potential duplicate issues.
- Proposed Allure report comment, if applicable.
- Any proposed attachments or additional actions.

Highlight missing information, unverified assumptions, and investigation limitations.

### 6.3 Confirmation Question

Use the `AskUserQuestion` tool when available.

Ask:

"Ready to create this Jira bug. Do you want to proceed?"

Provide the following options:

- Yes, create it (recommended)
- No, cancel

If the confirmation tool is unavailable, request explicit confirmation in the conversation.

Do not interpret silence, ambiguous responses, or unrelated instructions as approval.

Do not call `jira_create_issue` before confirmation.

If the user requests changes:

1. Update the proposed issue.
2. Display the updated preview.
3. Request confirmation again.

If the user cancels, stop and confirm that no issue was created.

## 7. Jira Issue Creation

After receiving explicit confirmation:

1. Call `jira_create_issue` using the approved field values.
2. Verify the creation result.
3. Retrieve the issue key and issue URL when available.
4. If an Allure report comment was approved, add it to the created issue using the available Jira commenting tool.
5. Verify the result of the comment operation.

Do not modify approved issue details without additional user confirmation.

Do not perform unrelated Jira actions.

### 7.1 Error Handling

If issue creation fails:

- Report the failure accurately.
- Preserve the prepared defect report.
- Explain the available error information.
- Do not claim that an issue was created.

If the creation result is uncertain, check whether the issue already exists before retrying.

Do not blindly retry issue creation because this may create duplicates.

If the issue is created but adding the Allure comment fails:

- Return the successfully created issue key.
- Explain that the comment was not added.
- Do not create another Jira issue.

If Jira integration is unavailable, provide the completed defect report for manual submission.

## 8. Required Final Response

### Successful Creation

```text
Jira defect created successfully.

Issue key: {IssueKey}
Summary: {Summary}
Priority: {Priority}
Failure classification: {Classification}
Issue URL: {IssueURL}
Allure report comment: {Added / Not provided / Failed}
```

### Cancelled Creation

```text
Jira issue creation cancelled.

No issue was created.
```

### Failed Creation

```text
Jira issue creation failed.

Reason: {VerifiedError}
The prepared defect report is available for review or manual submission.
```

Only report successful operations after verifying the corresponding tool results.

## 9. Integration with Other Skills

Use `format-test-name` when interpreting or validating the naming convention of a failing automated test.

Use `code-review` when investigating potential automation or framework implementation defects.

Do not rename, modify, or refactor the failing test as part of defect reporting unless explicitly requested.

Keep the responsibility of this skill focused on failure analysis, defect documentation, and controlled Jira issue creation.