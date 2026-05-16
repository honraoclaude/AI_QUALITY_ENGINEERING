# JIRA_AI_INTEGRATION.md

**AI-powered Jira integration for automatic test generation and story analysis**

## Overview

This integration connects Jira to your AI test generation engine, enabling:

1. **Story Created** → AI generates BDD scenarios
2. **Story Updated** → AI updates test cases
3. **Story Ready for Testing** → AI creates test plan
4. **Release Prepared** → AI scores release readiness

---

## Setup: Jira Webhook

### Step 1: Create Jira Webhook

**Jira Settings → System → Webhooks**

```
Webhook Name: AI Test Generation
URL: https://your-api.com/webhooks/jira
Events: 
  - Issue Created
  - Issue Updated
Authentication: Basic Auth
  Username: ai-user@company.com
  Password: [API Token]
```

### Step 2: Configure Events

```json
{
  "events": [
    "jira:issue_created",
    "jira:issue_updated"
  ],
  "jql": "type = Story AND project = PROJ",
  "excludeIssueDetails": false
}
```

---

## Webhook Receiver Implementation

### Python Flask Server

```python
#!/usr/bin/env python3
"""
Jira Webhook Receiver
Listens for Jira story events and triggers AI test generation

Usage:
  python app.py
  
Then configure Jira webhook to POST to: http://your-server:5000/webhooks/jira
"""

from flask import Flask, request, jsonify
import json
import os
import requests
from datetime import datetime
import logging

app = Flask(__name__)
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Configuration
JIRA_URL = os.environ.get('JIRA_URL', 'https://jira.company.com')
JIRA_TOKEN = os.environ.get('JIRA_API_TOKEN')
AI_API_URL = os.environ.get('AI_API_URL', 'http://localhost:3000')
GITHUB_TOKEN = os.environ.get('GITHUB_TOKEN')

# ============================================================
# WEBHOOK HANDLERS
# ============================================================

@app.route('/webhooks/jira', methods=['POST'])
def handle_jira_webhook():
    """Main webhook handler"""
    try:
        payload = request.json
        
        # Log event
        logger.info(f"Jira event received: {payload['event']}")
        logger.info(f"Issue: {payload['issue']['key']} - {payload['issue']['fields']['summary']}")
        
        # Route to appropriate handler
        if payload['webhookEvent'] == 'jira:issue_created':
            handle_issue_created(payload)
        elif payload['webhookEvent'] == 'jira:issue_updated':
            handle_issue_updated(payload)
        
        return jsonify({'status': 'received'}), 200
    
    except Exception as e:
        logger.error(f"Error processing webhook: {e}")
        return jsonify({'status': 'error', 'message': str(e)}), 500


def handle_issue_created(payload):
    """Handle new story creation"""
    issue = payload['issue']
    issue_key = issue['key']
    issue_type = issue['fields']['issuetype']['name']
    summary = issue['fields']['summary']
    description = issue['fields']['description']
    
    # Only process stories
    if issue_type != 'Story':
        logger.info(f"Skipping {issue_type}, only processing Stories")
        return
    
    logger.info(f"Processing new story: {issue_key}")
    
    # Step 1: Extract acceptance criteria
    acceptance_criteria = extract_acceptance_criteria(description)
    
    # Step 2: Generate BDD scenarios
    logger.info("Generating BDD scenarios...")
    scenarios = generate_bdd_scenarios(summary, acceptance_criteria)
    
    # Step 3: Generate test cases
    logger.info("Generating test cases...")
    apex_tests = generate_apex_tests(scenarios)
    jest_tests = generate_jest_tests(scenarios)
    api_tests = generate_api_tests(scenarios)
    
    # Step 4: Create subtasks in Jira
    logger.info("Creating test subtasks...")
    create_test_subtasks(issue_key, scenarios, apex_tests, jest_tests, api_tests)
    
    # Step 5: Comment on story
    logger.info("Adding comment to story...")
    add_jira_comment(
        issue_key,
        f"✅ AI generated {len(scenarios)} BDD scenarios and {len(apex_tests)+len(jest_tests)+len(api_tests)} test cases. Review and approve."
    )
    
    logger.info(f"✅ Story processing complete for {issue_key}")


def handle_issue_updated(payload):
    """Handle story updates"""
    issue = payload['issue']
    issue_key = issue['key']
    status = issue['fields']['status']['name']
    
    logger.info(f"Story updated: {issue_key}, status: {status}")
    
    # If story status changed to "Ready for Testing"
    if status == "Ready for Testing":
        logger.info("Story ready for testing - generating final test plan")
        
        # Generate final test plan
        description = issue['fields']['description']
        acceptance_criteria = extract_acceptance_criteria(description)
        
        test_plan = generate_test_plan(issue_key, acceptance_criteria)
        
        # Update test subtasks
        update_test_subtasks(issue_key, test_plan)
        
        # Add comment
        add_jira_comment(
            issue_key,
            f"📋 Test plan finalized. Ready to begin testing.\n\n{test_plan}"
        )


# ============================================================
# AI INTEGRATION FUNCTIONS
# ============================================================

def generate_bdd_scenarios(summary, acceptance_criteria):
    """Call AI to generate BDD scenarios"""
    
    prompt = f"""Generate 8-10 BDD scenarios for this Salesforce story:

SUMMARY: {summary}

ACCEPTANCE CRITERIA:
{acceptance_criteria}

Requirements:
- Include main flow, alternatives, error cases
- Consider Salesforce patterns (permissions, bulk ops, async)
- Consider data scenarios (empty, large, special chars)
- Format: Gherkin syntax (Feature/Scenario/Given/When/Then)

Output: Valid Gherkin feature file"""
    
    response = requests.post(
        f'{AI_API_URL}/generate',
        json={'prompt': prompt, 'model': 'gpt-4'},
        headers={'Authorization': f'Bearer {GITHUB_TOKEN}'}
    )
    
    if response.status_code == 200:
        result = response.json()
        scenarios = parse_gherkin(result['content'])
        return scenarios
    else:
        logger.error(f"AI generation failed: {response.text}")
        return []


def generate_apex_tests(scenarios):
    """Generate Apex test class"""
    
    prompt = f"""Generate Apex test class for these scenarios:

{scenarios}

Requirements:
- Use @testSetup for shared data
- Include setup, positive, negative, bulk operation tests
- Follow naming: test_Scenario_Condition_Result
- Use System.assert for validations
- @isTest(SeeAllData=false)

Output: Complete Apex test class"""
    
    response = requests.post(
        f'{AI_API_URL}/generate',
        json={'prompt': prompt, 'model': 'gpt-4'}
    )
    
    return response.json() if response.status_code == 200 else None


def generate_jest_tests(scenarios):
    """Generate LWC Jest tests"""
    # Similar to generate_apex_tests
    pass


def generate_api_tests(scenarios):
    """Generate Cypress API tests"""
    # Similar to generate_apex_tests
    pass


def extract_acceptance_criteria(description):
    """Extract AC from story description"""
    if not description:
        return "No acceptance criteria provided"
    
    lines = description.split('\n')
    ac_lines = []
    in_ac = False
    
    for line in lines:
        if 'acceptance criteria' in line.lower():
            in_ac = True
            continue
        if in_ac:
            if line.strip().startswith(('-', '•', '*')):
                ac_lines.append(line.strip())
            elif line.strip() == '':
                continue
            else:
                break
    
    return '\n'.join(ac_lines) if ac_lines else description


def parse_gherkin(gherkin_text):
    """Parse Gherkin and extract scenarios"""
    scenarios = []
    lines = gherkin_text.split('\n')
    
    for line in lines:
        if line.strip().startswith('Scenario:'):
            scenarios.append(line.replace('Scenario:', '').strip())
    
    return scenarios


def generate_test_plan(issue_key, acceptance_criteria):
    """Generate comprehensive test plan"""
    
    prompt = f"""Generate a test plan for Jira issue {issue_key}:

ACCEPTANCE CRITERIA:
{acceptance_criteria}

Provide:
- Test strategy (layers: unit, integration, API, UI)
- Estimated effort (hours)
- Risk assessment
- Test data requirements
- Success criteria

Format as markdown"""
    
    response = requests.post(
        f'{AI_API_URL}/generate',
        json={'prompt': prompt}
    )
    
    return response.json()['content'] if response.status_code == 200 else ""


# ============================================================
# JIRA API FUNCTIONS
# ============================================================

def create_test_subtasks(issue_key, scenarios, apex_tests, jest_tests, api_tests):
    """Create subtasks for each test"""
    
    headers = {
        'Authorization': f'Bearer {JIRA_TOKEN}',
        'Content-Type': 'application/json'
    }
    
    # Create subtask for BDD scenarios
    payload = {
        'fields': {
            'project': {'key': issue_key.split('-')[0]},
            'parent': {'key': issue_key},
            'summary': 'BDD Scenarios (AI-Generated)',
            'description': 'Auto-generated BDD scenarios:\n\n' + '\n'.join(scenarios),
            'issuetype': {'name': 'Sub-task'},
            'assignee': {'name': 'qa-team'}
        }
    }
    
    response = requests.post(
        f'{JIRA_URL}/rest/api/3/issues',
        json=payload,
        headers=headers
    )
    
    if response.status_code == 201:
        logger.info(f"Created subtask: {response.json()['key']}")
    else:
        logger.error(f"Failed to create subtask: {response.text}")


def add_jira_comment(issue_key, comment):
    """Add comment to Jira issue"""
    
    headers = {
        'Authorization': f'Bearer {JIRA_TOKEN}',
        'Content-Type': 'application/json'
    }
    
    payload = {
        'body': {
            'version': 1,
            'type': 'doc',
            'content': [
                {
                    'type': 'paragraph',
                    'content': [
                        {
                            'type': 'text',
                            'text': comment
                        }
                    ]
                }
            ]
        }
    }
    
    response = requests.post(
        f'{JIRA_URL}/rest/api/3/issue/{issue_key}/comments',
        json=payload,
        headers=headers
    )
    
    return response.status_code == 201


def update_test_subtasks(issue_key, test_plan):
    """Update subtasks with final test plan"""
    # Implementation similar to create_test_subtasks
    pass


# ============================================================
# MAIN
# ============================================================

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=False)
```

