---
name: code-review
description: Perform evidence-based code reviews of the C# PlaywrightFramework using project-specific architecture, NUnit, Allure, Playwright, security, maintainability, and test reliability standards. Use when reviewing code changes, pull requests, test implementations, Page Objects, Steps, or framework components.
---

# Code Review — PlaywrightFramework

Perform a structured, evidence-based code review according to PlaywrightFramework project standards.

Identify architecture violations, functional defects, unreliable tests, security risks, maintainability issues, and deviations from established project conventions.

Prioritize correctness, test reliability, isolation, readability, and maintainability over stylistic preferences.

## 1. Review Workflow

Before reporting findings:

1. Identify the files, classes, methods, and changes within the review scope.
2. Examine relevant dependencies, base classes, configuration, and existing implementations when available.
3. Identify the responsibility of each reviewed component.
4. Evaluate the code against the mandatory project standards.
5. Check functional correctness, test reliability, security, and maintainability.
6. Classify findings according to their actual impact.
7. Provide actionable fixes consistent with the existing framework.

When reviewing a Git diff, prioritize introduced or modified code. Report pre-existing problems separately when they directly affect the reviewed changes.

Do not modify files unless explicitly requested.

## 2. Mandatory Project Standards

### 2.1 Architecture — Pages → Steps → Tests

Maintain a clear separation of responsibilities.

#### Pages

- Use the `XxxPage` naming convention.
- Accept the current `IPage` instance through constructor injection.
- Store the current page in a private readonly `_page` field.
- Expose UI elements through descriptive `ILocator` properties.
- Use expression-bodied locator properties.
- Follow the project's existing locator construction conventions.
- Reuse existing locators instead of duplicating them.
- Do not implement asynchronous methods.
- Do not implement business logic, assertions, test workflows,
  or test data preparation.

Constructors and required locator infrastructure are permitted.

#### Steps

- Use the `XxxSteps` naming convention.
- Inherit from `BaseSteps`.
- Accept `IPage` through constructor injection.
- Call `base(page)` in the constructor.
- Instantiate the relevant Page Object using the current `IPage`.
- Store the Page Object in a private readonly `_elements` field.
- Implement reusable user actions and workflows.
- Public step methods must be asynchronous and return
  `Task` or `Task<T>`.
- Use `Task` for user actions and workflows.
- Use `Task<T>` when returning observable application state
  required by test assertions.
- Every public step method must have an appropriate
  `[AllureStep("...")]` attribute.
- Access Page Object locators through the `_elements` field.
- Reuse existing protected helpers from `BaseSteps`.
- Do not duplicate locators already defined in Page Objects.
- Do not contain NUnit test methods.
- Do not introduce unsupported framework methods or helpers.

#### Tests

- Use the `XxxTests` naming convention.
- Inherit from `BaseTest`.
- Implement test scenarios using NUnit `[Test]` methods.
- Use Steps to interact with the application.
- Use the framework's `Assert` field (`CustomAssert`).
- Do not use static NUnit assertions such as `Assert.That`.
- Do not duplicate Page Object locators or reusable Step logic.
- Non-sensitive synthetic invalid inputs and ordinary edge-case
  values may be defined inline when appropriate.
- Do not classify intentionally invalid synthetic test data
  as hardcoded credentials.
- Do not assume that test data or required application states
  exist without supporting evidence.

Preserve existing framework infrastructure, constructors, and lifecycle methods where required.

### 2.2 Naming Conventions

Verify that:

- Test method names follow `Action_WithCondition_ExpectedResult`
  or `Action_WithoutCondition_ExpectedResult`.
- Test method names use PascalCase.
- Use the `format-test-name` skill as the authoritative source
  for generating, validating, and correcting test method names.
- Page classes follow `XxxPage`.
- Step classes follow `XxxSteps`.
- Test classes follow `XxxTests`.
- Locator properties describe their purpose, such as
  `UsernameInput`, `LoginButton`, or `CartBadge`.
- Variable and method names clearly communicate their intent.
- Names accurately reflect the implemented behavior.

Example:

`Login_WithValidCredentials_DisplaysHomePage`

Avoid reporting personal naming preferences as mandatory
violations unless they contradict established project standards.

### 2.3 Test Method Structure

Every test method must contain the following sections in order:

```csharp
// Arrange

// Act

// Assert
```

Verify that:

- Arrange prepares the required test data and preconditions.
- Act executes the behavior under test.
- Assert verifies the expected outcome.
- The implemented scenario matches the test method name.
- The assertion validates the intended behavior rather than an unrelated condition.
- Assertions are awaited when required by the assertion API.

