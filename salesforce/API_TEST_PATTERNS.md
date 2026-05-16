# API_TEST_PATTERNS.md

**RESTful and GraphQL API testing patterns for Salesforce**

## Quick Start

### Template: REST API Test with Cypress

```javascript
// cypress/e2e/api/accounts.cy.js

describe('Account API Tests', () => {
    
    const BASE_URL = Cypress.env('SALESFORCE_INSTANCE');
    const ACCESS_TOKEN = Cypress.env('SALESFORCE_TOKEN');
    
    beforeEach(() => {
        cy.log('Setting up test data');
    });
    
    // =========================================================
    // POSITIVE TESTS
    // =========================================================
    
    it('GET /services/apexrest/accounts returns 200', () => {
        cy.request({
            method: 'GET',
            url: `${BASE_URL}/services/apexrest/accounts`,
            headers: {
                'Authorization': `Bearer ${ACCESS_TOKEN}`,
                'Content-Type': 'application/json'
            }
        }).then((response) => {
            expect(response.status).to.eq(200);
            expect(response.body).to.be.an('array');
            expect(response.body[0]).to.have.property('Id');
            expect(response.body[0]).to.have.property('Name');
        });
    });
    
    it('POST /services/apexrest/accounts creates new account', () => {
        const newAccount = {
            Name: 'API Test Account ' + Date.now(),
            Industry: 'Technology',
            Revenue: 100000
        };
        
        cy.request({
            method: 'POST',
            url: `${BASE_URL}/services/apexrest/accounts`,
            headers: { 'Authorization': `Bearer ${ACCESS_TOKEN}` },
            body: newAccount
        }).then((response) => {
            expect(response.status).to.eq(201);
            expect(response.body).to.have.property('Id');
            expect(response.body.Name).to.eq(newAccount.Name);
            
            // Save ID for cleanup
            cy.wrap(response.body.Id).as('accountId');
        });
    });
    
    it('GET /services/apexrest/accounts/[ID] returns account', function() {
        const accountId = this.accountId;
        
        cy.request({
            method: 'GET',
            url: `${BASE_URL}/services/apexrest/accounts/${accountId}`,
            headers: { 'Authorization': `Bearer ${ACCESS_TOKEN}` }
        }).then((response) => {
            expect(response.status).to.eq(200);
            expect(response.body.Id).to.eq(accountId);
        });
    });
    
    it('PATCH /services/apexrest/accounts/[ID] updates account', function() {
        const accountId = this.accountId;
        const updates = { Revenue: 250000 };
        
        cy.request({
            method: 'PATCH',
            url: `${BASE_URL}/services/apexrest/accounts/${accountId}`,
            headers: { 'Authorization': `Bearer ${ACCESS_TOKEN}` },
            body: updates
        }).then((response) => {
            expect(response.status).to.eq(200);
            expect(response.body.Revenue).to.eq(250000);
        });
    });
    
    it('DELETE /services/apexrest/accounts/[ID] deletes account', function() {
        const accountId = this.accountId;
        
        cy.request({
            method: 'DELETE',
            url: `${BASE_URL}/services/apexrest/accounts/${accountId}`,
            headers: { 'Authorization': `Bearer ${ACCESS_TOKEN}` }
        }).then((response) => {
            expect(response.status).to.eq(204);
        });
    });
    
    // =========================================================
    // NEGATIVE TESTS
    // =========================================================
    
    it('GET invalid ID returns 404', () => {
        cy.request({
            method: 'GET',
            url: `${BASE_URL}/services/apexrest/accounts/invalid-id`,
            headers: { 'Authorization': `Bearer ${ACCESS_TOKEN}` },
            failOnStatusCode: false
        }).then((response) => {
            expect(response.status).to.eq(404);
            expect(response.body).to.have.property('error');
        });
    });
    
    it('POST missing required field returns 400', () => {
        const invalidAccount = {
            // Missing required 'Name' field
            Industry: 'Technology'
        };
        
        cy.request({
            method: 'POST',
            url: `${BASE_URL}/services/apexrest/accounts`,
            headers: { 'Authorization': `Bearer ${ACCESS_TOKEN}` },
            body: invalidAccount,
            failOnStatusCode: false
        }).then((response) => {
            expect(response.status).to.eq(400);
            expect(response.body.error).to.include('Name is required');
        });
    });
    
    it('Request without auth token returns 401', () => {
        cy.request({
            method: 'GET',
            url: `${BASE_URL}/services/apexrest/accounts`,
            failOnStatusCode: false
        }).then((response) => {
            expect(response.status).to.eq(401);
        });
    });
    
    // =========================================================
    // PERFORMANCE TESTS
    // =========================================================
    
    it('GET large dataset responds in < 2 seconds', () => {
        const startTime = Date.now();
        
        cy.request({
            method: 'GET',
            url: `${BASE_URL}/services/apexrest/accounts?limit=1000`,
            headers: { 'Authorization': `Bearer ${ACCESS_TOKEN}` }
        }).then((response) => {
            const responseTime = Date.now() - startTime;
            expect(responseTime).to.be.lessThan(2000);
            expect(response.status).to.eq(200);
        });
    });
    
    // =========================================================
    // DATA VALIDATION TESTS
    // =========================================================
    
    it('Response data matches expected schema', () => {
        cy.request({
            method: 'GET',
            url: `${BASE_URL}/services/apexrest/accounts`,
            headers: { 'Authorization': `Bearer ${ACCESS_TOKEN}` }
        }).then((response) => {
            response.body.forEach(account => {
                expect(account).to.have.property('Id');
                expect(account.Id).to.be.a('string');
                expect(account).to.have.property('Name');
                expect(account.Name).to.be.a('string');
                expect(account).to.have.property('Industry');
            });
        });
    });
});
```