---

## GitHub Actions Integration

### Workflow: Jira Issue Trigger

```yaml
name: Jira Issue → Test Generation

on:
  workflow_dispatch:
    inputs:
      jira_issue:
        description: 'Jira Issue Key (e.g., PROJ-123)'
        required: true

jobs:
  generate-tests:
    runs-on: ubuntu-latest
    steps:
      - name: Fetch Jira Issue
        id: jira
        run: |
          curl -s -H "Authorization: Bearer ${{ secrets.JIRA_TOKEN }}" \
            https://jira.company.com/rest/api/3/issue/${{ github.event.inputs.jira_issue }} \
            | jq . > issue.json
          
          SUMMARY=$(jq -r '.fields.summary' issue.json)
          DESCRIPTION=$(jq -r '.fields.description' issue.json)
          
          echo "summary=$SUMMARY" >> $GITHUB_OUTPUT
          echo "description=$DESCRIPTION" >> $GITHUB_OUTPUT

      - name: Generate BDD Scenarios
        run: |
          python3 ai/generate_bdd_scenarios.py \
            --summary "${{ steps.jira.outputs.summary }}" \
            --description "${{ steps.jira.outputs.description }}" \
            --output scenarios.feature

      - name: Generate Apex Tests
        run: |
          python3 ai/generate_apex_tests.py \
            --scenarios scenarios.feature \
            --output tests/apex/Generated_Tests.cls

      - name: Create PR with Generated Tests
        run: |
          git checkout -b test/${{ github.event.inputs.jira_issue }}
          git add tests/
          git commit -m "Tests for ${{ github.event.inputs.jira_issue }} [AI-Generated]"
          git push origin test/${{ github.event.inputs.jira_issue }}
          
          gh pr create \
            --title "Tests for ${{ github.event.inputs.jira_issue }}" \
            --body "Auto-generated tests from Jira issue" \
            --base main \
            --head test/${{ github.event.inputs.jira_issue }}
```

