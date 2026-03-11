# CI/CD Pipeline

[Project Overview](Home) | [Testing Strategy](Testing-Strategy) | [CI/CD Workflow](CI-CD-Workflow) | [Test Cases](Test-Cases) | [Future Improvements](Future-Improvements) | [Contribution Guide](Contribution-Guide)

**Trigger:** On push or pull request to `main` branch

**Steps:**
1. Checkout repository
2. Install dependencies (NuGet restore)
3. Build project
4. Run NUnit automated tests
5. Report results

**Benefits:**
- Continuous feedback
- Early detection of errors
- Transparent test reporting