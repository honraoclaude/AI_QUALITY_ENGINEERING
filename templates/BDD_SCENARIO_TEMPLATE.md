# BDD_SCENARIO_TEMPLATE.md

**Gherkin/BDD scenario template with AI mapping**

## Template: Standard BDD Scenario

### Structure

```gherkin
Feature: [Feature Name]
  As a [user role]
  I want [action/feature]
  So that [business value]

  Background:
    # Shared preconditions for all scenarios in this feature
    Given [setup condition]
    And [additional setup]

  Scenario: [Scenario Name - Business Outcome]
    Given [initial state/precondition]
    And [additional precondition]
    When [user action]
    And [additional action]
    Then [expected outcome]
    And [additional verification]
```

---

## Real Salesforce Example: Bulk Account Status Update

```gherkin
Feature: Bulk Update Account Status Based on Revenue
  As an Account Manager
  I want to update multiple account statuses based on revenue thresholds
  So that I can quickly categorize accounts by performance tier

  Background:
    Given I am logged in as an Account Manager
    And I have permission "BulkUpdateAccounts"
    And the following accounts exist:
      | Name           | Revenue   | Status     |
      | Acme Corp      | 500000    | Standard   |
      | Beta Inc       | 80000     | Standard   |
      | Gamma Ltd      | 150000    | Standard   |
      | Delta Tech     | 45000     | Starter    |

  Scenario: Bulk update status for accounts above revenue threshold
    When I select the "Bulk Update Status" action
    And I set the rule "Revenue > $100,000 = Premium"
    And I click "Apply"
    Then all accounts with revenue > $100,000 should have status "Premium"
    And accounts with revenue ≤ $100,000 should remain unchanged
    And I should see a confirmation message "2 accounts updated"
    And the audit trail should show "BulkUpdateStatus" for each changed account

  Scenario: Display warning for large bulk updates
    When I select 5000 accounts
    And I attempt to bulk update status
    Then system should show a warning "This will update 5000 records"
    And system should suggest "Proceed with caution"

  Scenario: Insufficient permission to bulk update
    Given I am logged in as a Sales Representative (no bulk edit permission)
    When I attempt to access "Bulk Update Status"
    Then system should show error "Insufficient Permission: BulkUpdateAccounts required"
    And the action should be disabled

  Scenario: No records match criteria
    Given I have 100 accounts, all with revenue < $100,000
    When I set rule "Revenue > $100,000 = Premium"
    And I click "Apply"
    Then system should show "0 accounts matched criteria"
    And no changes should be made
    And confirmation message should say "Operation completed. 0 accounts updated"

  Scenario: Bulk update performance with large dataset
    Given the system contains 50,000 accounts
    When I bulk update status for all accounts
    Then the operation should complete in < 30 seconds
    And system should remain responsive
    And no timeout errors should occur

  Scenario: Locked records should not be updated
    Given account "Acme Corp" has status "Locked"
    When I bulk update with rule "Revenue > $100K = Premium"
    Then account "Acme Corp" should remain "Locked"
    And audit trail should note "Locked record skipped"

  Scenario: Audit trail logs all changes
    When I bulk update 10 accounts
    Then audit trail should contain:
      - Timestamp of bulk update
      - User who made the change
      - Number of records changed
      - Before and after values for each record
      - Reason/rule applied

  Scenario: Bulk update with formula field dependencies
    Given Opportunity record references updated Account
    When I bulk update Account status
    Then related Opportunity "Account_Status_c" formula should refresh
    And all dependent calculations should update automatically
```

---

## How to Use with AI

### Step 1: Create Basic Scenario from Story

**Input Story:**
```
As an Account Manager, I want to bulk-update account statuses 
based on revenue thresholds so I can quickly categorize accounts.

Acceptance Criteria:
- Users can select multiple accounts
- Status changes based on rules (revenue > $100K = Premium)
- Changes logged to audit trail
- Error if user lacks permission
```

**AI Prompt (from `ai/AI_PROMPTS_LIBRARY.md`):**
```
Generate BDD scenarios for this Salesforce story:
[PASTE STORY AND AC]

Include main flow, alternatives, error cases, edge cases.
Consider Salesforce permissions and bulk operations.
Format: Gherkin syntax
```

**AI Output:**
```
8-12 BDD scenarios in Gherkin format (as shown above)
```

### Step 2: Validate with Team (3-Amigo)

**Team Review:**
- ✅ PO: "Is scenario 1 correct?"
- ✅ Dev: "Can we implement this?"
- ✅ QA: "How do we test this?"

### Step 3: Add AI Mapping

Add comments to link BDD scenarios to test layers:

```gherkin
Scenario: Bulk update status for accounts above threshold
  # AI Test Mapping:
  # ├─ Q1 Unit Tests: Test status update logic with different revenue values
  # ├─ Q2 Manual Testing: Test UI bulk selection and button interaction
  # ├─ Q3 API Tests: Test bulk update endpoint with various payloads
  # └─ Q4 Performance: Test with 50K records, measure response time
  
  When I set rule "Revenue > $100,000 = Premium"
  And I click "Apply"
  Then status should update for qualifying accounts
```

---

## Test Generation from BDD Scenario

### Scenario → Apex Test

**BDD Scenario:**
```gherkin
Scenario: Bulk update status for accounts above revenue threshold
  When I select accounts with revenue > $100,000
  And I set status to "Premium"
  And I click "Apply"
  Then all selected accounts should have status "Premium"
```

