---
name: format-test-name
description: Create, validate, correct, and standardize C# NUnit test method names for PlaywrightFramework using the Action_WithCondition_ExpectedResult convention. Use when generating tests, reviewing test names, renaming existing tests, or converting test scenarios and acceptance criteria into method names.
---

# Format Test Name — PlaywrightFramework

Generate descriptive, consistent, and behavior-focused NUnit test method names that follow the project's naming convention.

## 1. Naming Convention

```text
Action_WithCondition_ExpectedResult
Action_WithoutCondition_ExpectedResult
```

Every test method name must contain exactly three segments separated by two underscores.

### Mandatory Rules

- Use PascalCase for each segment.
- Include all three segments.
- Start the condition segment with `With` or `Without`.
- Use descriptive, meaningful English words.
- Use only letters, numbers, and underscores.
- Do not use spaces, abbreviations, or acronyms.
- Omit unnecessary articles and filler words.
- Do not exceed 80 characters, including underscores.
- Ensure the name accurately describes the implemented test scenario.

## 2. Segment Rules

| Segment | Purpose | Examples |
|---|---|---|
| Action | The primary user action or operation | Login, AddToCart, SubmitCheckout |
| Condition | The input, state, or precondition that distinguishes the scenario | WithValidCredentials, WithEmptyPassword, WithoutLogin |
| ExpectedResult | The primary observable outcome | RedirectsToInventory, ShowsErrorMessage, CartBadgeDisappears |

### 2.1 Action

Describe what the user or system does.

- Start with a meaningful action verb.
- Include the affected object when necessary.
- Focus on the behavior being tested.
- Avoid generic verbs that do not communicate intent.

Preferred examples:

```text
Login
AddToCart
RemoveFromCart
SubmitCheckout
UpdateProfile
ApplyDiscount
SearchProducts
```

Avoid:

```text
TestLogin
CheckSomething
VerifyFunctionality
ExecuteTest
ValidateFeature
```

### 2.2 Condition

Describe the input, application state, or precondition that makes the scenario distinct.

Use `With` when a condition, value, or state is present:

```text
WithValidCredentials
WithInvalidPassword
WithEmptyFields
WithExistingProduct
WithExpiredSession
WithOneItemInCart
```

Use `Without` when a condition, value, or state is absent:

```text
WithoutLogin
WithoutRequiredFields
WithoutDiscountCode
WithoutAvailableStock
```

Use the most specific condition supported by the scenario.

Avoid vague conditions:

```text
WithData
WithInput
WithSettings
WithSomething
WithCondition
```

Do not repeat information already expressed by the action.

### 2.3 Expected Result

Describe the primary observable outcome of the action.

Prefer specific outcomes:

```text
RedirectsToInventory
ShowsValidationError
DisplaysSearchResults
DisplaysEmptyCart
UpdatesProductQuantity
RejectsInvalidPassword
CartBadgeDisappears
RemainsOnLoginPage
```

Avoid vague or non-observable results:

```text
WorksCorrectly
BehavesAsExpected
IsSuccessful
Passes
ReturnsCorrectResult
```

Do not include implementation details unless they represent the behavior being tested.

Do not use `Should`, `ShouldBe`, or `ShouldWork` when a direct outcome provides the same meaning.

## 3. Transformation Workflow

When generating or correcting a test method name:

1. Identify the primary action being tested.
2. Identify the input, state, or precondition.
3. Identify the primary expected outcome.
4. Verify that the expected outcome is supported by the provided scenario, acceptance criteria, or test assertions.
5. Select the appropriate `With` or `Without` condition prefix.
6. Convert each segment to PascalCase.
7. Remove unnecessary words, articles, and repetition.
8. Join the three segments using underscores.
9. Verify the structural and semantic naming requirements.
10. Verify that the final name contains no more than 80 characters.

## 4. Context and Accuracy

When relevant information is available, determine the test name using:

- Test method implementation.
- Assertions.
- Test case descriptions.
- Acceptance criteria.
- User stories.
- Business requirements.
- Existing project naming conventions.

The name must represent the intended and verified behavior of the test.

