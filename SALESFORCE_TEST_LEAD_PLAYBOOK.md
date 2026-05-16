# SALESFORCE_TEST_LEAD_PLAYBOOK.md

**Purpose:** Strategic & tactical guidance for QE/Test Leads running an AI-powered Salesforce testing program

**Audience:** Test Leads, QE Managers, Scrum Masters  
**Time to Read:** 30-40 minutes  
**Last Updated:** May 2026

---

## Table of Contents

1. [Test Lead Responsibilities](#test-lead-responsibilities)
2. [Release Cycle Playbook](#release-cycle-playbook)
3. [Story Grooming: 3-Amigo with AI](#story-grooming-3-amigo-with-ai)
4. [Risk Assessment & Prioritization](#risk-assessment--prioritization)
5. [Test Execution & Reporting](#test-execution--reporting)
6. [Release Decision Framework](#release-decision-framework)
7. [Defect & Issue Management](#defect--issue-management)
8. [Team Coaching & Scaling](#team-coaching--scaling)
9. [Metrics & KPIs](#metrics--kpis)
10. [Common Issues & Solutions](#common-issues--solutions)

---

## Test Lead Responsibilities

### Core Responsibilities

| Responsibility | Who | When | How |
|----------------|-----|------|-----|
| **Release Readiness** | Test Lead | Pre-release | AI quality gate + human judgment |
| **Test Strategy** | Test Lead | Backlog grooming | Risk assessment + AI insights |
| **Story Acceptance** | Test Lead + Dev Lead + PO | Refinement | 3-Amigo with AI BDD generation |
| **Test Prioritization** | Test Lead + AI | Sprint planning | Risk-based selection algorithm |
| **Defect Triage** | Test Lead | Daily | AI severity scoring + manual review |
| **Team Performance** | Test Lead | Sprint retrospective | Metrics review, coaching |
| **Quality Culture** | Test Lead | Ongoing | Shift-left, automation-first, AI-aware |

### Decision Authority

```
RELEASE DECISION FRAMEWORK

AI Quality Gate Score:
  ├─ ✅ PASS (8-10/10): Test Lead approves release (default)
  ├─ ⚠️ WARNING (5-7/10): Test Lead decides with data analysis
  └─ ❌ FAIL (0-4/10): Escalate to Product Owner + Eng Manager

Test Lead Authority:
  ├─ ✅ Approve releases with AI PASS
  ├─ ⚠️ Request more tests for AI WARNING
  ├─ ❌ Block releases with AI FAIL
  └─ 🔄 Request emergency patches for production issues
```

---

## Release Cycle Playbook

### Sprint Structure (2-Week Release Cycle)

```
┌─────────────────────────────────────────────────────────────┐
│                    2-WEEK RELEASE CYCLE                     │
└─────────────────────────────────────────────────────────────┘

WEEK 1
├─ MONDAY (Backlog Refinement)
│  ├─ Time: 2 hours
│  ├─ Task 1: Review upcoming stories (30 min)
│  │  └─ AI generates testability scores for each story
│  ├─ Task 2: 3-Amigo sessions (60 min)
│  │  ├─ Story: Prepare BDD scenarios with AI (before meeting)
│  │  ├─ Meeting: Validate, refine, approve (30 min)
│  │  └─ Post-meeting: AI generates test plan (10 min)
│  └─ Task 3: Estimate test effort
│
├─ TUESDAY - THURSDAY (Development & Testing)
│  ├─ DEV: Stories in progress
│  ├─ QA: Generate tests from approved BDD
│  │  ├─ AI Prompt: Generate Apex test classes
│  │  ├─ AI Prompt: Generate LWC Jest tests
│  │  ├─ AI Prompt: Generate API tests
│  │  └─ AI Prompt: Generate Cypress UI tests
│  ├─ QA: Review code changes
│  │  ├─ AI Analyze: Code impact assessment
│  │  ├─ AI Flag: Risky patterns, untested logic
│  │  └─ QA Decision: Request test additions if needed
│  └─ DEV: Code review + merge to main
│
├─ FRIDAY (Sprint Review & Testing)
│  ├─ 10 AM: Demo stories to stakeholders
│  ├─ 11 AM: Code review final checks
│  ├─ 12 PM: Execute AI-selected regression tests
│  │  ├─ AI Selects: Core + impacted tests (60-90 min)
│  │  ├─ Trigger: GitHub Actions with AI prioritization
│  │  └─ Monitor: Real-time test results
│  ├─ 2 PM: Quality gate decision
│  │  ├─ If PASS: Prepare release notes
│  │  └─ If FAIL: Emergency triage + bug fixes
│  └─ 4 PM: Retrospective (30 min)
│
└─ WEEK 2
   ├─ MONDAY (Production Release)
   │  ├─ 8 AM: Release checklist review
   │  ├─ 9 AM: Deploy to production (SFDX)
   │  └─ 10 AM: Smoke tests + monitoring
   │
   ├─ TUESDAY (Post-Release)
   │  ├─ Morning: Production monitoring
   │  ├─ Afternoon: Analyze AI predictions vs actual failures
   │  └─ Update: Defect prediction model
   │
   ├─ WEDNESDAY - FRIDAY
   │  ├─ Backlog refinement for next sprint
   │  └─ Process improvements & retrospective items
   │
   └─ END OF WEEK
      └─ Back to WEEK 1 cycle
```

### Daily Standups (15 minutes)

**Test Lead's Role:**
```
1. BLOCKER CHECK (2 min)
   Q: "Any test blockers? CI/CD pipeline broken? Missing data?"
   A: [QA Engineer response]
   Action: Escalate if needed

2. PROGRESS UPDATE (3 min)
   Q: "How many stories in testing? On track?"
   A: [QA Engineer shows dashboard]
   Action: Adjust if needed

3. RISK FLAG (2 min)
   Q: "Any test coverage gaps? AI flagged risky code?"
   A: [AI Report + QA Assessment]
   Action: Request test additions if needed

4. PRIORITY ALIGNMENT (3 min)
   Q: "What's your next priority? Any help needed?"
   A: [QA Engineer's work queue]
   Action: Rebalance if needed

5. LEARNING (5 min)
   Q: "What did we learn? Any process improvements?"
   A: [Team discusses issues]
   Action: Track for retrospective
```

---

## Story Grooming: 3-Amigo with AI

### Process: Traditional vs. AI-Enhanced

```
TRADITIONAL 3-AMIGO (1 hour, error-prone)
├─ PO explains story
├─ Dev clarifies technical approach
├─ QA asks questions
├─ Manual notes taken
├─ QA goes away, writes test cases (often incomplete)
└─ Result: Ambiguous criteria, missed edge cases

AI-ENHANCED 3-AMIGO (30 minutes, comprehensive)
├─ BEFORE: AI generates BDD scenarios from story
├─ BEFORE: AI generates test data requirements
├─ BEFORE: AI lists similar features & their issues
├─ Meeting: PO/Dev/QA validate/refine AI output
├─ After: AI generates acceptance criteria checklist
└─ Result: Clear, complete, ready-to-test criteria
```

### Step-by-Step: AI-Enhanced 3-Amigo Session

#### Step 1: PREPARATION (Asynchronous, 15 minutes before meeting)

**Test Lead's Preparation Task:**
```
1. Extract story from Jira
2. Use AI Prompt (from ai/AI_PROMPTS_LIBRARY.md):
   
   "Generate BDD scenarios for this Salesforce story:
   [PASTE STORY TEXT]
   
   Include:
   - Main success scenario
   - Alternative flows
   - Error cases
   - Edge cases (empty data, large data, permissions)
   
   Format: Gherkin syntax (Given/When/Then)"

3. AI Output: ~8-12 BDD scenarios
4. Save to: Jira comment or confluence page
5. Share link with team
```

**Example Input:**
```
Story: "As an Account Manager, I want to bulk-update Account 
status based on revenue threshold, so I can quickly categorize 
accounts by performance."

Acceptance Criteria:
- Users can select multiple accounts
- Status changes based on rules (revenue > $100K = Premium)
- Changes logged to audit trail
- Error if user lacks permission
```

**AI Output:**
```
Scenario: Bulk update status for accounts above revenue threshold
  Given I have 50 accounts with varying revenue
  When I select "Bulk Update Status"
  And I set rule "Revenue > $100,000 = Premium"
  And I click "Apply"
  Then all qualifying accounts get "Premium" status
  And changes appear in audit trail
  
Scenario: Insufficient permission to bulk update
  Given I'm a Sales Representative (no bulk edit rights)
  When I select accounts and try "Bulk Update Status"
  Then system shows error "Insufficient Permissions"
  
Scenario: Large dataset (10,000 accounts)
  Given I have 10,000 accounts
  When I bulk update with rule "Revenue > $100K"
  Then operation completes in < 30 seconds
  
[6 more scenarios...]
```

#### Step 2: MEETING (30 minutes, with full team)

**Facilitator:** Test Lead or PO  
**Participants:** PO, Dev Lead, QA Lead  
**Agenda:**

```
0-2 min: Introductions (if needed)

2-5 min: CONTEXT
  PO: "Here's the business need..."
  
5-15 min: SCENARIO VALIDATION
  Facilitator: "Let's go through each scenario"
  For each scenario:
    PO: "Is this correct?" → Yes/No/Modify
    Dev: "Can we build this?" → Yes/No/Constraint
    QA: "How do we test this?" → Test approach
  
  AI updates scenarios in real-time (laptop)

15-25 min: EDGE CASES & RISKS
  QA: "What about X scenario?"
  AI suggests: "Based on similar features, we should test..."
  Group: Validate and add if needed

25-30 min: ACCEPTANCE CRITERIA FINALIZATION
  Facilitator: "AI will generate final acceptance criteria"
  Group: Review and approve
  Output: Ready-to-test criteria document
```

**Test Lead's Actions During Meeting:**
```
✓ Take notes on deviations from AI suggestions
✓ Flag risky/complex scenarios
✓ Identify test data needs
✓ Clarify acceptance criteria
✓ Assess test effort estimate
```

#### Step 3: POST-MEETING (10 minutes, async)

**AI Generation Task:**
```
1. AI generates acceptance criteria checklist
2. AI generates test data requirements
3. AI generates test case skeleton for each scenario
4. AI generates risk assessment
5. Output saved to: Jira issue or test plan document
```

**Test Lead's Task:**
```
1. Review AI output (5 min)
2. Adjust estimates if needed (2 min)
3. Assign to QA engineer (1 min)
4. Add to sprint (2 min)
```

### 3-Amigo Success Criteria

✅ **Good 3-Amigo Session (Use This Standard)**
- All scenarios understood and agreed by PO/Dev/QA
- Test data requirements documented
- Risk assessment complete
- Edge cases identified and prioritized
- Estimated test effort: Accurate ±20%
- No surprises during testing

❌ **Poor 3-Amigo Session**
- Ambiguous scenarios requiring later clarification
- PO/Dev/QA still disagreeing on requirements
- Test data not documented
- Edge cases discovered during testing
- Test estimates off by >50%

### AI Prompts for 3-Amigo

**Prompt 1: Generate BDD Scenarios**
```
Generate BDD scenarios for this Salesforce story:
[STORY TEXT]

Requirements:
- Include main flow and alternatives
- Include error cases and edge cases
- Consider Salesforce permissions model
- Consider large dataset performance
- Format: Gherkin syntax

Stories similar to this often fail on:
[Add context from ai/CODE_IMPACT_ANALYSIS.md]
```

**Prompt 2: Generate Acceptance Criteria**
```
Convert these BDD scenarios into acceptance criteria:
[SCENARIOS]

Format:
- AC1: [Criterion]
- AC2: [Criterion]
...

Make criteria testable and measurable.
```

**Prompt 3: Identify Test Data Needs**
```
What test data is needed to validate these scenarios?
[SCENARIOS]

Provide:
- Required objects and fields
- Sample data ranges
- Edge cases for testing
- Permissions needed
```

---

## Risk Assessment & Prioritization

### AI-Powered Risk Scoring

**Algorithm:**
```
RISK_SCORE = (
  Impact × 0.35 +          // Business impact if fails
  Complexity × 0.25 +      // Technical complexity
  Coverage_Gap × 0.25 +    // % of untested code paths
  History × 0.15           // Historical failure rate
)

Scale: 0-10, where 10 = Highest Risk
Decision:
  9-10: Critical Risk → 100% test coverage required
  7-8:  High Risk → 90% test coverage required
  5-6:  Medium Risk → 75% test coverage required
  3-4:  Low Risk → 50% test coverage required
  0-2:  Minimal Risk → 25% test coverage required (sample)
```

### Risk Scoring Inputs

**Impact Assessment (0-10):**
```
10 = Financial/Legal/Security (could cost company $$$)
 8 = Revenue-impacting (customer-facing, high-volume)
 6 = Data integrity (affects business logic)
 4 = Internal efficiency (affects productivity)
 2 = Nice-to-have feature
```

**Complexity Assessment (0-10):**
```
10 = New technology, no prior examples
 8 = Complex multi-layer integration
 6 = Multi-component changes, multiple orgs
 4 = Single component, well-understood pattern
 2 = Simple helper, low code change
```

**Coverage Gap (0-10):**
```
10 = New code, 0% existing test coverage
 8 = New code, <25% existing related tests
 6 = Modified code, 50-75% covered
 4 = Modified code, 75-90% covered
 2 = Minimal change, 90%+ covered
```

**History (0-10):**
```
10 = Component has >5 defects in past 6 months
 8 = Component has 3-4 defects in past 6 months
 6 = Component has 1-2 defects in past 6 months
 4 = Component has had 1 defect in past year
 0 = No prior defects
```

### Test Prioritization Matrix

```
RISK PRIORITY MATRIX

         HIGH IMPACT          LOW IMPACT
         │                    │
HIGH     │ CRITICAL RISK      │ MEDIUM RISK
COMPLEX  │ 100% test coverage │ 75% coverage
         │ All layer tests    │ Acceptance+API
         │                    │
─────────┼────────────────────┼─────────────────
         │                    │
LOW      │ HIGH RISK          │ LOW RISK
COMPLEX  │ 90% coverage       │ 25-50% coverage
         │ Focused tests      │ Sampling
         │                    │
         ▼                    ▼

Assignment:
- CRITICAL: All available testers
- HIGH: Senior testers (complex scenarios)
- MEDIUM: Mid-level testers (standard scenarios)
- LOW: Automation/sampling only
```

### Practical Example: E-Commerce Release

```
Story 1: Add "Wishlists" Feature (NEW)
├─ Impact: 9 (Revenue feature, new to platform)
├─ Complexity: 6 (New UI + backend logic)
├─ Coverage: 10 (Brand new code)
├─ History: 0 (New feature)
├─ Risk Score: (9×0.35 + 6×0.25 + 10×0.25 + 0×0.15) = 7.6
├─ Risk Level: 🔴 HIGH RISK
└─ Test Strategy: 90% coverage, all layers (Apex/LWC/API/UI)

Story 2: Fix Account Name Typo (BUG)
├─ Impact: 2 (Internal, UX only)
├─ Complexity: 1 (Simple data fix)
├─ Coverage: 1 (Single field, well-tested)
├─ History: 0 (First issue)
├─ Risk Score: (2×0.35 + 1×0.25 + 1×0.25 + 0×0.15) = 1.0
├─ Risk Level: 🟢 LOW RISK
└─ Test Strategy: Manual smoke test only

Story 3: Upgrade Payment Gateway (CRITICAL)
├─ Impact: 10 (Revenue-critical, compliance)
├─ Complexity: 8 (3rd-party integration, security)
├─ Coverage: 8 (Partial existing tests)
├─ History: 2 (1 past issue with provider)
├─ Risk Score: (10×0.35 + 8×0.25 + 8×0.25 + 2×0.15) = 8.3
├─ Risk Level: 🔴 CRITICAL RISK
└─ Test Strategy: 100% coverage, external security audit, manual review
```

---

## Test Execution & Reporting

### Daily Test Reporting

**Dashboard (Automated, Updated Hourly)**

```
┌────────────────────────────────────────────┐
│        SPRINT TEST DASHBOARD               │
├────────────────────────────────────────────┤
│                                            │
│ Stories In Testing: 12/20 (60%)            │
│ Test Cases Ready: 85/120 (71%)             │
│ Test Cases Passing: 82/85 (96%)            │
│ Test Cases Failing: 3/85 (4%)              │
│ Test Cases Blocked: 0                      │
│                                            │
│ Code Coverage: 87% (↑3% from Monday)       │
│ Automated Tests: 340 (↑15 from Monday)     │
│ Manual Tests: 45 (complete)                │
│                                            │
│ Defects Found: 8 (3 critical, 5 minor)    │
│ Defects Fixed: 6 (75%)                     │
│ Defects Deferred: 2                        │
│                                            │
│ Risk Score: 6.2/10 ⚠️  (WARNING)           │
│ Quality Gate: ⚠️  CAUTION                   │
│ Release Recommendation: HOLD (resolve 2)   │
│                                            │
└────────────────────────────────────────────┘
```

**Test Lead Review (15 minutes daily):**
```
1. CHECK PROGRESS (2 min)
   - Stories in testing increasing? (should be +2-3/day)
   - Test cases passing? (should be >95%)
   - Any blockers?

2. CHECK RISKS (3 min)
   - Any new failures?
   - Code coverage on track (87%+)?
   - Defects prioritized correctly?

3. CHECK HEALTH (2 min)
   - Team workload balanced?
   - Any needed help?

4. PLAN NEXT STEPS (3 min)
   - What finishes today?
   - What starts tomorrow?
   - Any risks emerging?

5. ESCALATE IF NEEDED (5 min)
   - If risk score > 7: Escalate to PM
   - If defects > 5 critical: Escalate to Eng Manager
   - If off-track: Adjust plan
```

### End-of-Sprint Report (for Release Decision)

**AI-Generated Quality Report:**
```
═══════════════════════════════════════════════════════════════
                    RELEASE QUALITY REPORT
                      Sprint 12 (May 2026)
═══════════════════════════════════════════════════════════════

EXECUTIVE SUMMARY
├─ Quality Score: 8.2/10 ✅ PASS
├─ Release Recommendation: APPROVED
└─ Risk Level: MEDIUM (within acceptable range)

TEST METRICS
├─ Total Test Cases: 428
├─ Test Pass Rate: 96.5% (413/428)
├─ Test Fail Rate: 3.5% (15/428)
├─ Code Coverage: 89% (↑5% vs Sprint 11)
├─ Automated Tests: 385/428 (90%)
├─ Manual Tests: 43/428 (10%)
└─ Execution Time: 82 minutes (↓18 min vs Sprint 11, due to AI optimization)

DEFECT ANALYSIS
├─ Total Defects: 12
├─ Critical: 1 (resolved before release)
├─ Major: 3 (2 resolved, 1 deferred to Sprint 13)
├─ Minor: 8 (5 resolved, 3 deferred)
├─ Defect Escape Rate: 0% (no defects escaping to prod)
└─ Average Fix Time: 2.1 hours (good)

RISK ASSESSMENT
├─ High-Risk Stories: 3/20 (15%)
│  └─ All tested 95%+ coverage: ✅ PASS
├─ Medium-Risk Stories: 8/20 (40%)
│  └─ All tested 75%+ coverage: ✅ PASS
├─ Low-Risk Stories: 9/20 (45%)
│  └─ All tested 50%+ coverage: ✅ PASS
└─ Overall Risk Score: 6.2/10 (MEDIUM)

AI INSIGHTS
├─ Code Change Impact: 47 classes modified
│  ├─ High-risk classes: 5 (tested 100%)
│  ├─ Medium-risk classes: 12 (tested 85%)
│  └─ Low-risk classes: 30 (tested 60%)
│
├─ Failure Pattern Analysis:
│  ├─ 60% of failures in Account module (historically risky)
│  ├─ 30% of failures in Permission logic (new, complex)
│  └─ 10% of failures in UI rendering (expected, low impact)
│
├─ Defect Prediction Model Accuracy: 87%
│  ├─ Predicted 10 high-risk areas
│  ├─ 9 had actual defects (true positive)
│  └─ 1 was false positive
│
└─ Regression Suite Optimization:
   ├─ AI selected: 85 tests (vs 250 without AI)
   ├─ Test time: 82 minutes (vs 240 minutes)
   ├─ Coverage: 89% (same as full suite)
   └─ Cost savings: 66% time reduction

RECOMMENDATION
├─ ✅ APPROVED FOR PRODUCTION RELEASE
├─ Rationale: Quality metrics meet/exceed standards
├─ Condition: Monitor 3 deferred defects in production
└─ Next Sprint: Incorporate feedback, improve AI model accuracy

═══════════════════════════════════════════════════════════════
Test Lead: [Name]  |  Date: May 17, 2026  |  Approved: YES ✅
═══════════════════════════════════════════════════════════════
```

---

## Release Decision Framework

### Go/No-Go Decision Criteria

**Automated Quality Gate Scoring:**

```
QUALITY SCORE = (
    Test Pass Rate (0-40pts) +
    Code Coverage (0-30pts) +
    Defect Assessment (0-20pts) +
    Risk Mitigation (0-10pts)
) / 100

Scoring:
  9-10/10:  ✅ APPROVED - Release immediately
  7-8/10:   ⚠️  CAUTION - Review before release
  5-6/10:   🟠 HOLD - Fix issues before release
  0-4/10:   ❌ BLOCKED - Do not release

Test Pass Rate (40 points):
  ≥98%  = 40 pts  ✅
  95%   = 30 pts
  90%   = 20 pts  ⚠️
  80%   = 10 pts
  <80%  = 0 pts   ❌

Code Coverage (30 points):
  ≥90%  = 30 pts  ✅
  85%   = 24 pts
  80%   = 18 pts  ⚠️
  75%   = 12 pts
  <75%  = 0 pts   ❌

Defect Assessment (20 points):
  No criticals, <3 majors = 20 pts  ✅
  No criticals, 3-5 majors = 15 pts ⚠️
  1 critical, any majors = 10 pts
  2+ criticals = 0 pts  ❌

Risk Mitigation (10 points):
  High-risk stories fully tested = 10 pts  ✅
  High-risk stories 75%+ tested = 7 pts   ⚠️
  High-risk stories <75% tested = 0 pts   ❌
```

**Test Lead's Decision Matrix:**

```
SCENARIO 1: Quality Score ≥ 9 (APPROVED)
├─ Decision: RELEASE ✅
├─ Approval: Test Lead approves without escalation
└─ Next: Monitor production closely

SCENARIO 2: Quality Score 7-8 (CAUTION)
├─ Decision: RELEASE with conditions
├─ Conditions:
│  ├─ Monitor production 24/7
│  ├─ Have rollback plan ready
│  ├─ Post-release testing checklist
│  └─ Escalate defects <1hr SLA
├─ Approval: Test Lead + Product Manager
└─ Next: Daily production check-in

SCENARIO 3: Quality Score 5-6 (HOLD)
├─ Decision: DO NOT RELEASE
├─ Required Actions:
│  ├─ Fix all critical defects
│  ├─ Add tests for failing scenarios
│  ├─ Reach ≥95% test pass rate
│  └─ Re-run quality gate
├─ Approval: Test Lead + Eng Manager
└─ Next: Re-assess after fixes

SCENARIO 4: Quality Score < 5 (BLOCKED)
├─ Decision: DO NOT RELEASE
├─ Escalation: Eng Manager + Tech Lead
├─ Required Actions:
│  ├─ Root cause analysis on failures
│  ├─ Redesign test strategy
│  ├─ Possible code review of changes
│  └─ Postpone release to next sprint
└─ Next: Full retrospective and replan
```

### Release Readiness Checklist

**Use template:** `templates/RELEASE_READINESS_CHECKLIST.md`

```
PRE-RELEASE (4 hours before deployment)

□ Test Execution Complete
  └─ All test cases executed and pass rate ≥95%

□ Code Review Complete
  └─ All code changes reviewed and approved

□ Defect Assessment
  └─ All critical/major defects resolved or deferred with approval

□ Code Coverage
  └─ Overall coverage ≥80%, risky areas ≥90%

□ Release Notes
  └─ Created and reviewed

□ Rollback Plan
  └─ Documented and tested

□ Stakeholder Communication
  └─ All stakeholders notified of release time

DURING-RELEASE (deployment phase)

□ Deploy to staging
  └─ Smoke tests pass

□ Production deployment
  └─ Using approved deployment procedure

□ Post-deployment smoke tests
  └─ Critical paths verified

POST-RELEASE (monitoring)

□ 1-hour checkup
  └─ Error rates normal, no critical issues

□ 4-hour check-in
  └─ Performance baseline maintained

□ 24-hour review
  └─ AI model updated with actual production data

□ Defect analysis
  └─ Any production defects analyzed and logged
```

---

## Defect & Issue Management

### Defect Severity Scoring (AI-Assisted)

```
SEVERITY ALGORITHM

SEVERITY = (
    Business_Impact × 0.4 +
    User_Frequency × 0.3 +
    Technical_Difficulty × 0.2 +
    Workaround_Available × 0.1
)

Scale: 0-10, where 10 = Most Severe

Example Calculation:

Bug: "Login button doesn't work in Safari"
├─ Business_Impact (0-10): 9 (affects all users, revenue risk)
├─ User_Frequency (0-10): 8 (40% of traffic is Safari)
├─ Technical_Difficulty (0-10): 3 (likely CSS/JS issue)
├─ Workaround_Available (0-10): 2 (no workaround)
├─ Score = (9×0.4 + 8×0.3 + 3×0.2 + 2×0.1) = 7.0
└─ Classification: 🔴 CRITICAL (7.0 > 7.0 threshold)

Bug: "Dashboard color scheme not matching in dark mode"
├─ Business_Impact (0-10): 2 (cosmetic, low impact)
├─ User_Frequency (0-10): 1 (1% using dark mode)
├─ Technical_Difficulty (0-10): 2 (CSS update)
├─ Workaround_Available (0-10): 8 (switch to light mode)
├─ Score = (2×0.4 + 1×0.3 + 2×0.2 + 8×0.1) = 1.7
└─ Classification: 🟢 MINOR (1.7 < 3.0 threshold)
```

### Defect Triage Process (Daily)

**Time: 15 minutes daily (10 AM)**

```
TRIAGE MEETING AGENDA

Participants: Test Lead, Dev Lead, PO (optional)

1. NEW DEFECTS (5 min)
   For each new defect:
   ├─ Read: Defect title + reproduction steps
   ├─ AI Score: Severity score (0-10)
   ├─ Decision: Assign priority
   │  ├─ CRITICAL (P0): Fix before release
   │  ├─ MAJOR (P1): Fix this sprint
   │  ├─ MINOR (P2): Fix next sprint
   │  └─ TRIVIAL (P3): Defer indefinitely
   ├─ Assign To: Developer
   └─ Track: In defect management system

2. DEFERRED DEFECTS (3 min)
   For each deferred defect from previous sprint:
   ├─ Check: Still relevant?
   ├─ Update: Priority if changed
   └─ Track: In backlog

3. BLOCKED DEFECTS (2 min)
   For defects waiting for information:
   ├─ Chase: Get missing info
   ├─ Assign: New owner if needed
   └─ Re-prioritize: After unblocked

4. ESCALATIONS (5 min)
   ├─ Any defects blocking release?
   ├─ Any defects affecting customers?
   ├─ Any defects requiring design changes?
   └─ Escalate to: Eng Manager + Product Manager
```

### Defect Tracking Dashboard

```
┌─────────────────────────────────────────────┐
│         SPRINT DEFECT DASHBOARD             │
├─────────────────────────────────────────────┤
│                                             │
│ OPEN DEFECTS:                               │
│  Critical (P0): 1 [must fix before release] │
│  Major (P1):    3 [fix this sprint]         │
│  Minor (P2):    8 [fix next sprint]         │
│  Trivial (P3):  2 [backlog]                 │
│                                             │
│ MEAN TIME TO FIX (MTTF): 2.3 hours          │
│ DEFECT ESCAPE RATE: 0.5% (very good)       │
│ DEFECT DENSITY: 1.2 defects/1000 LOC        │
│                                             │
│ TRENDS:                                     │
│  Critical trend: ↓ (good)                   │
│  Major trend: → (stable)                    │
│  Minor trend: ↑ (watch for quality drop)    │
│                                             │
└─────────────────────────────────────────────┘
```

---

## Team Coaching & Scaling

### QA Engineer Levels & Development

```
LEVEL 1: QA TESTER
├─ Time to Proficiency: 1-2 weeks
├─ Responsibilities:
│  ├─ Execute test cases
│  ├─ Report defects
│  └─ Ask questions during 3-Amigo
├─ Goals This Sprint:
│  ├─ Run 50 test cases
│  ├─ Find 3-5 defects
│  └─ Learn Apex basics
└─ Coaching Focus: Attention to detail, curiosity

LEVEL 2: QA ENGINEER (YOUR LEVEL)
├─ Time to Proficiency: 6-12 weeks
├─ Responsibilities:
│  ├─ Design test cases from requirements
│  ├─ Generate tests using AI prompts
│  ├─ Develop Apex test classes
│  ├─ Contribute to 3-Amigo sessions
│  └─ Lead QA for 2-3 features
├─ Goals This Sprint:
│  ├─ Generate 20 test cases using AI
│  ├─ Write 5 Apex test classes
│  ├─ Lead 1 3-Amigo session
│  └─ Mentor 1 QA Tester
└─ Coaching Focus: Critical thinking, quality mindset

LEVEL 3: SENIOR QA / TEST LEAD (YOUR NEXT LEVEL)
├─ Time to Proficiency: 6-12 months
├─ Responsibilities:
│  ├─ Design test strategies
│  ├─ Manage defect assessment
│  ├─ Lead 3-Amigo sessions
│  ├─ Mentor team members
│  ├─ Drive quality culture
│  └─ Make release decisions
├─ Goals This Sprint:
│  ├─ Design test strategy for 5+ features
│  ├─ Lead 4+ 3-Amigo sessions
│  ├─ Mentor 2+ team members
│  ├─ Implement AI improvements (1-2)
│  └─ Present quality metrics to leadership
└─ Coaching Focus: Strategic thinking, leadership
```

### Team Scaling Strategy

**Current State: 1 QA Engineer + Test Lead**

```
MONTH 1-2: BUILD FOUNDATION
├─ Tasks:
│  ├─ Implement framework (this repository)
│  ├─ Document processes
│  ├─ Create AI prompts
│  └─ Establish baselines
└─ Team: 1 QA Eng + Test Lead (can handle 3-5 stories/sprint)

MONTH 3-4: ADD FIRST TEAM MEMBER
├─ Hire: 1 Senior QA Engineer
├─ Tasks:
│  ├─ Onboard: 2 weeks (framework + tools)
│  ├─ Lead Feature: 1 complex feature
│  ├─ Mentor: Junior QA Tester (when hired)
│  └─ Improve: AI prompts and test templates
└─ Team Capacity: Can handle 8-12 stories/sprint

QUARTER 2: SCALE TO 4-5 QA ENGINEERS
├─ Hire:
│  ├─ 2 QA Testers (Level 1)
│  └─ 1 QA Automation Engineer (specialized in CI/CD)
├─ Organization:
│  ├─ Test Lead (strategic, release decisions)
│  ├─ 2 Senior QA Engineers (complex features, mentoring)
│  ├─ 2 QA Testers (execution, learning)
│  └─ 1 QA Automation Engineer (CI/CD, AI integration)
└─ Team Capacity: Can handle 15-25 stories/sprint

QUARTER 3+: ENTERPRISE SCALE
├─ Possible Team Structure:
│  ├─ QE Manager (leadership, strategy, multiple teams)
│  ├─ 3 Test Leads (one per product/team)
│  ├─ 8-12 QA Engineers (mixed levels)
│  ├─ 2-3 QA Automation Engineers
│  └─ 1 QA Analytics Engineer (dashboards, reporting)
└─ Team Capacity: Unlimited, scales with organization
```

### Weekly 1-on-1 Coaching Template

**Duration: 30 minutes**

```
1. ACCOMPLISHMENTS (5 min)
   Q: "What did you accomplish this week?"
   A: [Employee shares work]
   Coach: "Great work on [specific achievement]. Tell me more..."

2. BLOCKERS (3 min)
   Q: "Any blockers or challenges?"
   A: [Employee describes issue]
   Coach: Help remove blockers, provide support

3. LEARNING (5 min)
   Q: "What did you learn this week?"
   A: [Employee shares]
   Coach: "How can you apply that next week?"

4. DEVELOPMENT GOAL (5 min)
   Q: "What's your development goal for this sprint?"
   A: [Employee describes goal]
   Coach: Align with level progression, provide support

5. FEEDBACK (5 min)
   Provide:
   ├─ Positive feedback (be specific)
   ├─ Constructive feedback (if needed)
   └─ Guidance for next sprint

6. PLANNING (2 min)
   ├─ Confirm next sprint priorities
   ├─ Agree on development activities
   └─ Schedule next 1-on-1
```

---

## Metrics & KPIs

### Core QA Metrics (Track Weekly)

```
┌──────────────────────────────────────────────┐
│     WEEKLY QA METRICS DASHBOARD              │
├──────────────────────────────────────────────┤

TEST EXECUTION (Should be 95%+ by Friday)
├─ Test Case Pass Rate: 96.5%
├─ Test Cases Executed: 428/450 (95%)
├─ Test Execution Time: 82 min (↓12% vs prev week)
└─ Automated Tests: 385/450 (85%)

CODE COVERAGE (Should trend toward 85%+)
├─ Overall Coverage: 87%
├─ Risky Areas: 92% (good)
├─ Standard Areas: 85% (on track)
└─ New Code: 78% (watch, should improve)

DEFECT METRICS (Should trend lower)
├─ Critical Defects: 1 (↓3 vs prev week - good)
├─ Major Defects: 3 (→ stable)
├─ Minor Defects: 8 (↑2 vs prev week - watch)
├─ Total Defects: 12 (slight increase)
├─ Defect Escape Rate: 0.0% (excellent)
└─ Mean Time To Fix: 2.3 hours

EFFICIENCY METRICS (Should improve with AI)
├─ Test Generation Speed: 4.2 tests/hour (↑15% vs manual)
├─ Test Maintenance Time: 2.1 hrs/week (↓30% with AI)
├─ Regression Suite Runtime: 82 min (↓66% with AI selection)
└─ Automation ROI: 12:1 (test time:maintenance)

QUALITY GATE METRICS
├─ Stories Meeting Quality Criteria: 18/20 (90%)
├─ Stories Needing Rework: 2/20 (10%)
├─ On-Time Release: YES ✅
└─ Post-Release Issues: 0 (excellent)

AI EFFECTIVENESS
├─ AI Prompt Accuracy: 87% (improving)
├─ Manual Overrides: 13% (acceptable)
├─ Time Saved vs Manual: 65% average
└─ AI Model Improvement: +3% accuracy vs last week

```

### Monthly QE Report (for Leadership)

```
═══════════════════════════════════════════════════════════
              MONTHLY QE PERFORMANCE REPORT
                       May 2026
═══════════════════════════════════════════════════════════

EXECUTIVE SUMMARY
├─ Quality Score: 8.4/10 ✅ (target: ≥8.0)
├─ Released: 2 sprints on schedule
├─ Defect Escape Rate: 0.2% (target: <1.0%)
└─ Team Efficiency: +45% improvement YoY

KEY ACHIEVEMENTS
├─ Implemented AI test generation (Week 2)
│  └─ Result: 60% faster test development
├─ Reduced regression suite runtime
│  └─ Result: 82 min (from 240 min, 66% savings)
├─ Achieved 87% code coverage (target: 85%)
├─ Zero critical defects escaped to production
└─ 100% on-time releases (2/2 sprints)

CHALLENGES & IMPROVEMENTS
├─ Challenge: New QA engineers learning curve
│  └─ Solution: Structured onboarding + AI prompts
├─ Challenge: AI prompt accuracy (started at 72%)
│  └─ Solution: Iterative refinement + feedback loop
├─ Challenge: Regression suite maintenance
│  └─ Solution: AI-powered test cleanup
└─ Next Focus: Hire 2 more QA testers to scale

METRICS SUMMARY
├─ Test Execution: 96.5% pass rate ✅
├─ Code Coverage: 87% (↑2% vs April) ✅
├─ Defects: 0 escaped to production ✅
├─ Efficiency: 65% faster with AI ✅
├─ Team Capacity: 3x more stories/sprint ✅
└─ AI Adoption: 85% of tests AI-generated ✅

RESOURCE UTILIZATION
├─ Planned Budget: $150K/month (QA team)
├─ Actual Spend: $145K/month (under budget)
├─ Cost Per Test: $0.34/test (down from $0.92/test, 63% savings)
├─ ROI: 3.2:1 (saved time vs tool costs)
└─ Headcount: 2 FTE (planning to hire 2 more Q2)

RECOMMENDATIONS
├─ 1. Hire 2 QA testers (enable 5x capacity scaling)
├─ 2. Implement defect prediction model (ML-based)
├─ 3. Build release readiness dashboard (for leadership visibility)
├─ 4. Expand AI integration to Jira (auto-test-generation on story create)
└─ 5. Establish QE CoE (community of practice across teams)

═══════════════════════════════════════════════════════════
Next Review: June 2026  |  Prepared By: [Test Lead Name]
═══════════════════════════════════════════════════════════
```

---

## Common Issues & Solutions

### Issue 1: Test Pass Rate Dropping

**Symptom:** Pass rate drops from 96% → 88% in one sprint

**Root Cause Analysis (AI-Assisted):**
```
1. AI Analyzes: Test results, code changes, failures
2. AI Suggests Causes:
   ├─ 60% of failures in new Account module (complex logic)
   ├─ 30% of failures in Permission layer (changed APIs)
   └─ 10% of failures in flaky UI tests (Cypress timing)
3. Test Lead Confirms: Yes, Account module was complex
```

**Solution:**
```
Immediate (Today):
├─ Isolate flaky tests (Cypress timing issues)
├─ Add wait conditions to fix flakiness
└─ Re-run tests → Pass rate improves to 92%

Short-term (This Sprint):
├─ Increase Account module test coverage (88% → 95%)
├─ Add permission tests for new API changes
├─ Add edge cases suggested by AI analysis
└─ Target: 96%+ pass rate

Prevention (Next Time):
├─ Flag complex modules during code review
├─ Require higher test coverage for risky areas
├─ Use AI to suggest additional tests before merge
```

### Issue 2: Release Readiness Blocker

**Symptom:** Quality score is 6.2/10, release in 4 hours, score needs 8+

**Decision Framework:**
```
HOLD DECISION TREE:

Question 1: Are there critical defects?
  YES → Must fix before release
  NO → Can proceed with caution

Question 2: Is test pass rate > 95%?
  NO → Fix failing tests first
  YES → Evaluate further

Question 3: Is code coverage > 85%?
  NO → Add tests for uncovered areas
  YES → Evaluate further

Question 4: Are all high-risk stories tested 90%+?
  NO → Add tests for high-risk areas
  YES → Can release with caution

Result: Quality score now 8.1/10 ✅ APPROVED
```

**Resolution:**
```
Actions (1 hour):
├─ Assign 2 engineers to fix 3 failing tests
├─ Add 8 tests for uncovered high-risk code
└─ Run regression suite again

Result:
├─ Pass rate: 88% → 96%
├─ Coverage: 81% → 87%
├─ Quality score: 6.2 → 8.1
└─ RELEASE APPROVED ✅

Learning:
├─ Add time for test stabilization in future releases
├─ Flag quality risks earlier (not at deadline)
└─ Improve test automation to prevent regressions
```

### Issue 3: AI Generated Tests Are Inaccurate

**Symptom:** AI generates test cases that don't match business logic (20% accuracy)

**Problem Analysis:**
```
Root Cause: AI trained on generic patterns, not domain-specific knowledge

Why It Happens:
├─ AI doesn't understand Salesforce org configuration
├─ AI doesn't know custom business rules
├─ AI doesn't have context about prior similar features
└─ AI prompts are too generic/vague
```

**Solution:**

```
Immediate:
├─ Add human review step (Test Lead validates AI output before use)
└─ Add validation tests to catch inaccuracies

Short-term:
├─ Improve AI prompts with business context
├─ Create prompt templates with examples
├─ Include constraints/limitations in prompts
└─ Train team on effective prompt engineering

Long-term:
├─ Fine-tune AI models with domain-specific examples
├─ Build feedback loop (failures → model improvement)
├─ Create AI prompt library with validated examples
└─ Expected improvement: 87% accuracy (from 20%)
```

**Updated Prompt Example (Before vs After):**

```
❌ POOR PROMPT (Generic):
"Generate test cases for bulk account update"

✅ GOOD PROMPT (Specific):
"Generate Apex test cases for bulk account status update feature.
Business Rules:
- Status changes based on revenue threshold ($100K = Premium)
- Only users with 'Bulk_Edit__c' permission can access
- Records in 'Locked__c' status cannot be updated
- Audit trail must log all changes
- Process must complete in <30 seconds for 10K records

Include:
- Happy path (valid status update)
- Permission denied scenario
- Locked record handling
- Bulk operation performance test
- Audit trail verification

Format: Apex test class with @testSetup"

Result: AI generates 4 relevant tests (75% improvement)
```

### Issue 4: Team Resistance to AI Tools

**Symptom:** QA team says "AI can't do quality testing" and resists using AI prompts

**Root Cause:**
```
├─ Fear: "AI will replace my job"
├─ Skepticism: "AI makes mistakes"
├─ Workload: "Learning new tools adds work"
└─ Change: "I prefer doing it the old way"
```

**Solution (People-Focused):**

```
1. EDUCATE (Show value)
   ├─ Demo: AI generates test cases (60 min task → 5 min with AI)
   ├─ Proof: "You do review, so quality is still YOUR responsibility"
   ├─ Benefit: "You focus on critical thinking, AI handles repetition"
   └─ Message: "AI is your teammate, not your replacement"

2. EMPOWER (Give control)
   ├─ Workshop: "How to write effective AI prompts"
   ├─ Autonomy: "You decide when to use AI vs manual"
   ├─ Feedback: "Your input improves AI quality"
   └─ Credit: "Your names on tests, even if AI-assisted"

3. PROVE (Show data)
   ├─ Week 1: "Manual test creation took 4 hours, AI + review took 45 min"
   ├─ Week 2: "AI suggestions caught 3 edge cases we missed manually"
   ├─ Week 3: "Quality score improved with AI-assisted tests"
   └─ Weekly: Share metrics, celebrate improvements

4. ITERATE (Improve)
   ├─ Gather: "What's not working with AI?"
   ├─ Improve: "We'll improve prompts/process based on feedback"
   ├─ Loop: "This month we'll add feature X"
   └─ Result: Team becomes AI advocates
```

**3-Month Adoption Plan:**

```
MONTH 1: Pilot (Opt-in)
├─ 1 volunteer QA engineer uses AI for 1 feature
├─ Weekly check-ins, gather feedback
└─ Result: Success story (saves 4 hours/week)

MONTH 2: Expand (Optional)
├─ All QA engineers try AI prompts on 1 story
├─ Training session on prompt engineering
├─ Compare: AI vs manual effort
└─ Result: 80% adoption, clear time savings

MONTH 3: Standard (Expected)
├─ AI used for all routine test generation
├─ AI prompts optimized based on learnings
├─ Team feels confident in quality
└─ Result: 90%+ adoption, 60% faster testing

Outcome: From "AI is scary" → "AI is how we work"
```

---

## Summary: Test Lead Playbook at a Glance

```
YOUR CORE RESPONSIBILITIES:

┌──────────────────────────────────────────────┐
│  WEEKLY ACTIVITIES (Track in Calendar)       │
├──────────────────────────────────────────────┤
│ Monday (2h):   Backlog refinement 3-Amigo   │
│ Tue-Thu (8h):  Team support + problem solve │
│ Friday (4h):   Quality gate + retrospective │
│ Daily (15m):   Standup + dashboard check    │
│ 1-on-1s (4h):  Coach each team member      │
│ Reports (2h):  Metrics dashboard + comms   │
│                                             │
│ TOTAL: ~20-25 hours/week                   │
└──────────────────────────────────────────────┘

KEY DECISIONS YOU MAKE:

✓ Release Decision (Go/No-Go)
✓ Risk Assessment (High/Medium/Low)
✓ Test Prioritization (What tests matter)
✓ Defect Triage (Critical/Major/Minor)
✓ Resource Allocation (Who does what)
✓ Quality Standards (Pass/Fail criteria)

KEY TOOLS YOU USE:

✓ AI for test generation & suggestion
✓ GitHub Actions for automation
✓ Salesforce org for testing
✓ Jira for issue tracking
✓ Dashboard for visibility
✓ Spreadsheets for analysis

SUCCESS METRICS:

✓ Release On-Time: 100% (plan: always release on time)
✓ Quality Score: ≥8.0/10 (consistent high quality)
✓ Defect Escape: <1.0% (very few production issues)
✓ Test Efficiency: +60% (AI-assisted, faster)
✓ Team Satisfaction: ≥4/5 (people like their work)
✓ Stakeholder Confidence: High (leadership trusts releases)
```

---

## Resources

- **AI Prompts:** [ai/AI_PROMPTS_LIBRARY.md](../ai/AI_PROMPTS_LIBRARY.md)
- **Test Generation:** [ai/TEST_GENERATION_ENGINE.md](../ai/TEST_GENERATION_ENGINE.md)
- **Release Readiness:** [ai/RELEASE_READINESS_SCORING.md](../ai/RELEASE_READINESS_SCORING.md)
- **Risk Assessment:** [ai/CODE_IMPACT_ANALYSIS.md](../ai/CODE_IMPACT_ANALYSIS.md)
- **Workflows:** [workflows/](../workflows/)
- **Templates:** [templates/](../templates/)