**AI Generates Apex Test:**
```apex
@isTest
static void test_BulkUpdateStatus_RevenueAboveThreshold_StatusUpdates() {
    // Arrange
    List<Account> accounts = new List<Account>{
        new Account(Name = 'Acme', Revenue = 150000),
        new Account(Name = 'Beta', Revenue = 80000)
    };
    insert accounts;
    
    // Act
    Test.startTest();
    BulkUpdateStatus.updateAccountsAboveRevenue(100000, 'Premium');
    Test.stopTest();
    
    // Assert
    List<Account> results = [SELECT Status FROM Account WHERE Revenue > 100000];
    for (Account acc : results) {
        System.assertEquals('Premium', acc.Status);
    }
}
```

### Scenario → LWC Jest Test

**BDD Scenario:**
```gherkin
Scenario: Display warning for large bulk updates
  When I select 5000 accounts
  Then system should show warning "This will update 5000 records"
```

**AI Generates Jest Test:**
```javascript
it('shows warning for large bulk update (5000+ records)', async () => {
    const element = createElement('c-bulk-update', { is: BulkUpdate });
    element.selectedCount = 5000;
    document.body.appendChild(element);
    
    await element.updateComplete;
    
    const warning = element.shadowRoot.querySelector('[data-test="bulk-warning"]');
    expect(warning.textContent).toContain('This will update 5000 records');
});
```

### Scenario → API Test

**BDD Scenario:**
```gherkin
Scenario: Bulk update via API
  When POST /services/apexrest/accounts/bulk-update
    { "rule": "Revenue > 100000", "status": "Premium" }
  Then response should be 200 OK
    { "updated": 25, "skipped": 0, "errors": 0 }
```

**AI Generates Cypress Test:**
```javascript
it('POST /accounts/bulk-update returns 200 with count', async () => {
    const response = await cy.request('POST', 
        '/services/apexrest/accounts/bulk-update',
        { rule: 'Revenue > 100000', status: 'Premium' }
    );
    
    expect(response.status).to.eq(200);
    expect(response.body.updated).to.be.greaterThan(0);
});
```

---

## Anti-Patterns to Avoid

### ❌ Vague Scenarios

```gherkin
Scenario: Update account status
  When I update the account
  Then it should work
```

**Why:** Not testable. What account? What status? What's "work"?

### ✅ Clear Scenarios

```gherkin
Scenario: Bulk update account status when revenue exceeds threshold
  Given I have 10 accounts with revenue > $100,000
  When I bulk update with rule "Revenue > $100K = Premium"
  Then all 10 accounts should have status "Premium"
  And I should see "10 accounts updated" confirmation
```

---

## Scenario Writing Guidelines

### Use Concrete Values (Not Generic)

```
❌ Given an account with high revenue
✅ Given an account with revenue $150,000
```

### Specify User Roles

```
❌ When I bulk update
✅ When I (as an Account Manager) perform bulk update
```

### Include Expected Outcomes

```
❌ Then it should update
✅ Then the status should change to "Premium" and audit log entry created
```

### Use Consistent Format

```
All scenarios follow: Given/When/Then pattern
All outcomes are verifiable/testable
All scenarios are independent (can run in any order)
```

---

## Using Scenarios in Automation

### Map Scenarios to Test Cases

| BDD Scenario | Test Type | Automation Tool |
|--------------|-----------|-----------------|
| Happy path (bulk update succeeds) | Q3 API Test | Cypress API |
| Error case (insufficient permission) | Q1 Unit Test | Apex @isTest |
| Performance (50K records in <30s) | Q4 Performance | JMeter/Cypress |
| Bulk UI interaction | Q2 Manual + UI | Cypress E2E |

### Generate Test Plan from Scenarios

```
GENERATED TEST PLAN

Story: Bulk Update Account Status
BDD Scenarios: 8
Total Test Cases: 18

Test Breakdown:
├─ Q1 Unit Tests: 4 tests
├─ Q2 Manual Tests: 2 tests
├─ Q3 API Tests: 6 tests
└─ Q4 Performance Tests: 1 test

Effort Estimate: 12 hours
Days to Complete: 2 days (parallel execution)
```

---

## Templates for Your Domain

### Template: Feature with Multiple User Roles

```gherkin
Feature: Account Permissions and Visibility

  Scenario: Account Owner views own account
    Given I own account "Acme Corp"
    When I view the account detail page
    Then I should see all fields and edit buttons

  Scenario: Read-Only user views account
    Given I have "Read Only" permission on accounts
    When I view an account
    Then I should see all fields but edit buttons disabled

  Scenario: User cannot view restricted account
    Given I don't have permission for account "Confidential Corp"
    When I try to access the account
    Then system shows "Access Denied"
```

### Template: Integration Testing

```gherkin
Feature: Account Sync to External System

  Scenario: New Salesforce account syncs to ERP
    Given I create account "New Corp" in Salesforce
    When account is saved
    Then ERP system receives account within 5 seconds
    And ERP account has matching name and address

  Scenario: Account update in Salesforce reflects in ERP
    When I update Salesforce account revenue to $500,000
    Then ERP system updates within 5 seconds
    And both systems have synchronized values
```

---

## File: `features/account-management.feature`

```gherkin
# features/account-management.feature

Feature: Account Management with Bulk Operations
  As an Account Manager
  I want to efficiently manage and bulk-update accounts
  So that I can focus on strategic account growth

  # ... scenarios as defined above ...
```

---

## Integration with Test Framework

### Running BDD Tests

```bash
# Install Cucumber for Salesforce testing
npm install --save-dev @cucumber/cucumber cypress-cucumber-preprocessor

# Run BDD features
npx cypress run --spec cypress/e2e/**/*.feature

# Generate test report
npx cucumber --format html:report.html features/*.feature
```

### Generating Test Code from BDD

```bash
# AI-assisted: Generate code from BDD
python3 ai/generate_tests_from_bdd.py \
  --feature features/account-management.feature \
  --output generated-tests/

# Output: Apex tests, Jest tests, Cypress tests
```

