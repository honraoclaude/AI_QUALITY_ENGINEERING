# LWC_JEST_PATTERNS.md

**Production-ready Lightning Web Component Jest test patterns**

## Quick Start

### Template 1: Basic Component Test

```javascript
import { createElement } from 'lwc';
import MyComponent from 'c/myComponent';

describe('c-my-component', () => {
    
    // Clean up after each test
    afterEach(() => {
        while (document.body.firstChild) {
            document.body.removeChild(document.body.firstChild);
        }
    });

    it('renders component with initial data', () => {
        // Arrange
        const element = createElement('c-my-component', { is: MyComponent });
        
        // Act
        document.body.appendChild(element);
        
        // Assert
        const heading = element.shadowRoot.querySelector('h1');
        expect(heading.textContent).toBe('Welcome');
    });

    it('updates display when property changes', async () => {
        const element = createElement('c-my-component', { is: MyComponent });
        document.body.appendChild(element);
        
        // Act - Change property
        element.title = 'New Title';
        
        // Assert - Wait for re-render
        await element.updateComplete;
        const heading = element.shadowRoot.querySelector('h1');
        expect(heading.textContent).toBe('New Title');
    });

    it('fires event when button clicked', async () => {
        const element = createElement('c-my-component', { is: MyComponent });
        document.body.appendChild(element);
        
        // Arrange - Listen for event
        const eventSpy = jest.fn();
        element.addEventListener('submit', eventSpy);
        
        // Act - Click button
        const button = element.shadowRoot.querySelector('button');
        button.click();
        
        // Assert
        expect(eventSpy).toHaveBeenCalled();
    });
});
```

### Template 2: Component with Apex Method Call

```javascript
import { createElement } from 'lwc';
import AccountDetail from 'c/accountDetail';
import getAccount from '@salesforce/apex/AccountService.getAccount';

// Mock the Apex method
jest.mock('@salesforce/apex/AccountService.getAccount', () => ({
    default: jest.fn()
}));

describe('c-account-detail', () => {
    
    afterEach(() => {
        jest.clearAllMocks();
        while (document.body.firstChild) {
            document.body.removeChild(document.body.firstChild);
        }
    });

    it('displays account details on load', async () => {
        // Arrange - Mock Apex response
        const mockAccount = {
            Id: '001xx000000001',
            Name: 'Acme Corp',
            Industry: 'Technology'
        };
        getAccount.mockResolvedValue(mockAccount);
        
        const element = createElement('c-account-detail', { 
            is: AccountDetail 
        });
        element.accountId = '001xx000000001';
        
        // Act
        document.body.appendChild(element);
        
        // Assert - Wait for Apex call
        await flushPromises();
        const title = element.shadowRoot.querySelector('.account-name');
        expect(title.textContent).toBe('Acme Corp');
    });

    it('displays error when Apex call fails', async () => {
        // Arrange
        const error = new Error('Apex Error');
        getAccount.mockRejectedValue(error);
        
        const element = createElement('c-account-detail', { 
            is: AccountDetail 
        });
        element.accountId = 'invalid-id';
        
        // Act
        document.body.appendChild(element);
        
        // Assert
        await flushPromises();
        const errorMsg = element.shadowRoot.querySelector('.error');
        expect(errorMsg).toBeTruthy();
    });
});

// Helper function to wait for async operations
function flushPromises() {
    return new Promise(resolve => setTimeout(resolve, 0));
}
```

### Template 3: Component with User Interactions

```javascript
import { createElement } from 'lwc';
import SearchComponent from 'c/search';

describe('c-search', () => {
    
    afterEach(() => {
        while (document.body.firstChild) {
            document.body.removeChild(document.body.firstChild);
        }
    });

    it('filters results based on search input', async () => {
        const element = createElement('c-search', { is: SearchComponent });
        
        // Set up initial data
        element.items = [
            { Id: '1', Name: 'Apple' },
            { Id: '2', Name: 'Banana' },
            { Id: '3', Name: 'Apricot' }
        ];
        
        document.body.appendChild(element);
        await element.updateComplete;
        
        // Act - Type in search box
        const searchInput = element.shadowRoot.querySelector('input[type="search"]');
        searchInput.value = 'App';
        searchInput.dispatchEvent(new Event('input'));
        
        // Assert
        await element.updateComplete;
        const results = element.shadowRoot.querySelectorAll('.result-item');
        expect(results.length).toBe(2); // Apple and Apricot
    });

    it('sorts results when sort button clicked', async () => {
        const element = createElement('c-search', { is: SearchComponent });
        element.items = [
            { Id: '1', Name: 'Zebra' },
            { Id: '2', Name: 'Apple' }
        ];
        
        document.body.appendChild(element);
        await element.updateComplete;
        
        // Act
        const sortBtn = element.shadowRoot.querySelector('button[data-test="sort"]');
        sortBtn.click();
        
        // Assert
        await element.updateComplete;
        const results = element.shadowRoot.querySelectorAll('.result-item');
        expect(results[0].textContent).toBe('Apple');
        expect(results[1].textContent).toBe('Zebra');
    });
});
```

---

## Common Test Patterns

### Pattern 1: Testing Conditional Rendering