---

## Apex REST Service Example (What We're Testing)

```apex
@RestResource(urlMapping='/accounts/*')
global class AccountRestService {
    
    @HttpGet
    global static List<Account> getAccounts() {
        Integer limitParam = RestContext.request.getParameter('limit');
        Integer lim = limitParam != null ? Integer.valueOf(limitParam) : 100;
        
        return [SELECT Id, Name, Industry, Revenue FROM Account LIMIT :lim];
    }
    
    @HttpPost
    global static Account createAccount(String name, String industry, Decimal revenue) {
        if (String.isEmpty(name)) {
            throw new IllegalArgumentException('Name is required');
        }
        
        Account acc = new Account(Name = name, Industry = industry, Revenue = revenue);
        insert acc;
        return acc;
    }
    
    @HttpPatch
    global static Account updateAccount() {
        RestRequest req = RestContext.request;
        String accountId = req.requestURI.substring(req.requestURI.lastIndexOf('/') + 1);
        
        Map<String, Object> updates = (Map<String, Object>) JSON.deserializeUntyped(req.requestBody.toString());
        
        Account acc = [SELECT Id FROM Account WHERE Id = :accountId];
        for (String field : updates.keySet()) {
            acc.put(field, updates.get(field));
        }
        update acc;
        
        return acc;
    }
    
    @HttpDelete
    global static void deleteAccount() {
        RestRequest req = RestContext.request;
        String accountId = req.requestURI.substring(req.requestURI.lastIndexOf('/') + 1);
        
        Account acc = [SELECT Id FROM Account WHERE Id = :accountId];
        delete acc;
    }
}
```

---

## GraphQL Testing

### Template: GraphQL Query Test

```javascript
// cypress/e2e/api/graphql.cy.js

describe('Salesforce GraphQL API', () => {
    
    const GRAPHQL_ENDPOINT = `${Cypress.env('SALESFORCE_INSTANCE')}/services/data/graphql`;
    const ACCESS_TOKEN = Cypress.env('SALESFORCE_TOKEN');
    
    it('Query accounts returns correct fields', () => {
        const query = `
            query {
                uiapi {
                    query {
                        Account(first: 10) {
                            edges {
                                node {
                                    Id
                                    Name {
                                        value
                                    }
                                    Industry {
                                        value
                                    }
                                    Revenue {
                                        value
                                    }
                                }
                            }
                        }
                    }
                }
            }
        `;
        
        cy.request({
            method: 'POST',
            url: GRAPHQL_ENDPOINT,
            headers: {
                'Authorization': `Bearer ${ACCESS_TOKEN}`,
                'Content-Type': 'application/json'
            },
            body: { query }
        }).then((response) => {
            expect(response.status).to.eq(200);
            expect(response.body.data).to.exist;
            expect(response.body.data.uiapi.query.Account.edges).to.be.an('array');
        });
    });
    
    it('GraphQL handles invalid query', () => {
        const query = `
            query {
                invalidField {
                    id
                }
            }
        `;
        
        cy.request({
            method: 'POST',
            url: GRAPHQL_ENDPOINT,
            headers: {
                'Authorization': `Bearer ${ACCESS_TOKEN}`,
                'Content-Type': 'application/json'
            },
            body: { query },
            failOnStatusCode: false
        }).then((response) => {
            expect(response.body.errors).to.exist;
            expect(response.body.errors[0].message).to.include('invalidField');
        });
    });
});
```