---

## Real-World Example

### Story in Jira

```
Issue: PROJ-456
Type: Story
Summary: Bulk Update Account Status by Revenue

Description:
As an Account Manager, I want to bulk-update account statuses 
based on revenue thresholds.

ACCEPTANCE CRITERIA:
- Users can select multiple accounts
- Status changes based on rules (revenue > $100K = Premium)
- Changes logged to audit trail
- Error if user lacks permission
- Large bulk operations complete in < 30 seconds
```

### Automatic Outcomes

**1. Story Created → AI generates BDD scenarios**
```
✅ 8 Gherkin scenarios created
✅ Comment: "✅ AI generated 8 BDD scenarios and 24 test cases"
```

**2. QA Approves → Subtasks created**
```
Subtasks:
├─ BDD Scenarios (AI-Generated) - Assigned to QA
├─ Apex Unit Tests (AI-Generated) - Assigned to QA
├─ LWC Jest Tests (AI-Generated) - Assigned to Dev
└─ API Tests (AI-Generated) - Assigned to QA Automation
```

**3. Dev Starts Coding → AI continues**
```
PR Created: "Tests for PROJ-456"
├─ 24 AI-generated test cases
├─ Ready for review
└─ Pass all linting checks
```

**4. Ready for Testing → Test plan generated**
```
Comment on Jira:
"📋 Test Plan:
- Test Layers: Q1 (8 unit), Q3 (6 API), Q2 (4 manual)
- Estimated Effort: 12 hours
- Risk Assessment: MEDIUM
- Go/No-Go Criteria: [checklist]"
```

---

## Best Practices

✅ **DO**
- Review AI-generated scenarios before approving
- Customize AI output for business context
- Use Jira custom fields to track AI-generation status
- Monitor AI accuracy and improve prompts over time
- Keep AI service running and trained

❌ **DON'T**
- Trust AI output blindly - always review
- Use AI-generated code without testing
- Forget to update historical defect data
- Leave webhook disabled/unconfigured
- Ignore AI errors without learning from them

---

## Troubleshooting

**Issue: Webhook not triggering**
- Check Jira webhook logs: Settings → System → Webhooks → Logs
- Verify webhook URL is accessible
- Check Basic Auth credentials

**Issue: AI tests are low quality**
- Review prompts and add more business context
- Include examples in prompts
- Update AI models with feedback

**Issue: Too many false positives**
- Adjust AI prompt to be more specific
- Add constraints and guardrails
- Require human review before creation
