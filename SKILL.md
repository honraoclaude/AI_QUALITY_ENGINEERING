# SKILL.md - AI-Powered Quality Engineering Framework

**Framework Version:** 1.0 | **Target:** Salesforce Delivery Teams | **AI Integration Level:** Enterprise-Grade

---

## Table of Contents

1. [Framework Philosophy](#framework-philosophy)
2. [Core Skills & Competencies](#core-skills--competencies)
3. [QE Lifecycle with AI](#qe-lifecycle-with-ai)
4. [Agile Testing Quadrants (AI-Enhanced)](#agile-testing-quadrants-ai-enhanced)
5. [Risk-Based Testing with AI](#risk-based-testing-with-ai)
6. [AI-Powered Quality Gates](#ai-powered-quality-gates)
7. [Best Practices & Anti-Patterns](#best-practices--anti-patterns)

---

## Framework Philosophy

This framework is built on **three core pillars:**

### 1. Automation First, Manual Only Where Necessary
- Every manual test task should first be examined for automation
- AI drives automation decisions
- Manual testing reserved for exploratory, usability, and accessibility testing

### 2. AI as an Intelligent Team Member, Not a Tool
- AI analyzes code changes and suggests test strategies
- AI generates test assets (BDD scenarios, test code, test data)
- AI makes quality decisions (test prioritization, release readiness)
- AI learns from failure patterns

### 3. Risk-Driven Quality Assurance
- Not all tests are equal; AI prioritizes by risk
- High-risk changes get comprehensive testing
- Low-risk changes get targeted testing
- Limited resources → maximum impact

---

## Core Skills & Competencies

### Level 1: Practitioner (QA Engineer)
**Time to Mastery:** 1-2 weeks

**Must Know:**
- [ ] Salesforce fundamentals (orgs, metadata, deployments)
- [ ] Gherkin/BDD syntax
- [ ] Apex test basics
- [ ] LWC component testing concepts
- [ ] GitHub basics (clone, commit, PR)

**Must Do:**
- [ ] Write 5 Apex test classes using templates
- [ ] Create 10 BDD scenarios using AI generation
- [ ] Execute local test runs with SFDX
- [ ] Submit PRs with test code

**AI Skills:**
- [ ] Use AI prompts to generate Apex tests (templates in `ai/AI_PROMPTS_LIBRARY.md`)
- [ ] Generate BDD scenarios from user stories using AI
- [ ] Understand AI limitations and validate outputs

**Example:** Generate an Apex test class for a custom controller:
```
Prompt: "I have a Salesforce Apex controller that updates Account records. 
Generate a complete test class following best practices, including positive, 
negative, and edge cases. Use System.assert for all validations."

AI Output: Generates ~50-line test class with setUp method, multiple test cases
Your Task: Review, validate, adjust for business logic
```

---

### Level 2: Advanced (Senior QA / Test Lead)
**Time to Mastery:** 3-6 months

**Must Know:**
- [ ] Full Salesforce testing stack (Apex, LWC, API, UI)
- [ ] CI/CD pipeline design and GitHub Actions
- [ ] Test data management strategies
- [ ] Defect prediction and risk scoring
- [ ] Jira automation and webhook integration

**Must Do:**
- [ ] Design test strategies for complex features
- [ ] Build AI-assisted 3-Amigo sessions
- [ ] Implement defect prediction models
- [ ] Create test prioritization algorithms
- [ ] Mentor practitioners on AI-assisted testing

**AI Skills:**
- [ ] Train defect prediction models using historical data
- [ ] Implement code change impact analysis
- [ ] Design AI prompts for complex test generation
- [ ] Interpret AI recommendations and override when needed

**Example:** Design a risk-based test strategy:
```
Input: 50 Apex classes modified in release
AI Analysis:
  - Identifies 8 high-risk classes (financial calculations)
  - Identifies 12 medium-risk classes (customer-facing features)
  - Identifies 30 low-risk classes (utilities, helpers)
Your Recommendation: Test high & medium-risk thoroughly, 
                     sample low-risk classes
Expected Test Time: 4 hours (vs 12 without prioritization)
```

---

### Level 3: Expert (QE Lead / Framework Architect)
**Time to Mastery:** 6-12 months

**Must Know:**
- [ ] Enterprise DevOps patterns and GitOps
- [ ] ML model training and evaluation
- [ ] Test analytics and reporting
- [ ] Org-wide quality strategy
- [ ] Enterprise integration patterns

**Must Do:**
- [ ] Design enterprise QE strategy (multi-team, multi-org)
- [ ] Build ML models for defect prediction
- [ ] Create enterprise dashboards and KPIs
- [ ] Establish AI governance and guardrails
- [ ] Design and mentor QE community

**AI Skills:**
- [ ] Design and train advanced ML models
- [ ] Evaluate AI model performance
- [ ] Design AI governance frameworks
- [ ] Create AI-powered quality intelligence platforms

---

## QE Lifecycle with AI

```
┌─────────────────────────────────────────────────────────────────┐
│                    QE LIFECYCLE (AI-ENHANCED)                   │
└─────────────────────────────────────────────────────────────────┘

Stage 1: STORY READINESS (AI-Assisted)
├─ Input: Jira Epic/Story with acceptance criteria
├─ AI Task 1: Analyze acceptance criteria completeness
├─ AI Task 2: Identify test scenarios (generate BDD sketches)
├─ AI Task 3: Score story testability (1-10)
├─ Output: BDD scenarios, test plan skeleton, risk score
└─ Decision: Ready/Not Ready

Stage 2: TEST DESIGN (AI-Generated)
├─ Input: Approved story + BDD scenarios
├─ AI Task 1: Generate detailed test scenarios from BDD
├─ AI Task 2: Create test data requirements
├─ AI Task 3: Identify automation vs manual tests
├─ Human Validation: QA Engineer reviews & refines AI output
├─ Output: Complete test plan, test cases, test data definitions
└─ Decision: Ready for implementation

Stage 3: TEST IMPLEMENTATION (AI-Assisted)
├─ Input: Test cases + implementation framework
├─ AI Task 1: Generate Apex test class skeleton
├─ AI Task 2: Generate LWC Jest test suite
├─ AI Task 3: Generate API test scenarios
├─ Human Implementation: QA Engineer fills in specific logic
├─ Output: Test code in feature branch
└─ Decision: Code review → merge to main

Stage 4: CODE REVIEW & QA (AI-Analyzed)
├─ Input: Pull request with code + tests
├─ AI Task 1: Analyze code change impact
├─ AI Task 2: Suggest additional test scenarios
├─ AI Task 3: Flag risky patterns in code
├─ AI Task 4: Score defect prediction (likelihood)
├─ Human Review: Code review + test coverage analysis
├─ Output: PR approval, defect risk score
└─ Decision: Merge/Request Changes

Stage 5: TEST EXECUTION (AI-Optimized)
├─ Input: GitHub push or manual trigger
├─ AI Task 1: Select regression tests (impact-based)
├─ AI Task 2: Prioritize tests by risk & failure history
├─ Execution: Run Apex tests, LWC Jest, API tests, UI tests
├─ Output: Test results, execution metrics
└─ Decision: Pass/Fail

Stage 6: QUALITY GATE (AI-Driven)
├─ Input: Test results, code coverage, defect predictions
├─ AI Task 1: Calculate quality score (coverage + defects + tests)
├─ AI Task 2: Evaluate against release criteria
├─ AI Task 3: Flag regressions or anomalies
├─ Human Decision: Final go/no-go decision
├─ Output: Quality gate report
└─ Decision: Release/Hold

Stage 7: RELEASE & MONITORING (AI-Aware)
├─ Input: Deployed code to production
├─ AI Task 1: Monitor production errors vs predictions
├─ AI Task 2: Correlate failures to test gaps
├─ AI Task 3: Update defect prediction model
├─ Monitoring: Production metrics, error rates
├─ Output: Post-release quality report
└─ Learning: Feedback loop → next iteration
```

---

## Agile Testing Quadrants (AI-Enhanced)

The **Agile Testing Quadrants** (Brian Marick) define what tests to run and when. AI enhances each quadrant:

```
                SUPPORTS THE TEAM          CRITIQUES THE PRODUCT
                    (Internal)                    (External)
          
AUTOMATED  ┌────────────────────────┬────────────────────────┐
(Fast)     │  Q1: UNIT & COMPONENT  │  Q3: ACCEPTANCE & API  │
           │  (AI-Generated)        │  (AI-Selected)         │
           │                        │                        │
           │ • Apex unit tests      │ • BDD scenarios        │
           │ • LWC component tests  │ • API contract tests   │
           │ • Service layer tests  │ • End-to-end flows     │
           │                        │                        │
           │ AI Role:               │ AI Role:               │
           │ - Generate from code   │ - Select based on risk │
           │ - Detect flakiness     │ - Predict failures     │
           │ - Optimize coverage    │ - Prioritize by impact │
           ├────────────────────────┼────────────────────────┤
           │  Q2: EXPLORATORY       │  Q4: PERFORMANCE      │
MANUAL     │  TESTING               │  & SECURITY TESTING   │
(Slow)     │  (AI-Guided)          │  (AI-Monitored)       │
           │                        │                        │
           │ • User workflows       │ • Load testing         │
           │ • Accessibility        │ • Security scanning    │
           │ • Usability            │ • Data privacy         │
           │                        │                        │
           │ AI Role:               │ AI Role:               │
           │ - Generate test ideas  │ - Monitor in prod      │
           │ - Suggest edge cases   │ - Detect anomalies     │
           │ - Risk assessment      │ - Predict issues       │
           └────────────────────────┴────────────────────────┘
```

### AI Integration by Quadrant

**Q1: Unit & Component Tests (AI-Generated)**
```
Goal: Fast automated testing of individual components
AI Role: Generate comprehensive test suites automatically

Example Workflow:
1. Developer writes Apex class
2. AI generates: constructor tests, method tests, error cases
3. Developer reviews & customizes
4. Test runs in <2 minutes
5. AI detects flaky tests, suggests improvements

AI Prompt:
"Generate a comprehensive Apex test class for this Account 
service class. Include positive cases, negative cases, error 
handling, and edge cases. Use @testSetup for shared test data."
```

**Q3: Acceptance & API Tests (AI-Selected)**
```
Goal: Validate business requirements and contracts
AI Role: Select most impactful tests based on changes

Example Workflow:
1. Code change pushed to GitHub
2. AI analyzes: "3 APIs modified, 12 stories affected"
3. AI selects: 8 core acceptance tests, 5 regression tests
4. Tests execute in ~5 minutes (vs 20 without selection)
5. Pass/Fail → quality gate decision

AI Algorithm:
- Map code changes to user stories
- Score each story's business impact
- Select tests for high-impact stories
- Include regression tests for modified classes
```

**Q2: Exploratory Testing (AI-Guided)**
```
Goal: Find unexpected issues, usability problems
AI Role: Guide humans toward high-risk areas

Example Workflow:
1. QA starts testing new feature
2. AI shows: "Similar feature in Q3 had 4 defects related to:"
   - User permissions
   - Large data sets
   - Concurrent access
3. QA focuses on these areas
4. QA finds 2 additional issues
5. Issues logged with AI context analysis

AI Guidance:
- Historical failure patterns
- Risk scoring
- Edge case suggestions
- Similar feature comparisons
```

**Q4: Performance & Security (AI-Monitored)**
```
Goal: Detect performance degradation, security issues
AI Role: Monitor production, detect anomalies

Example Workflow:
1. Code deployed to production
2. AI monitors: Response times, error rates, security events
3. AI detects: "Query response time +150ms (statistically significant)"
4. AI correlates: "Change to Account__c.lookup__c likely cause"
5. Alert team, suggest rollback
6. Issue tracked → Q1 unit test added

AI Monitoring:
- Performance baseline comparison
- Error rate anomalies
- Security event correlation
- Automated alerting
```

---

## Risk-Based Testing with AI

### Core Concept

**Not all tests are equal.** Risk-based testing (RBT) focuses resources on highest-impact areas.

```
Test Resources (Limited)
        ↓
   [AI Analysis]
        ↓
  ┌─────┴──────┐
  ↓            ↓
HIGH RISK   LOW RISK
 100 tests   200 tests
 Execute     Sample (10%)
   ↓            ↓
SAME RESOURCE ALLOCATION ✓
SAME RISK COVERAGE ✓
SAVED TIME ✓
```

### AI Risk Scoring Algorithm

```
RISK SCORE = (
    Code_Change_Impact × 0.4 +
    Feature_Criticality × 0.25 +
    Failure_History × 0.2 +
    Test_Coverage_Gap × 0.15
) 

Where:
- Code_Change_Impact (0-10): How many components affected?
- Feature_Criticality (0-10): Business impact if fails? (Revenue, Legal, UX)
- Failure_History (0-10): How often does this area fail? (Historical data)
- Test_Coverage_Gap (0-10): % of code path uncovered?

Result:
- 8-10: High Risk → Execute all tests, require sign-off
- 5-7: Medium Risk → Execute acceptance + regression sample
- 0-4: Low Risk → Execute unit tests only
```

### 3-Amigo Session Enhancement with AI

**Traditional 3-Amigo Session:**
```
PO: "User should be able to export account data"
Dev: "OK, we'll add CSV export button"
QA: "How about error cases?"
(discussion, manual notes)
→ Manual test cases written
→ Often incomplete or missed edge cases
```

**AI-Enhanced 3-Amigo Session:**
```
1. BEFORE MEETING:
   AI generates from story:
   - 12 BDD scenarios
   - Test data requirements
   - Risk assessment
   - Similar feature comparisons

2. DURING MEETING:
   PO: "This scenario is correct?" ✓
   Dev: "We can implement this way" ✓
   QA: "Need to add permission checks?" ✓
   
   AI updates scenarios in real-time

3. AFTER MEETING:
   AI output:
   - Finalized BDD scenarios
   - Acceptance criteria mapped to tests
   - Risk coverage assessment
   - Ready-to-implement test cases
   
   Result: 50% faster, 30% more thorough
```

---

## AI-Powered Quality Gates

Quality gates determine: **Can we release?**

### Traditional Quality Gate
```
Criteria:
- Test execution: Pass/Fail
- Code coverage: > 80%
- Defect count: < 5 critical
- Performance: Within 10%

Problem: Manual, subjective, reactive
Result: Sometimes releases bad code, sometimes blocks good code
```

### AI-Powered Quality Gate
```
Criteria (Automated & Intelligent):

1. CODE QUALITY SCORE (Automated)
   = (Test Pass Rate × 0.3) +
     (Code Coverage × 0.2) +
     (Static Analysis Score × 0.2) +
     (Defect Prediction Score × 0.3)

2. CHANGE IMPACT ASSESSMENT (AI-Analyzed)
   - High Risk Changes: Require 95%+ test pass rate
   - Medium Risk: Require 90%+ test pass rate
   - Low Risk: Require 85%+ test pass rate

3. REGRESSION ANALYSIS (AI-Scored)
   - Similar changes in past: +X% quality requirement
   - New area: -Y% requirement (exploratory)

4. ANOMALY DETECTION (AI-Flagged)
   - Unexpected test failures
   - Code coverage drops
   - Performance degradation
   - Dependency issues

5. RELEASE READINESS (AI-Calculated)
   If ALL pass:
   ✅ RELEASE APPROVED
   
   If ANY fail:
   🔴 BLOCKED + AI explanation:
      "High-risk financial calculations have 2 untested 
       edge cases. Required coverage: 95%, actual: 88%"
```

---

## Best Practices & Anti-Patterns

### ✅ Best Practices

| Practice | Why | Example |
|----------|-----|---------|
| **AI Review Before Execute** | AI can spot issues before test run | AI flags: "Test mocking not set up correctly" |
| **Fail Fast** | Run fast tests first | Q1 unit tests (2 min) before Q3 API tests (10 min) |
| **Measure Everything** | Can't improve what you don't measure | Track: Pass rate, execution time, coverage, flakiness |
| **Automate Detection** | AI finds patterns humans miss | AI identifies: "Tests fail on Fridays with high variance" |
| **Use AI for the Repetitive** | Free humans for critical thinking | AI generates: 100 test cases, human refines 5 key ones |
| **Prioritize by Risk** | Limited resources → maximum impact | High-risk: 100% coverage, Low-risk: 10% coverage |
| **Leverage Historical Data** | Past failures predict future ones | Feature X failed Q2 → Extra tests Q3 → Pass Q4 |
| **Test the Test Code** | Test code is production code | Code review all test implementations |

### ❌ Anti-Patterns to Avoid

| Anti-Pattern | Problem | Solution |
|--------------|---------|----------|
| **Test Everything Equally** | Wastes resources on low-impact areas | Use AI risk scoring → prioritize |
| **Manual Test Planning** | Slow, incomplete, inconsistent | Use AI BDD generation + validation |
| **Ignore Test Flakiness** | Flaky tests undermine trust | AI detects flakiness → quarantine or fix |
| **No Test Reuse** | Rebuild tests for each release | Create test templates → AI generates variants |
| **Manual Quality Gate** | Subjective, inconsistent, slow | Automate with AI quality scoring |
| **Isolated Test Teams** | QA doesn't talk to Dev | 3-Amigo + AI creates shared understanding |
| **No Historical Learning** | Repeat same mistakes | AI learns from failures → predicts next ones |
| **Test After Development** | Late defect detection = expensive | Test alongside development (shift-left) |

---

## AI Capabilities Maturity Model

```
LEVEL 0: NO AI (Traditional QE)
├─ Manual test planning
├─ Manual test case creation
├─ Run all tests every time
├─ Manual quality decisions
└─ Time: High, Cost: High, Quality: Variable

LEVEL 1: AI PROMPTING (This Framework - Weekend)
├─ AI generates BDD scenarios (copy-paste prompts)
├─ AI generates Apex test classes
├─ AI suggests test cases
├─ Human makes all decisions
└─ Time: Reduced 30%, Cost: Same, Quality: Improved

LEVEL 2: AI AUTOMATION (Weeks 2-4)
├─ AI auto-generates and validates BDD scenarios
├─ Jira webhook → auto-generated tests
├─ AI selects regression tests based on changes
├─ AI scores release readiness (advisory)
└─ Time: Reduced 50%, Cost: Reduced, Quality: Significantly Improved

LEVEL 3: AI DECISION-MAKING (Months 2-3)
├─ AI makes test selection decisions (humans override)
├─ AI scores quality gates (advisory)
├─ AI predicts defects in code changes
├─ AI optimizes test suite (removes redundant tests)
└─ Time: Reduced 60%, Cost: Significantly Reduced, Quality: High

LEVEL 4: AUTONOMOUS AI (Months 4+)
├─ AI fully manages test strategy
├─ AI makes release decisions (with human approval)
├─ AI predicts and prevents defects
├─ AI optimizes resources automatically
└─ Time: Minimal, Cost: Very Low, Quality: Consistently High

THIS FRAMEWORK TARGETS: L1 (Weekend) → L2 (Month 1) → L3 (Month 3) → L4 (Quarter 2)
```

---

## Next Steps

1. **Immediate (Today)**
   - Read this document
   - Share with team
   - Identify your starting level (L0-L4)

2. **This Week**
   - Set up GitHub + SFDX + AI tool
   - Run first AI prompt from `ai/AI_PROMPTS_LIBRARY.md`
   - Generate first BDD scenarios

3. **This Month**
   - Implement full workflow from README
   - Track time saved vs. traditional QE
   - Measure quality improvements

4. **This Quarter**
   - Build defect prediction model
   - Implement intelligent regression selection
   - Release readiness dashboard

---

## Resources

- **AI Prompts Library:** [ai/AI_PROMPTS_LIBRARY.md](../ai/AI_PROMPTS_LIBRARY.md)
- **Test Patterns:** [salesforce/APEX_TEST_PATTERNS.md](../salesforce/APEX_TEST_PATTERNS.md)
- **Workflow Automation:** [workflows/GITHUB_ACTIONS_PIPELINE.md](../workflows/GITHUB_ACTIONS_PIPELINE.md)
- **Release Readiness:** [ai/RELEASE_READINESS_SCORING.md](../ai/RELEASE_READINESS_SCORING.md)