Flag tests that can pass without verifying their intended behavior.

### 2.4 Configuration and Credentials

- Do not hardcode environment-specific URLs, usernames, or passwords.
- Use the existing configuration mechanism:

```csharp
Config.BaseUrl
Config.Username
Config.Password
```

- Reuse existing configuration properties and test data mechanisms where appropriate.
- Avoid introducing unnecessary environment dependencies.
- Do not expose credentials in exception messages, logs, or test reports.

### 2.5 NUnit and Allure Attributes

Required test class attributes:

- `[TestFixture]`
- `[Description]`
- `[Parallelizable(ParallelScope.All)]`
- `[AllureSuite]`
- `[AllureEpic]`

Required test method attributes:

- `[Test]`
- `[Description]`
- `[AllureFeature]`
- `[AllureStory]`
- `[AllureSeverity]`

Required step method attribute:

- `[AllureStep("...")]`

Verify that:

- Attribute values accurately describe the test or step.
- Allure severity follows the project's documented severity mapping
  and accurately represents the originating test case.
- Do not confuse Allure severity with Jira defect priority
  or test execution priority.
- `[SetUp]` calls `await base.SetUp()`.
- Required base setup completes before dependent resources are used.
- Required cleanup behavior is preserved.

Do not invent missing attribute values or framework APIs.

### 2.6 Parallel Execution and Test Isolation

Verify that:

- Every test class inherits from `BaseTest`.
- Steps and Pages use the current test's `IPage` instance.
- Required test resources are initialized during setup according to existing framework conventions.
- Tests do not depend on execution order or the outcome of another test.
- Mutable static fields are not used to share state between tests.
- Test data does not create conflicts during parallel execution.
- Tests do not leave application state that can interfere with other tests.
- Framework-managed browser contexts and pages are not incorrectly shared or disposed.

Identify potential race conditions and shared-state problems.

## 3. Playwright Reliability

### 3.1 Locator Quality

Check for:

- Fragile CSS selectors and XPath expressions.
- Selectors dependent on unstable DOM structures.
- Ambiguous locators that may match multiple elements.
- Unnecessary `First`, `Last`, or `Nth()` usage.
- Duplicated locator definitions.
- Locators that do not clearly identify their intended element.

Prefer stable and meaningful locators where supported by the application:

- `GetByRole()`
- `GetByLabel()`
- `GetByTestId()`
- Other appropriate Playwright locators.

Respect the project's existing locator construction conventions.

Do not recommend alternative locator APIs as mandatory changes
unless they are supported by the framework's established standards.

Do not propose selectors that are not supported by verified
application information.

Do not treat CSS or XPath as automatic violations when their use is justified.

### 3.2 Synchronization and Waiting

Check for:

- `Thread.Sleep()`.
- Unnecessary `Task.Delay()`.
- Unnecessary `WaitForTimeoutAsync()`.
- Excessive or arbitrarily increased timeouts.
- Missing `await` statements.
- Race conditions between actions and assertions.
- Unnecessary manual waits where Playwright already provides appropriate waiting behavior.

Prefer waiting for observable application conditions rather than fixed delays.

Do not classify every explicit wait as a violation. Evaluate whether it is necessary and reliable.

### 3.3 Asynchronous Code

Check for:

- Missing `await` statements.
- `async void` methods.
- Blocking asynchronous operations using `.Result` or `.Wait()`.
- Fire-and-forget operations that affect test execution.
- Incorrect ordering of asynchronous operations.
- Unobserved task failures.

Verify that asynchronous actions and assertions complete before the test proceeds.

## 4. Test Quality and Functional Correctness

Evaluate whether each test:

- Verifies a clearly defined behavior.
- Contains appropriate preconditions.
- Performs the intended user action.
- Verifies a meaningful expected result.
- Fails when the functionality under test is broken.
- Verifies one primary test scenario.
- Contains all necessary assertions for its intended behavior.
- Provides appropriate coverage for its stated scope without
  combining unrelated positive and negative scenarios.
- Uses realistic and appropriate test data.

Identify:

- Missing or ineffective assertions.
- False-positive tests.
- Incorrect expected results.
- Assertions unrelated to the tested action.
- Unreachable or contradictory test logic.
- Exceptions caught without causing an appropriate test failure.
- Unnecessary conditional logic that can silently skip validation.
- Duplicate or redundant test scenarios.

