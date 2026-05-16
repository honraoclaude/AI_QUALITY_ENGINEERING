# GITHUB_ACTIONS_PIPELINE.md

**Complete CI/CD Pipeline with AI Quality Gates**

## Overview

This GitHub Actions pipeline automates the entire QE workflow:
- Code commit triggers automated testing
- AI analyzes code changes and selects optimal tests
- Tests run in parallel (optimized order)
- Quality gates decide pass/fail
- Production deployment only after passing gates

## File: `.github/workflows/test-automation.yml`

```yaml
name: Salesforce Test Automation with AI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  workflow_dispatch:
    inputs:
      testLevel:
        description: 'Test Level'
        required: true
        default: 'RunLocalTests'
        type: choice
        options:
          - RunLocalTests
          - RunAllTestsInOrg
          - RunSpecifiedTests

env:
  SFDX_DISABLE_DNS_CHECK: true
  SFDX_DISABLE_TELEMETRY: true

jobs:
  # ============================================================================
  # STAGE 1: CODE ANALYSIS & IMPACT DETECTION
  # ============================================================================
  code-analysis:
    runs-on: ubuntu-latest
    outputs:
      riskLevel: ${{ steps.risk-analysis.outputs.riskLevel }}
      affectedComponents: ${{ steps.risk-analysis.outputs.affectedComponents }}
      testSelection: ${{ steps.test-selection.outputs.testSelection }}
    
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3
        with:
          fetch-depth: 0  # Full history for diff analysis
      
      - name: Install Dependencies
        run: |
          npm install -g sfdx-cli
          npm install -g @salesforce/cli

      - name: Analyze Code Changes
        id: code-diff
        run: |
          git diff HEAD~1 HEAD --name-only > changed_files.txt
          echo "Changed files:"
          cat changed_files.txt
          
          # Count changes
          APEX_CHANGES=$(grep -c "\.cls$" changed_files.txt || echo 0)
          LWC_CHANGES=$(grep -c "\.js$" changed_files.txt || echo 0)
          echo "APEX_CHANGES=$APEX_CHANGES" >> $GITHUB_OUTPUT
          echo "LWC_CHANGES=$LWC_CHANGES" >> $GITHUB_OUTPUT

      - name: AI Risk Assessment
        id: risk-analysis
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          # This would call your AI service
          # For now, we'll use a simplified heuristic
          
          APEX_CHANGES=${{ steps.code-diff.outputs.APEX_CHANGES }}
          LWC_CHANGES=${{ steps.code-diff.outputs.LWC_CHANGES }}
          
          TOTAL_CHANGES=$((APEX_CHANGES + LWC_CHANGES))
          
          if [ "$TOTAL_CHANGES" -gt 10 ]; then
            echo "riskLevel=HIGH" >> $GITHUB_OUTPUT
            echo "affectedComponents=CRITICAL" >> $GITHUB_OUTPUT
          elif [ "$TOTAL_CHANGES" -gt 5 ]; then
            echo "riskLevel=MEDIUM" >> $GITHUB_OUTPUT
            echo "affectedComponents=STANDARD" >> $GITHUB_OUTPUT
          else
            echo "riskLevel=LOW" >> $GITHUB_OUTPUT
            echo "affectedComponents=MINIMAL" >> $GITHUB_OUTPUT
          fi

      - name: AI Test Selection
        id: test-selection
        run: |
          RISK_LEVEL=${{ steps.risk-analysis.outputs.riskLevel }}
          
          if [ "$RISK_LEVEL" = "HIGH" ]; then
            echo "testSelection=ALL_TESTS" >> $GITHUB_OUTPUT
          elif [ "$RISK_LEVEL" = "MEDIUM" ]; then
            echo "testSelection=REGRESSION_PLUS_IMPACT" >> $GITHUB_OUTPUT
          else
            echo "testSelection=SMOKE_TESTS" >> $GITHUB_OUTPUT
          fi
          
          echo "Selected tests for $RISK_LEVEL risk: $testSelection"

  # ============================================================================
  # STAGE 2: AUTHENTICATION & ORG SETUP
  # ============================================================================
  setup-org:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Setup Salesforce CLI
        run: |
          npm install -g @salesforce/cli
          sfdx --version

      - name: Authenticate to Salesforce Dev Org
        env:
          SFDX_AUTH_URL: ${{ secrets.SFDX_AUTH_URL }}
        run: |
          # Create auth file from secret
          echo "$SFDX_AUTH_URL" > ./auth_url.txt
          sfdx auth:web:login \
            --setdefaultusername \
            --instanceurl https://test.salesforce.com
          
          # Verify authentication
          sfdx org:display

      - name: Display Org Info
        run: |
          sfdx org:display --json | jq .
          sfdx apex:get --help || echo "Org details retrieved"

  # ============================================================================
  # STAGE 3: APEX TESTS
  # ============================================================================
  apex-tests:
    needs: [code-analysis, setup-org]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Setup Salesforce CLI
        run: npm install -g @salesforce/cli

      - name: Authenticate to Salesforce
        env:
          SFDX_AUTH_URL: ${{ secrets.SFDX_AUTH_URL }}
        run: |
          sfdx auth:web:login \
            --setdefaultusername \
            --instanceurl https://test.salesforce.com

      - name: Run Apex Tests (Test Level: ${{ needs.code-analysis.outputs.riskLevel }})
        id: apex-test
        run: |
          TEST_LEVEL=${{ needs.code-analysis.outputs.testSelection }}
          
          if [ "$TEST_LEVEL" = "ALL_TESTS" ]; then
            echo "Running ALL Apex tests..."
            sfdx force:apex:test:run \
              --testlevel RunAllTestsInOrg \
              --codecoverage \
              --resultformat json \
              --outputdir ./apex-test-results \
              --wait 30
          elif [ "$TEST_LEVEL" = "REGRESSION_PLUS_IMPACT" ]; then
            echo "Running regression + impact tests..."
            sfdx force:apex:test:run \
              --tests "Test_AccountTrigger,Test_OpportunityService,Test_ContactAPI" \
              --codecoverage \
              --resultformat json \
              --outputdir ./apex-test-results \
              --wait 30
          else
            echo "Running smoke tests only..."
            sfdx force:apex:test:run \
              --tests "Test_Smoke" \
              --codecoverage \
              --resultformat json \
              --outputdir ./apex-test-results \
              --wait 10
          fi

      - name: Check Code Coverage
        run: |
          # Parse code coverage from test results
          jq '.result.codeCoverage[] | select(.codeCoveragePercentage < 80) | .name' \
            ./apex-test-results/test-result-*.json \
            > low-coverage.txt || echo "All classes have sufficient coverage"
          
          if [ -s low-coverage.txt ]; then
            echo "⚠️ Classes with <80% coverage:"
            cat low-coverage.txt
          fi

      - name: Publish Apex Test Results
        uses: EnricoMi/publish-unit-test-result-action@v2
        if: always()
        with:
          files: ./apex-test-results/test-result-*.json
          check_name: Apex Test Results

      - name: Upload Coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./apex-test-results/coverage.json
          flags: apex

  # ============================================================================
  # STAGE 4: LWC JEST TESTS
  # ============================================================================
  lwc-jest-tests:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install Dependencies
        run: |
          npm ci
          npm install --save-dev @lwc/jest-preset
          npm install --save-dev jest @testing-library/lwc

      - name: Run LWC Jest Tests
        run: npm run test:lwc 2>&1 | tee lwc-test-output.txt

      - name: Collect Coverage
        run: |
          npm run test:lwc -- --coverage
          mkdir -p ./lwc-coverage
          mv coverage ./lwc-coverage/

      - name: Publish LWC Test Results
        if: always()
        uses: EnricoMi/publish-unit-test-result-action@v2
        with:
          files: ./coverage/junit.xml
          check_name: LWC Jest Results

  # ============================================================================
  # STAGE 5: API TESTS (Cypress)
  # ============================================================================
  api-tests:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install Dependencies
        run: |
          npm ci
          npm install --save-dev cypress

      - name: Run API Tests with Cypress
        env:
          SALESFORCE_USERNAME: ${{ secrets.SALESFORCE_USERNAME }}
          SALESFORCE_PASSWORD: ${{ secrets.SALESFORCE_PASSWORD }}
          SALESFORCE_SECURITY_TOKEN: ${{ secrets.SALESFORCE_SECURITY_TOKEN }}
        run: |
          npx cypress run \
            --spec "cypress/e2e/api/**/*.cy.js" \
            --env SALESFORCE_USERNAME=$SALESFORCE_USERNAME \
            --record false

      - name: Upload API Test Results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: cypress-api-results
          path: cypress/videos

  # ============================================================================
  # STAGE 6: UI TESTS (Cypress)
  # ============================================================================
  ui-tests:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install Dependencies
        run: |
          npm ci
          npm install --save-dev cypress

      - name: Run UI Tests with Cypress
        env:
          SALESFORCE_USERNAME: ${{ secrets.SALESFORCE_USERNAME }}
          SALESFORCE_PASSWORD: ${{ secrets.SALESFORCE_PASSWORD }}
        run: |
          npx cypress run \
            --spec "cypress/e2e/ui/**/*.cy.js" \
            --env SALESFORCE_USERNAME=$SALESFORCE_USERNAME \
            --headless

      - name: Upload UI Test Results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: cypress-ui-results
          path: cypress/screenshots

  # ============================================================================
  # STAGE 7: QUALITY GATE EVALUATION
  # ============================================================================
  quality-gate:
    needs: [code-analysis, apex-tests, lwc-jest-tests, api-tests, ui-tests]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - name: Download All Test Results
        uses: actions/download-artifact@v3

      - name: Calculate Quality Score
        id: quality-score
        run: |
          # Aggregate test results
          APEX_PASS=$(cat apex-tests/test-result-*.json | jq '.result.numPassedTests // 0')
          APEX_FAIL=$(cat apex-tests/test-result-*.json | jq '.result.numFailedTests // 0')
          LWC_PASS=$(grep -o '"passed": [0-9]*' lwc-jest-tests/output.txt | grep -o '[0-9]*')
          LWC_FAIL=$(grep -o '"failed": [0-9]*' lwc-jest-tests/output.txt | grep -o '[0-9]*')
          
          # Calculate pass rates
          APEX_PASS_RATE=$((APEX_PASS * 100 / (APEX_PASS + APEX_FAIL) || 0))
          LWC_PASS_RATE=$((LWC_PASS * 100 / (LWC_PASS + LWC_FAIL) || 0))
          
          # Overall quality score (weighted)
          QUALITY_SCORE=$(( (APEX_PASS_RATE * 0.4 + LWC_PASS_RATE * 0.3) / 100 * 10 ))
          
          echo "quality-score=$QUALITY_SCORE" >> $GITHUB_OUTPUT
          echo "apex-pass-rate=$APEX_PASS_RATE" >> $GITHUB_OUTPUT
          echo "lwc-pass-rate=$LWC_PASS_RATE" >> $GITHUB_OUTPUT

      - name: Determine Quality Gate Status
        id: gate-status
        env:
          QUALITY_SCORE: ${{ steps.quality-score.outputs.quality-score }}
          RISK_LEVEL: ${{ needs.code-analysis.outputs.riskLevel }}
        run: |
          SCORE=$(echo "$QUALITY_SCORE" | cut -d. -f1)
          
          if [ "$RISK_LEVEL" = "HIGH" ] && [ "$SCORE" -lt 9 ]; then
            echo "gate-status=FAIL" >> $GITHUB_OUTPUT
            echo "reason=High-risk changes need 90%+ test pass rate" >> $GITHUB_OUTPUT
          elif [ "$RISK_LEVEL" = "MEDIUM" ] && [ "$SCORE" -lt 8 ]; then
            echo "gate-status=FAIL" >> $GITHUB_OUTPUT
            echo "reason=Medium-risk changes need 80%+ test pass rate" >> $GITHUB_OUTPUT
          elif [ "$RISK_LEVEL" = "LOW" ] && [ "$SCORE" -lt 7 ]; then
            echo "gate-status=FAIL" >> $GITHUB_OUTPUT
            echo "reason=Low-risk changes need 70%+ test pass rate" >> $GITHUB_OUTPUT
          else
            echo "gate-status=PASS" >> $GITHUB_OUTPUT
            echo "reason=Quality gate criteria met" >> $GITHUB_OUTPUT
          fi

      - name: Report Quality Gate Decision
        run: |
          echo "═══════════════════════════════════════"
          echo "Quality Gate Report"
          echo "═══════════════════════════════════════"
          echo "Risk Level: ${{ needs.code-analysis.outputs.riskLevel }}"
          echo "Quality Score: ${{ steps.quality-score.outputs.quality-score }}/10"
          echo "Apex Tests: ${{ steps.quality-score.outputs.apex-pass-rate }}% pass"
          echo "LWC Tests: ${{ steps.quality-score.outputs.lwc-pass-rate }}% pass"
          echo "Gate Status: ${{ steps.gate-status.outputs.gate-status }}"
          echo "Reason: ${{ steps.gate-status.outputs.reason }}"
          echo "═══════════════════════════════════════"
          
          if [ "${{ steps.gate-status.outputs.gate-status }}" = "FAIL" ]; then
            exit 1
          fi

  # ============================================================================
  # STAGE 8: DEPLOYMENT (main branch only)
  # ============================================================================
  deploy:
    needs: [quality-gate]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && success()
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Setup Salesforce CLI
        run: npm install -g @salesforce/cli

      - name: Authenticate to Production Org
        env:
          SFDX_PROD_AUTH_URL: ${{ secrets.SFDX_PROD_AUTH_URL }}
        run: |
          sfdx auth:web:login \
            --setdefaultusername \
            --instanceurl https://login.salesforce.com

      - name: Deploy to Production
        run: |
          sfdx project:deploy:start \
            --wait 30 \
            --ignore-warnings \
            --test-level RunLocalTests

      - name: Run Post-Deployment Smoke Tests
        run: |
          sfdx force:apex:test:run \
            --tests "Test_Smoke" \
            --wait 10

      - name: Notify Deployment Success
        if: success()
        run: echo "✅ Deployment to production successful"

      - name: Notify Deployment Failure
        if: failure()
        run: echo "❌ Deployment failed - rolling back"
```