```javascript
it('shows premium badge for premium accounts', async () => {
    const element = createElement('c-account-card', { is: AccountCard });
    element.account = { Id: '001', Name: 'Premium Corp', IsPremium: true };
    
    document.body.appendChild(element);
    await element.updateComplete;
    
    const badge = element.shadowRoot.querySelector('[data-test="premium-badge"]');
    expect(badge).toBeTruthy();
});

it('hides premium badge for standard accounts', async () => {
    const element = createElement('c-account-card', { is: AccountCard });
    element.account = { Id: '001', Name: 'Standard Corp', IsPremium: false };
    
    document.body.appendChild(element);
    await element.updateComplete;
    
    const badge = element.shadowRoot.querySelector('[data-test="premium-badge"]');
    expect(badge).toBeFalsy();
});
```

### Pattern 2: Testing List Rendering

```javascript
it('renders list of items with for:each', async () => {
    const element = createElement('c-item-list', { is: ItemList });
    element.items = [
        { Id: '1', Name: 'Item 1' },
        { Id: '2', Name: 'Item 2' },
        { Id: '3', Name: 'Item 3' }
    ];
    
    document.body.appendChild(element);
    await element.updateComplete;
    
    const listItems = element.shadowRoot.querySelectorAll('li');
    expect(listItems.length).toBe(3);
    expect(listItems[0].textContent).toContain('Item 1');
});
```

### Pattern 3: Testing Event Emission

```javascript
it('emits itemselected event when item clicked', async () => {
    const element = createElement('c-item-list', { is: ItemList });
    const eventHandler = jest.fn();
    element.addEventListener('itemselected', eventHandler);
    
    element.items = [{ Id: '1', Name: 'Item 1' }];
    document.body.appendChild(element);
    await element.updateComplete;
    
    // Click item
    const item = element.shadowRoot.querySelector('li button');
    item.click();
    
    // Verify event
    expect(eventHandler).toHaveBeenCalledWith(
        expect.objectContaining({
            detail: { itemId: '1' }
        })
    );
});
```

### Pattern 4: Testing with Lightning Data Service

```javascript
import { createElement } from 'lwc';
import AccountForm from 'c/accountForm';
import { updateRecord } from 'lightning/uiRecordApi';

jest.mock('lightning/uiRecordApi', () => ({
    updateRecord: jest.fn().mockResolvedValue({})
}));

it('saves account when form submitted', async () => {
    const element = createElement('c-account-form', { is: AccountForm });
    element.accountId = '001xx000000001';
    
    document.body.appendChild(element);
    await element.updateComplete;
    
    // Fill form
    const nameInput = element.shadowRoot.querySelector('input[name="accountName"]');
    nameInput.value = 'New Account Name';
    nameInput.dispatchEvent(new Event('change'));
    
    // Submit
    const form = element.shadowRoot.querySelector('form');
    form.dispatchEvent(new Event('submit'));
    
    await flushPromises();
    
    // Verify updateRecord was called
    expect(updateRecord).toHaveBeenCalled();
});
```

---

## Best Practices

### ✅ DO

```javascript
// ✅ Use descriptive test names
it('displays account name and industry when data loads', async () => {})

// ✅ Use arrange-act-assert pattern
const element = createElement(...);  // Arrange
element.property = value;            // Act
expect(result).toBe(expected);        // Assert

// ✅ Wait for updates
await element.updateComplete;
await flushPromises();

// ✅ Clean up after each test
afterEach(() => {
    while (document.body.firstChild) {
        document.body.removeChild(document.body.firstChild);
    }
});

// ✅ Mock external dependencies
jest.mock('@salesforce/apex/Service.method');

// ✅ Test user interactions
button.click();
input.dispatchEvent(new Event('change'));
```

### ❌ DON'T

```javascript
// ❌ Test implementation details
expect(component.internalState).toBe(value);

// ❌ Use setTimeout (use flushPromises instead)
setTimeout(() => { expect(...).toBe(...) }, 100);

// ❌ Trust without assertions
document.body.appendChild(element);
// Where's the expect?

// ❌ Mix multiple scenarios in one test
it('works for all cases', async () => {
    // Multiple tests here!
});

// ❌ Don't clean up
it('test 1', () => { ... });  // Leaves DOM dirty
it('test 2', () => { ... });  // Affected by previous test
```

---

## Running Tests

```bash
# Run all tests
npm run test:lwc

# Run specific test file
npm run test:lwc -- AccountDetail.test.js

# Run with coverage
npm run test:lwc -- --coverage

# Run in watch mode (for development)
npm run test:lwc -- --watch

# Debug specific test
npm run test:lwc -- --verbose AccountDetail.test.js
```

---

## Code Coverage Goals

```
Target Coverage: 85%+ 
Statement Coverage: Lines of code executed
Branch Coverage: If/else paths tested
Function Coverage: All functions tested
Line Coverage: All lines executed

Command:
npm run test:lwc -- --coverage
```

---

## AI Integration: Generate LWC Tests

Using AI Prompt from `ai/AI_PROMPTS_LIBRARY.md` (#5):

```
Input: Your LWC component (.js and .html files)
↓
AI Output: Complete Jest test suite
↓
Review: Validate test coverage
↓
Customize: Add business-specific test cases
↓
Run: npm run test:lwc
↓
Commit: Add to repository
```