Suggest additional edge cases separately when they are relevant but outside the current test scope.

### 4.1 Requirements Traceability

When originating requirements or manual test cases are available,
verify that:

- The automated test represents the original test scenario.
- Preconditions match the documented requirements.
- Test data represents the intended input conditions.
- Expected results match the acceptance criteria.
- No undocumented business behavior has been introduced.
- Existing equivalent automated coverage has not been duplicated.

Do not claim complete requirement coverage unless the relevant
requirements and test implementations have been inspected.

Distinguish missing coverage from incorrect implementation.

## 5. Security and Sensitive Data

Review security-relevant practices with OWASP principles in mind.

Check for:

- Hardcoded credentials, tokens, API keys, or secrets.
- Sensitive information exposed through `TestContext.WriteLine`.
- Passwords included in Allure step descriptions.
- Sensitive data exposed in exception messages.
- Personal or confidential information exposed in screenshots, traces, or attachments.
- Unsafe handling of authentication or session data.
- Real production credentials or personal information used unnecessarily in test data.

Never reproduce exposed secret values in the review output. Redact them.

Treat confirmed secret exposure as a critical violation.

## 6. Maintainability and Code Quality

Evaluate:

- Duplicated code and workflows.
- Unused variables, methods, imports, and locators.
- Unnecessary complexity.
- Unclear method responsibilities.
- Excessively long methods.
- Magic values that reduce readability or maintainability.
- Inconsistent implementation patterns.
- Unnecessary comments or missing explanations for non-obvious logic.
- Opportunities to reuse existing framework components.

Apply SOLID and DRY principles pragmatically.

Do not recommend additional abstraction, design patterns, or framework changes unless they provide a clear practical benefit.

## 7. Finding Classification

### Critical — Block Merge

Report confirmed issues that:

- Violate mandatory architecture or project standards.
- Expose credentials or sensitive information.
- Cause compilation or execution failures.
- Prevent the test from verifying its intended behavior.
- Introduce significant false-positive risks.
- Break test isolation or parallel execution.
- Introduce serious functional or security defects.

### Warning — Should Be Fixed

Report issues that:

- Increase the likelihood of flaky tests.
- Reduce locator reliability.
- Reduce maintainability or readability.
- Introduce unnecessary duplication.
- Use inefficient or fragile implementation patterns.
- Create potential problems without a confirmed blocking impact.

### Suggestion — Optional Improvement

Report:

- Non-essential refactoring opportunities.
- Additional relevant test scenarios.
- Readability improvements.
- Alternative implementations with clear benefits.

Do not classify optional improvements as mandatory violations.

### Compliant

Highlight important areas that correctly follow project standards.

Only confirm compliance for code that has actually been inspected.

## 8. Review Accuracy Rules

- Base every finding on observable evidence.
- Include the exact file path and line number or line range when available.
- Use the class or method name when line numbers are unavailable.
- Never invent file names, line numbers, code, APIs, or project requirements.
- Distinguish confirmed defects from potential risks.
- Explain why the issue matters and how it affects the framework or test.
- Do not report the same root cause multiple times.
- Do not flag existing framework conventions solely because alternative approaches exist.
- State when a requirement cannot be verified because relevant files or context are missing.
- Do not claim that code compiles or tests pass unless the corresponding checks were actually executed.
- Use example fixes that are compatible with the project's existing architecture.

## 9. Required Response Format

# Code Review Summary

- **Scope:** Reviewed files, classes, or changes.
- **Critical violations:** Number of findings.
- **Warnings:** Number of findings.
- **Suggestions:** Number of findings.
- **Merge recommendation:** Approved / Approved with recommendations / Changes requested / Insufficient context.

## Critical Violations

For each finding:

- **Location:** File and line number.
- **Rule:** Project standard being violated.
- **Issue:** Description of the problem.
- **Impact:** Why the issue matters.
- **Recommended fix:** Action required to resolve the problem.
- **Example:** Corrected code when applicable.

## Warnings

Use the same finding structure.

## Compliant

List verified examples of correct implementation.

## Suggestions

List optional improvements and explain their practical benefits.

## Verification Limitations

List relevant information, files, dependencies, or execution results that were unavailable.

If a category contains no findings, state:

"No findings identified within the reviewed scope."

## Final Recommendation

Summarize:

- Whether the reviewed code is ready to merge.
- Which issues must be resolved before approval.
- Which improvements can be addressed later.

Keep the review focused, constructive, technically accurate, and actionable.