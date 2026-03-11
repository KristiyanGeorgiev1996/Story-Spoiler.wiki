# Test Cases

[Project Overview](Home) | [Testing Strategy](Testing-Strategy) | [CI/CD Workflow](CI-CD-Workflow) | [Test Cases](Test-Cases) | [Future Improvements](Future-Improvements) | [Contribution Guide](Contribution-Guide)

## Test Case 1 – Search with Valid Input
- Steps: Enter valid story name → Click Search
- Expected Result: Display spoiler content

## Test Case 2 – Search with Invalid Input
- Steps: Enter invalid story name → Click Search
- Expected Result: Display 'No results found'

## Test Case 3 – Empty Search
- Steps: Leave search empty → Click Search
- Expected Result: Validation message is shown

## Test Case 4 – Spoiler Visibility
- Steps: Click on a story result → Reveal spoiler
- Expected Result: Correct spoiler content is displayed