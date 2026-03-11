# Testing Strategy

[Project Overview](Home) | [Testing Strategy](Testing-Strategy) | [CI/CD Workflow](CI-CD-Workflow) | [Test Cases](Test-Cases) | [Future Improvements](Future-Improvements) | [Contribution Guide](Contribution-Guide)

## Objective
Ensure the Story-Spoiler application behaves correctly for all user interactions using automated tests.

## Approach
- Page Object Model (POM) for all pages
- Separation of test logic and UI selectors
- Reusable utilities for common actions

## Test Types
- Positive tests: valid user inputs
- Negative tests: invalid or empty inputs
- UI validation: visibility of elements and spoiler content

## Test Organization
- `Tests/` → individual test cases
- `Pages/` → POM classes
- `Utilities/` → helper methods