# AI_PROMPTS_LIBRARY.md

**Ready-to-use AI prompts for all QE tasks**

## Table of Contents
1. [BDD Scenario Generation](#bdd-scenario-generation)
2. [Apex Test Generation](#apex-test-generation)
3. [LWC Jest Test Generation](#lwc-jest-test-generation)
4. [API Test Generation](#api-test-generation)
5. [Test Data Generation](#test-data-generation)
6. [Code Impact Analysis](#code-impact-analysis)
7. [Defect Analysis](#defect-analysis)

---

## BDD Scenario Generation

### Prompt 1: Standard BDD Scenario (Recommended)

```
Generate comprehensive BDD scenarios for this Salesforce user story:

STORY:
[PASTE JIRA STORY TEXT HERE]

ACCEPTANCE CRITERIA:
[PASTE AC HERE]

Requirements:
- Generate 8-12 Gherkin scenarios
- Include main flow, alternative flows, error cases, and edge cases
- Consider Salesforce-specific patterns (permissions, bulk operations, async)
- Consider data volume scenarios (0 records, 1000 records, 100K records)
- Consider user permissions and profile limitations
- Format: Standard Gherkin (Feature/Scenario/Given/When/Then)
- Each scenario should be independently testable

Output Format:
Feature: [Feature Name]
  Background:
    [Shared setup if any]
  
  Scenario: [Scenario Name]
    Given [precondition]
    When [action]
    Then [expected result]
```

### Prompt 2: Complex Multi-Step BDD (for integrations)

```
Generate BDD scenarios for this complex Salesforce integration:

BUSINESS PROCESS:
[Describe multi-step process]

SYSTEMS INVOLVED:
[List external systems]

CONSTRAINTS:
- Error handling requirements
- Retry logic
- Rate limiting
- Data validation rules

Generate scenarios for:
1. Happy path (all systems working)
2. Partial failures (one system down)
3. Complete failure scenarios
4. Data validation failures
5. Performance/timeout scenarios
6. Concurrency scenarios (simultaneous requests)

Format as detailed Gherkin with extensive Given/When/Then clauses.
```

---

## Apex Test Generation

### Prompt 3: Basic Apex Test Class (Recommended)

```
Generate a comprehensive Apex test class for this Salesforce class:

CLASS CODE:
[PASTE YOUR APEX CLASS HERE]

Requirements:
- Use @testSetup method for shared test data
- Include @isTest(SeeAllData=false) (security best practice)
- Generate test methods for:
  - Constructor/initialization
  - Each public method (happy path)
  - Negative test cases (error conditions)
  - Edge cases (null values, empty collections, large data)
  - Boundary conditions
- Use System.assert and System.assertEquals for all validations
- Use Test.startTest() / Test.stopTest() for governor limits
- Test coverage goal: 85%+ for this class
- Include comments explaining complex assertions
- Follow naming: test_MethodName_Scenario_ExpectedResult()

Output format: Complete, ready-to-use Apex test class
```

### Prompt 4: Apex Test for Batch/Async Processing

```
Generate test class for this Salesforce Batch/Future/Scheduled job:

CLASS CODE:
[PASTE BATCH/ASYNC CLASS]

Test Requirements:
- Test with Test.startTest/stopTest for async execution
- Test batch success with various data volumes (1, 100, 1000, 10K records)
- Test batch error handling and retry logic
- Test batch governor limit scenarios
- Test scope implementation (if Batchable)
- Test schedule triggers (if Schedulable)
- Verify state changes after async completion
- Test database rollback on exceptions
- Test limits consumed (queries, DML, CPU time)

Include:
- Helper method to create large test datasets
- Assertions on final state, not just completion
- Edge cases (no records, all errors, partial success)

Output: Complete test class with multiple test methods
```

---

## LWC Jest Test Generation

### Prompt 5: Basic LWC Jest Test Suite (Recommended)

```
Generate comprehensive Jest tests for this Lightning Web Component:

LWC COMPONENT CODE:
[PASTE YOUR .js FILE]
[PASTE YOUR .html FILE]

Test Requirements:
- Import necessary Jest/LWC test utilities
- Test component creation and initialization
- Test property setters/getters
- Test public methods
- Test event handlers (@click, @change, etc)
- Test computed properties/getters
- Mock child components
- Mock Apex methods with jest.mock()
- Test data binding and re-renders
- Test conditional rendering (if:true, if:false)
- Test list rendering (for:each)
- Test error scenarios and validations
- Include snapshot tests for template

Naming Convention: test_ComponentName_Scenario_ExpectedResult

Output Format: Complete Jest test file (.test.js) with:
- Proper imports
- Test suite with describe()
- Individual tests with test() or it()
- Setup/teardown with beforeEach/afterEach
- Mocked Apex methods and services
- Ready to run with: npm test
```

---

## API Test Generation

### Prompt 6: REST API Test Suite

```
Generate comprehensive API tests for this Salesforce REST endpoint:

API ENDPOINT:
- Method: [GET/POST/PATCH/DELETE]
- URL: [/services/apexrest/...]
- Authentication: OAuth
- Request Body: [example JSON]
- Response Body: [example JSON]

Requirements:
- Test successful requests (200, 201, 204)
- Test error responses (400, 401, 403, 404, 500)
- Test validation errors for required fields
- Test with valid/invalid authentication
- Test with insufficient permissions
- Test request rate limiting
- Test large payloads
- Test special characters and Unicode
- Test missing/null parameters
- Test data type validation
- Include assertions on response structure, status codes, headers

Testing Tool: Recommend Cypress API tests or Jest with supertest

Output: Complete test file with:
- Setup/mocking of API endpoints
- Multiple test cases covering happy path and errors
- Parameterized tests for different data scenarios
- Clear test descriptions and assertions
```

---

## Test Data Generation

### Prompt 7: Test Data Factory Pattern

```
Generate an Apex test data factory for this business domain:

DOMAIN ENTITIES:
[List the Salesforce objects and their relationships]

FIELD REQUIREMENTS:
[List required/unique fields and validation rules]

Business Rules:
[Describe any constraints on data creation]

Generate an Apex class with static methods:
- createAccount(Map of field values) - with defaults
- createContact(accountId, Map of fields) - with defaults
- createOpportunity(accountId, Map of fields) - with defaults
- insertAccounts(count) - bulk create and insert
- insertContacts(count, accountIds) - bulk with relationships
- ... for each object

Include:
- Sensible defaults for all required fields
- Named methods for common scenarios (createTestAccount_Premium, etc)
- Support for overriding defaults
- Database insert handled automatically
- Governor limit friendly (batch operations)
- Clean test data without dependencies on orgs

Output: Complete, reusable Apex factory class
```

---

## Code Impact Analysis

### Prompt 8: Analyze Code Change & Suggest Tests

```
I'm about to merge this code change. Analyze what tests are needed.

CODE CHANGE (git diff):
[PASTE YOUR GIT DIFF OR CHANGED FILES]

Analysis Request:
- What components are affected by this change?
- What existing tests might fail or need updates?
- What new test scenarios should be added?
- What edge cases might be missed?
- Any Salesforce-specific patterns I should test?
- Performance implications (governor limits, query performance)?
- Security implications (authentication, authorization)?
- Data integrity risks?

Provide:
1. List of affected components (prioritized by risk)
2. Recommended additional test cases (with BDD format)
3. Estimated test coverage impact
4. Deployment risk assessment (Low/Medium/High)
5. Specific code paths that need testing

Format as actionable checklist for QA team.
```

---

## Defect Analysis

### Prompt 9: Analyze Test Failure & Root Cause

```
A test failed in production. Help me analyze it.

TEST FAILURE DETAILS:
- Test Name: [test name]
- Error Message: [error message]
- Stack Trace: [stack trace]
- Last Code Change: [what changed]
- Reproduced: [Yes/No]
- Frequency: [Always/Intermittent/First time]

Affected Code:
[PASTE RELEVANT CODE]

Analysis Request:
- Most likely root cause(s)
- Why this wasn't caught in testing
- Remediation steps (code fix)
- Test improvements needed
- Pattern analysis (likely to happen again?)
- Hotfix vs planned fix recommendation

Provide:
1. Root cause analysis
2. Quick fix (1-line patch if possible)
3. Proper fix (refactoring)
4. Test improvements to prevent recurrence
5. Similar patterns to search for elsewhere in codebase
```

---

## Meta-Prompts: How to Use These

### Use Case 1: Generate Tests from Jira Issue

```
WORKFLOW:
1. Open Jira story
2. Copy acceptance criteria
3. Paste into Prompt #1 (BDD Generation)
4. Get scenarios
5. Review with team in 3-Amigo
6. Use scenarios → Prompt #3, #5, #6 for Apex/LWC/API tests
7. Review generated code
8. Commit to repository
```

### Use Case 2: Code Review → Test Addition

```
WORKFLOW:
1. Review PR code
2. Use Prompt #8 (Code Impact Analysis)
3. AI identifies test gaps
4. Use appropriate prompt (#3/#5/#6) to generate missing tests
5. Add tests to PR
6. Re-run tests
7. Approve if now fully covered
```

### Use Case 3: Production Issue → Regression Test

```
WORKFLOW:
1. Production issue occurs
2. Use Prompt #9 (Defect Analysis)
3. Understand root cause
4. Create regression test using appropriate prompt
5. Add test to prevent recurrence
6. Update test suite
```

---

## Tips for Effective Prompts

### Do's ✅
- Be specific about Salesforce context (org type, edition, APIs)
- Include actual code/error messages (not paraphrased)
- Specify naming conventions and code style
- Include constraints and edge cases
- Request specific format/output structure
- Mention frameworks/tools (Jest, Apex, Cypress, etc)

### Don'ts ❌
- Don't be vague ("generate tests for my code")
- Don't ask AI to replace your judgment (always review)
- Don't assume AI understands your business logic
- Don't use generic prompts for Salesforce-specific code
- Don't ignore limitations ("AI can't test manual flows")

### Example: Good vs Poor Prompt

**Poor:**
```
Generate test for this class
[class code]
```

**Good:**
```
Generate Apex test class for this Account trigger:

CLASS: AccountTrigger.cls
- Trigger event: after insert, after update
- Logic: Updates Account.Status__c based on revenue
- Business Rule: Status "Premium" if revenue > $100K
- Constraint: Trigger must complete in <100ms for bulk (10K records)

Test Requirements:
- Test single insert (Status auto-updates)
- Test bulk insert (10K records, performance)
- Test update existing records
- Test with insufficient permissions
- Test with related records (Contacts, Opportunities)
- Verify no duplicate triggers or cascading issues

Format: Apex test class, @isTest(SeeAllData=false)
Naming: Test_AccountTrigger_Scenario_Result
```

---

## Prompts for Different Roles

### For Practitioners (Junior QA)
- Use Prompt #1 (BDD) - easiest to understand
- Use Prompt #3 (Basic Apex) - good learning
- Use Prompt #7 (Test Data) - understand dependencies
- Don't try Prompt #8 (Code Impact) - needs experience

### For Advanced (Senior QA)
- Use Prompts #2, #4, #8, #9
- Combine multiple prompts for complex scenarios
- Iterate on prompts based on output quality
- Create variations for your specific patterns

### For Automation Engineers
- Use Prompt #6 (API tests)
- Use Prompt #4 (Async/Batch)
- Build frameworks around outputs
- Fine-tune prompts for your tech stack

---

## Maintaining This Library

**When to Update:**
- New Salesforce features (e.g., new Lightning components)
- New testing patterns you discover
- Prompts that consistently produce poor results

**How to Update:**
- Test prompt against known code
- Validate output quality
- Document edge cases
- Share improvements with team

**Sharing:**
- Add new effective prompts to this file
- Document context for each new prompt
- Include before/after examples
- Update Table of Contents