If the expected result is not explicitly stated, infer it only when it is unambiguous from the available context.

Do not invent application behavior, validation messages, navigation destinations, or business rules.

If the expected result cannot be determined reliably, request clarification instead of generating a misleading name.

## 5. Multiple Assertions and Conditions

When a test contains multiple related assertions, use the primary expected outcome in the test name.

Do not combine every assertion into a single method name.

Supporting assertions do not need to appear in the name when they verify the same behavior.

When multiple independent behaviors are being tested, identify the intended primary scenario. Request clarification if necessary.

If multiple conditions are essential to distinguish the scenario, include them only when the name remains readable and within the character limit.

## 6. Character Limit

The complete test method name must not exceed 80 characters.

When shortening a name:

1. Remove redundant words.
2. Remove unnecessary implementation details.
3. Replace unnecessarily long phrases with shorter, equivalent full words.
4. Retain the action, condition, and expected result.
5. Preserve the original meaning.

Never truncate words, introduce abbreviations, or remove mandatory segments to satisfy the character limit.

If the scenario cannot be represented accurately within the limit, request clarification.

## 7. Examples

### Valid Test Names

| Scenario | Test Method Name |
|---|---|
| Login with valid credentials redirects to inventory | Login_WithValidCredentials_RedirectsToInventory |
| Login with an incorrect password displays an error | Login_WithInvalidPassword_ShowsErrorMessage |
| Login with an empty username displays a validation error | Login_WithEmptyUsername_ShowsValidationError |
| Adding a product without login redirects to the login page | AddToCart_WithoutLogin_RedirectsToLoginPage |
| Removing the last product hides the cart badge | RemoveFromCart_WithLastItem_CartBadgeDisappears |
| Submitting checkout with empty fields displays a validation error | SubmitCheckout_WithEmptyFields_ShowsValidationError |
| Submitting an expired discount code displays an error | ApplyDiscount_WithExpiredCode_ShowsErrorMessage |
| Searching for an unavailable product displays no results | SearchProducts_WithUnavailableProduct_DisplaysNoResults |
| Opening a protected page without login redirects to the login page | OpenProtectedPage_WithoutLogin_RedirectsToLoginPage |

### Invalid and Corrected Test Names

| Invalid Name | Corrected Name |
|---|---|
| TestSuccessfulLogin | Login_WithValidCredentials_RedirectsToInventory |
| login_with_invalid_password_shows_error | Login_WithInvalidPassword_ShowsErrorMessage |
| Login_ValidCredentials_Success | Login_WithValidCredentials_RedirectsToInventory |
| Login_WithInvalidPwd_ShowsError | Login_WithInvalidPassword_ShowsErrorMessage |
| AddToCart_WithoutLogin_WorksCorrectly | AddToCart_WithoutLogin_RedirectsToLoginPage |

Apply these corrections only when the expected behavior is supported by the scenario.

## 8. Validation Checklist

Before returning a test method name, verify that:

- [ ] Exactly three segments exist.
- [ ] Exactly two underscores exist.
- [ ] Every segment uses PascalCase.
- [ ] The action is meaningful.
- [ ] The condition starts with `With` or `Without`.
- [ ] The condition distinguishes the scenario.
- [ ] The expected result is specific and observable.
- [ ] The name contains no abbreviations or unnecessary words.
- [ ] The name does not exceed 80 characters.
- [ ] The name accurately represents the test behavior.
- [ ] No unsupported application behavior has been introduced.

## 9. Output Rules

When creating or correcting a single test name:

- Output only the method name.
- Do not include a method signature.
- Do not include access modifiers, return types, parentheses, or attributes.
- Do not include Markdown formatting, code fences, or explanations.

When validating an existing test name:

- Return the original name if it is compliant.
- Return the corrected name if it is non-compliant.

When processing multiple scenarios:

- Return one method name per line.
- Preserve the original scenario order.
- Do not add numbering or additional formatting.

When explicitly requested as part of a code review, follow the code review skill's reporting format and include the naming violation and corrected name.

When required information is missing, ask a concise clarification question.