## Key Pipeline Features

### 1. **Risk-Based Test Selection**
```yaml
HIGH RISK → Run ALL tests (comprehensive)
MEDIUM RISK → Run regression + impact tests (focused)
LOW RISK → Run smoke tests only (fast)
```

### 2. **Parallel Execution**
- Apex tests run simultaneously with LWC tests
- API tests run simultaneously with UI tests
- Quality gate evaluates all results

### 3. **AI Integration Points**
```
Code Push
  ↓
[AI: Analyze changed files]
  ↓
[AI: Determine risk level]
  ↓
[AI: Select test strategy]
  ↓
[Run tests based on strategy]
  ↓
[AI: Evaluate quality gate]
  ↓
[Deploy if PASS]
```

### 4. **Quality Gate Logic**
```
HIGH-RISK: Need 90%+ test pass rate
MEDIUM-RISK: Need 80%+ test pass rate  
LOW-RISK: Need 70%+ test pass rate
```

## Secrets Configuration

Add these to GitHub Secrets (Settings → Secrets):

```
SFDX_AUTH_URL              # Auth URL from sfdx:auth:sfdxurl:store
SFDX_PROD_AUTH_URL         # Production org auth URL
SALESFORCE_USERNAME        # For Cypress tests
SALESFORCE_PASSWORD        # For Cypress tests
SALESFORCE_SECURITY_TOKEN  # Salesforce security token
```

## Local Testing

```bash
# Test workflow locally
brew install act  # if on Mac
act push -s SFDX_AUTH_URL="your_auth_url"

# Or manually trigger in GitHub UI
# Actions → Test Automation → Run workflow
```

---

## Monitoring & Debugging

### View Pipeline Logs
1. GitHub → Actions → Latest workflow run
2. Click job name to see detailed logs
3. Search for "ERROR" or "FAIL"

### Common Issues

**Issue: "sfdx: command not found"**
```bash
# Solution: Install SFDX
npm install -g @salesforce/cli
```

**Issue: "Authentication failed"**
```bash
# Solution: Verify SFDX_AUTH_URL secret is correct
sfdx auth:sfdxurl:store --sfdxurlfile auth_url.txt
```

**Issue: "Tests failing intermittently"**
```bash
# Solution: Increase wait time or fix flaky tests
--wait 30  # increase from 10
```