---

## Contract Testing

### Template: API Contract Test

```javascript
// cypress/e2e/api/contract.cy.js

describe('Account API Contract', () => {
    
    const CONTRACT = {
        GET: {
            response: {
                status: 200,
                body: {
                    type: 'array',
                    items: {
                        type: 'object',
                        properties: {
                            Id: { type: 'string' },
                            Name: { type: 'string' },
                            Industry: { type: 'string' },
                            Revenue: { type: 'number' }
                        },
                        required: ['Id', 'Name']
                    }
                }
            }
        },
        POST: {
            request: {
                Name: 'string (required)',
                Industry: 'string (optional)',
                Revenue: 'number (optional)'
            },
            response: {
                status: 201,
                body: {
                    Id: 'string',
                    Name: 'string'
                }
            }
        }
    };
    
    it('GET response matches contract', () => {
        cy.request({
            method: 'GET',
            url: `${Cypress.env('SALESFORCE_INSTANCE')}/services/apexrest/accounts`,
            headers: { 'Authorization': `Bearer ${Cypress.env('SALESFORCE_TOKEN')}` }
        }).then((response) => {
            // Verify status
            expect(response.status).to.eq(CONTRACT.GET.response.status);
            
            // Verify response is array
            expect(response.body).to.be.an('array');
            
            // Verify each item matches schema
            response.body.forEach(item => {
                expect(item).to.have.all.keys('Id', 'Name', 'Industry', 'Revenue', 'AccountNumber');
            });
        });
    });
});
```

---

## Best Practices

### ✅ DO

```javascript
// ✅ Use environment variables for sensitive data
const token = Cypress.env('SALESFORCE_TOKEN');

// ✅ Test both happy path and error cases
it('success case: returns 200', () => { ... });
it('error case: returns 400', () => { ... });

// ✅ Validate response schema and data
expect(response.body).to.have.property('Id');
expect(response.body.Id).to.be.a('string');

// ✅ Use meaningful assertion messages
expect(response.status).to.eq(200, 'Account API should return 200');

// ✅ Clean up test data
afterEach(() => {
    cy.deleteTestData('@accountId');
});
```

### ❌ DON'T

```javascript
// ❌ Hardcode credentials
const token = 'Bearer 00D00000000IZ3EAAW!AQcA...';

// ❌ Only test happy path
it('works', () => { ... });

// ❌ Skip validation
cy.request(...).then((response) => {
    // No assertions!
});

// ❌ Use flaky timeouts
cy.wait(1000);  // Random wait

// ❌ Leave test data behind
// No cleanup after test
```

---

## Integration with CI/CD

### GitHub Actions

```yaml
- name: Run API Tests
  run: |
    npx cypress run \
      --spec "cypress/e2e/api/**/*.cy.js" \
      --env SALESFORCE_INSTANCE=${{ secrets.SALESFORCE_INSTANCE }},SALESFORCE_TOKEN=${{ secrets.SALESFORCE_TOKEN }}
```

---

## Using AI to Generate API Tests

**Prompt from `ai/AI_PROMPTS_LIBRARY.md` (#6):**

```
Generate API tests for this Salesforce REST endpoint:

API Endpoint: /services/apexrest/accounts
Methods: GET (all), GET (by ID), POST (create), PATCH (update)
Auth: OAuth Bearer token
Response: JSON

Test Requirements:
- Test successful requests (200, 201)
- Test error responses (400, 401, 404)
- Test validation
- Test with various payloads
- Test performance

Tool: Cypress

Output: Complete test file
```
