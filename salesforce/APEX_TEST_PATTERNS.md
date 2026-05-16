# APEX_TEST_PATTERNS.md

**Production-ready Apex test patterns with AI integration**

## Table of Contents
1. [Basic Test Class Structure](#basic-test-class-structure)
2. [Test Data Factory Pattern](#test-data-factory-pattern)
3. [Common Test Patterns](#common-test-patterns)
4. [Best Practices](#best-practices)
5. [Anti-Patterns to Avoid](#anti-patterns-to-avoid)

---

## Basic Test Class Structure

### Template 1: Standard Test Class (Copy & Customize)

```apex
/**
 * Test class for AccountTrigger
 * 
 * Test Coverage:
 *  - Single record insert
 *  - Bulk insert (100+ records)
 *  - Update operations
 *  - Permission denied scenarios
 *  - Error handling
 *
 * Run Apex Test:
 *  sfdx force:apex:test:run --tests Test_AccountTrigger --codecoverage
 */
@isTest
private class Test_AccountTrigger {
    
    /**
     * Setup shared test data
     * Runs once per test method
     */
    @testSetup
    static void setup() {
        // Create test accounts
        List<Account> testAccounts = new List<Account>();
        for (Integer i = 0; i < 10; i++) {
            testAccounts.add(new Account(
                Name = 'Test Account ' + i,
                Industry = 'Technology',
                Revenue = 50000 * (i + 1)
            ));
        }
        insert testAccounts;
    }
    
    /**
     * Test: Single account insert updates status based on revenue
     * Scenario: Standard happy path
     */
    @isTest
    static void test_SingleAccountInsert_RevenueAboveThreshold_StatusUpdated() {
        // Arrange
        Account testAccount = new Account(
            Name = 'Premium Account',
            Industry = 'Finance',
            Revenue = 150000  // Above threshold
        );
        
        // Act
        Test.startTest();
        insert testAccount;
        Test.stopTest();
        
        // Assert
        Account result = [SELECT Status__c FROM Account WHERE Name = 'Premium Account'];
        System.assertEquals('Premium', result.Status__c, 'Status should be Premium for revenue > $100K');
    }
    
    /**
     * Test: Bulk insert performance
     * Scenario: Large dataset processing
     */
    @isTest
    static void test_BulkInsert_1000Records_CompletesInAcceptableTime() {
        // Arrange
        List<Account> bulkAccounts = new List<Account>();
        for (Integer i = 0; i < 1000; i++) {
            bulkAccounts.add(new Account(
                Name = 'Bulk Account ' + i,
                Revenue = 75000
            ));
        }
        
        // Act
        Test.startTest();
        insert bulkAccounts;
        Test.stopTest();
        
        // Assert
        Integer count = [SELECT COUNT() FROM Account WHERE Revenue = 75000];
        System.assertEquals(1000, count, 'All 1000 accounts should be inserted');
    }
    
    /**
     * Test: Insufficient permissions
     * Scenario: Error handling
     */
    @isTest
    static void test_InsertWithoutPermission_ThrowsException() {
        // This requires creating a user with restricted permissions
        // Use a mock or actual user query
        
        System.runAs(new User(Id = UserInfo.getUserId())) {
            Account testAccount = new Account(Name = 'Restricted Account');
            
            Test.startTest();
            try {
                insert testAccount;
                // If we get here, exception wasn't thrown
                System.assert(false, 'Expected exception was not thrown');
            } catch (DmlException e) {
                // Assert
                System.assert(e.getMessage().contains('REQUIRED_FIELD_MISSING'));
            }
            Test.stopTest();
        }
    }
    
    /**
     * Test: Update existing records
     * Scenario: Modified records via trigger
     */
    @isTest
    static void test_UpdateAccount_RevenueChange_StatusUpdated() {
        // Arrange
        Account testAccount = [SELECT Id FROM Account WHERE Name = 'Test Account 0' LIMIT 1];
        testAccount.Revenue = 200000;  // Increase revenue
        
        // Act
        Test.startTest();
        update testAccount;
        Test.stopTest();
        
        // Assert
        Account result = [SELECT Status__c FROM Account WHERE Id = :testAccount.Id];
        System.assertEquals('Premium', result.Status__c);
    }
    
    /**
     * Test: Verify related records not affected
     * Scenario: Trigger shouldn't cascade unexpectedly
     */
    @isTest
    static void test_AccountUpdate_ContactsNotModified() {
        // Arrange
        Account account = [SELECT Id FROM Account LIMIT 1];
        Contact contact = new Contact(AccountId = account.Id, LastName = 'TestContact');
        insert contact;
        
        String originalContact = contact.LastName;
        account.Revenue = 150000;
        
        // Act
        Test.startTest();
        update account;
        Test.stopTest();
        
        // Assert
        Contact updatedContact = [SELECT LastName FROM Contact WHERE Id = :contact.Id];
        System.assertEquals(originalContact, updatedContact.LastName, 'Contact should not be modified');
    }
}
```

---

## Test Data Factory Pattern

### Template 2: Reusable Test Data Factory

```apex
/**
 * Test Data Factory
 * Provides reusable methods for creating test data
 * 
 * Usage:
 *   List<Account> accounts = TestDataFactory.createAccounts(10);
 *   Account premium = TestDataFactory.createPremiumAccount();
 */
@isTest
public class TestDataFactory {
    
    // ============================================================
    // ACCOUNT FACTORY METHODS
    // ============================================================
    
    /**
     * Create single account with defaults
     */
    public static Account createAccount() {
        return new Account(
            Name = 'Test Account ' + System.now().getTime(),
            Industry = 'Technology',
            Revenue = 50000
        );
    }
    
    /**
     * Create account with custom values
     */
    public static Account createAccount(Map<String, Object> fieldValues) {
        Account acc = createAccount();
        
        for (String field : fieldValues.keySet()) {
            acc.put(field, fieldValues.get(field));
        }
        
        return acc;
    }
    
    /**
     * Create multiple accounts
     */
    public static List<Account> createAccounts(Integer count) {
        List<Account> accounts = new List<Account>();
        for (Integer i = 0; i < count; i++) {
            accounts.add(createAccount());
        }
        return accounts;
    }
    
    /**
     * Create and insert accounts
     */
    public static List<Account> insertAccounts(Integer count) {
        List<Account> accounts = createAccounts(count);
        insert accounts;
        return accounts;
    }
    
    /**
     * Create premium account (Revenue > $100K)
     */
    public static Account createPremiumAccount() {
        return createAccount(new Map<String, Object>{
            'Name' => 'Premium Account',
            'Revenue' => 150000
        });
    }
    
    /**
     * Create standard account (Revenue < $100K)
     */
    public static Account createStandardAccount() {
        return createAccount(new Map<String, Object>{
            'Name' => 'Standard Account',
            'Revenue' => 50000
        });
    }
    
    // ============================================================
    // CONTACT FACTORY METHODS
    // ============================================================
    
    public static Contact createContact(Id accountId) {
        return new Contact(
            AccountId = accountId,
            LastName = 'TestContact',
            Email = 'test@example.com',
            Phone = '555-1234'
        );
    }
    
    public static List<Contact> createContacts(Id accountId, Integer count) {
        List<Contact> contacts = new List<Contact>();
        for (Integer i = 0; i < count; i++) {
            contacts.add(new Contact(
                AccountId = accountId,
                LastName = 'TestContact ' + i,
                Email = 'test' + i + '@example.com'
            ));
        }
        return contacts;
    }
    
    // ============================================================
    // OPPORTUNITY FACTORY METHODS
    // ============================================================
    
    public static Opportunity createOpportunity(Id accountId) {
        return new Opportunity(
            Name = 'Test Opportunity',
            AccountId = accountId,
            StageName = 'Prospecting',
            CloseDate = System.today().addDays(30),
            Amount = 50000
        );
    }
    
    public static List<Opportunity> createOpportunities(Id accountId, Integer count) {
        List<Opportunity> opps = new List<Opportunity>();
        for (Integer i = 0; i < count; i++) {
            opps.add(new Opportunity(
                Name = 'Test Opportunity ' + i,
                AccountId = accountId,
                StageName = 'Prospecting',
                CloseDate = System.today().addDays(30),
                Amount = 50000 * (i + 1)
            ));
        }
        return opps;
    }
    
    // ============================================================
    // BULK OPERATIONS
    // ============================================================
    
    /**
     * Create accounts with related contacts
     */
    public static List<Account> createAccountsWithContacts(Integer accCount, Integer contactsPerAccount) {
        List<Account> accounts = createAccounts(accCount);
        insert accounts;
        
        List<Contact> contacts = new List<Contact>();
        for (Account acc : accounts) {
            contacts.addAll(createContacts(acc.Id, contactsPerAccount));
        }
        insert contacts;
        
        return accounts;
    }
}
```

---

## Common Test Patterns

### Pattern 1: Trigger Testing

```apex
@isTest
private class Test_OpportunityTrigger {
    
    @testSetup
    static void setup() {
        Account acc = TestDataFactory.createAccount();
        insert acc;
    }
    
    @isTest
    static void test_CreateOpportunity_UpdatesAccountRevenue() {
        Account account = [SELECT Id FROM Account LIMIT 1];
        Opportunity opp = TestDataFactory.createOpportunity(account.Id);
        
        Test.startTest();
        insert opp;
        Test.stopTest();
        
        // Verify trigger updated account
        Account updated = [SELECT AccountRevenue__c FROM Account WHERE Id = :account.Id];
        System.assertEquals(50000, updated.AccountRevenue__c);
    }
}
```

### Pattern 2: Batch Class Testing

```apex
@isTest
private class Test_AccountUpdateBatch {
    
    @testSetup
    static void setup() {
        List<Account> accounts = new List<Account>();
        for (Integer i = 0; i < 100; i++) {
            accounts.add(new Account(
                Name = 'Account ' + i,
                Revenue = 50000 + (i * 1000)
            ));
        }
        insert accounts;
    }
    
    @isTest
    static void test_BatchUpdateStatusForHighRevenueAccounts() {
        Test.startTest();
        AccountUpdateBatch batch = new AccountUpdateBatch();
        Database.executeBatch(batch, 25);
        Test.stopTest();
        
        // Assert
        Integer premiumCount = [SELECT COUNT() FROM Account WHERE Status__c = 'Premium'];
        System.assert(premiumCount > 0, 'Should have updated some accounts to Premium');
    }
}
```

### Pattern 3: API/Service Class Testing

```apex
@isTest
private class Test_AccountService {
    
    @isTest
    static void test_UpdateAccountStatus_Success() {
        Account acc = TestDataFactory.createAccount();
        insert acc;
        
        Test.startTest();
        Boolean result = AccountService.updateStatus(acc.Id, 'Premium');
        Test.stopTest();
        
        System.assert(result, 'Update should succeed');
        Account updated = [SELECT Status__c FROM Account WHERE Id = :acc.Id];
        System.assertEquals('Premium', updated.Status__c);
    }
    
    @isTest
    static void test_UpdateAccountStatus_InvalidId_ReturnsFalse() {
        Test.startTest();
        Boolean result = AccountService.updateStatus('000000000000000', 'Premium');
        Test.stopTest();
        
        System.assert(!result, 'Update with invalid ID should return false');
    }
}
```

### Pattern 4: Exception Handling Testing

```apex
@isTest
private class Test_ErrorHandling {
    
    @isTest
    static void test_InvalidFieldUpdate_ThrowsException() {
        Account acc = new Account();  // Missing required fields
        
        Test.startTest();
        try {
            insert acc;
            System.assert(false, 'Should have thrown exception');
        } catch (DmlException e) {
            System.assert(e.getMessage().contains('REQUIRED_FIELD_MISSING'));
        }
        Test.stopTest();
    }
}
```

---

## Best Practices

### ✅ DO

```apex
// ✅ Use descriptive test method names
test_UpdateAccount_RevenueIncreases_StatusUpdatesToHighValue()

// ✅ Use @testSetup for shared data
@testSetup
static void setup() { ... }

// ✅ Use Test.startTest/stopTest
Test.startTest();
// Code under test here
Test.stopTest();

// ✅ Use assertions with messages
System.assertEquals(expected, actual, 'Clear failure message');

// ✅ Test both positive and negative scenarios
test_HappyPath_Success()
test_InvalidInput_ThrowsException()

// ✅ Use test data factories
Account acc = TestDataFactory.createPremiumAccount();

// ✅ Keep tests small and focused
One test method = One scenario
```

### ❌ DON'T

```apex
// ❌ Use vague test names
test_Update()
test_Trigger()

// ❌ Create data in every test method (use @testSetup)
@isTest
static void test1() {
    Account acc = new Account(...);  // Repeated in every test
    insert acc;
}

// ❌ Trust test without assertions
insert record;
Test.stopTest();
// Where's the assert?

// ❌ Test multiple things in one method
test_UpdateAndDelete_AndNotify()  // Three things!

// ❌ Use hardcoded IDs
Account acc = [SELECT Id FROM Account WHERE Name = '000000000000000'];

// ❌ Ignore test coverage
Test with SeeAllData=true
```

---

## Code Coverage Requirements

**Target Coverage:** 85%+ overall, 95% for critical paths

```bash
# Check coverage during test run
sfdx force:apex:test:run \
  --tests Test_AccountTrigger \
  --codecoverage \
  --resultformat json

# View coverage report
sfdx force:apex:log:get --logid <LOG_ID>
```

---

## Performance Optimization

```apex
// Good: Bulk operations
List<Account> accounts = new List<Account>();
for (Integer i = 0; i < 1000; i++) {
    accounts.add(new Account(Name = 'Acc ' + i));
}
insert accounts;  // Single DML statement

// Bad: Individual DML in loop
for (Integer i = 0; i < 1000; i++) {
    insert new Account(Name = 'Acc ' + i);  // 1000 DML statements!
}
```

---

## AI Integration: Generate Tests from Code

**Using AI Prompt from `ai/AI_PROMPTS_LIBRARY.md` (#3):**

```
Input: Your Apex class
↓
AI Output: Complete test class
↓
Review: Validate AI-generated tests
↓
Customize: Add business-specific scenarios
↓
Commit: Add to repository
```

Example:
```
Prompt: "Generate test class for AccountTrigger that updates 
Account.Status based on revenue. Include happy path, error cases, 
and bulk operations."

AI Output: [Complete test class as shown in Template 1]
```
