# TEST_PLAN_TEMPLATE.md

**AI-assisted test planning template for Salesforce releases**

## Quick Start Test Plan (Copy & Customize)

```markdown
# TEST PLAN

**Release:** [Release Name/Number]  
**Sprint:** [Sprint #]  
**Test Lead:** [Name]  
**Start Date:** [Date]  
**End Date:** [Date]  

---

## Executive Summary

| Metric | Value |
|--------|-------|
| Stories | [X] |
| Test Cases | [Y] |
| Estimated Effort | [Z] hours |
| Risk Level | HIGH/MEDIUM/LOW |
| Quality Gate Target | [Score/Criteria] |

---

## 1. Scope

### Stories Included
- [ ] Story 1: [Description]
- [ ] Story 2: [Description]
- [ ] Story 3: [Description]

### Out of Scope
- [ ] Item 1: [Reason]
- [ ] Item 2: [Reason]

### Risk Assessment

| Component | Risk Level | Reason | Mitigation |
|-----------|-----------|--------|-----------|
| Payment Processing | HIGH | New integration | 100% unit + integration tests |
| Account Updates | MEDIUM | Modified trigger | 85% coverage + regression tests |
| UI Enhancements | LOW | Cosmetic changes | Smoke tests + manual |

---

## 2. Test Strategy

### AI-Powered Risk-Based Testing

**Phase 1: AI Analysis (Day 1, Morning)**
- AI analyzes code changes
- AI scores risk for each component
- AI recommends test strategy

**Phase 2: High-Risk Testing (Day 1-2)**
- Execute ALL tests for HIGH risk components
- Code coverage: 95%+
- Manual exploratory testing

**Phase 3: Medium-Risk Testing (Day 2-3)**
- Execute acceptance + regression tests
- Code coverage: 85%+
- Targeted manual testing

**Phase 4: Low-Risk Testing (Day 3)**
- Execute smoke tests
- Sampling of other tests
- Standard manual QA

### Test Layers

```
┌─────────────────────────────────────┐
│  Q4: Performance & Security Testing │  (Manual)
│  - Load testing                     │
│  - Security scanning                │
└─────────────────────────────────────┘
           ↑  Manual testing
┌─────────────────────────────────────┐
│  Q2: Exploratory Testing            │  (Manual)
│  - Edge cases, UX, usability        │
└─────────────────────────────────────┘
           ↑  Acceptance & integration
┌─────────────────────────────────────┐
│  Q3: API & E2E Testing              │  (Automated)
│  - REST/GraphQL API tests           │
│  - Cypress UI automation            │
│  - Contract testing                 │
└─────────────────────────────────────┘
           ↑  Component & integration
┌─────────────────────────────────────┐
│  Q1: Unit & Component Testing       │  (Automated)
│  - Apex unit tests                  │
│  - LWC Jest component tests         │
│  - Service layer tests              │
└─────────────────────────────────────┘
```

### Test Data Strategy

- **Source:** Existing production-like data in test org
- **Refresh:** Daily before test runs
- **Bulk Generation:** Use TestDataFactory for large datasets
- **Cleanup:** Delete test data after each run
- **Sensitive Data:** Use masking for PII

---

## 3. Test Cases by Layer

### Q1: Unit & Component Tests (Automated)

| Test Case ID | Component | Scenario | Expected Result | Status |
|--------------|-----------|----------|-----------------|--------|
| U001 | AccountTrigger | Insert account with revenue | Status auto-updates | ☐ Pass |
| U002 | AccountTrigger | Bulk insert 1000 records | All process <30s | ☐ Pass |
| U003 | PaymentService | Valid payment | Returns success | ☐ Pass |
| U004 | PaymentService | Invalid amount | Throws exception | ☐ Pass |

**Owner:** QA Engineer [Name]  
**Tool:** Apex + Jest  
**Estimate:** 8 hours  
**Execution Time:** ~5 minutes  

### Q3: API & E2E Tests (Automated)

| Test Case ID | Component | Scenario | Expected Result | Status |
|--------------|-----------|----------|-----------------|--------|
| A001 | Account API | GET /accounts/[ID] | Returns 200 + account | ☐ Pass |
| A002 | Payment API | POST /payments | Returns 201 + confirmation | ☐ Pass |
| A003 | Account UI | Create account | Account appears in list | ☐ Pass |
| A004 | Account UI | Bulk update | Status updates for all | ☐ Pass |

**Owner:** QA Automation Engineer [Name]  
**Tool:** Cypress + Jest API  
**Estimate:** 12 hours  
**Execution Time:** ~15 minutes  

### Q2: Manual Exploratory Testing

| Area | Focus | Owner | Days |
|------|-------|-------|------|
| Account Management | UX, workflow, edge cases | QA Tester 1 | 2 |
| Payment Processing | Error handling, validations | QA Tester 2 | 2 |
| Accessibility | Screen readers, keyboard nav | QA Tester 3 | 1 |

**Estimate:** 16 hours  
**Owner:** QA Testing Team  

### Q4: Performance & Security

| Test | Owner | Days |
|------|-------|------|
| Load test: 1000 concurrent users | DevOps | 1 |
| Security scan: OWASP Top 10 | Security Team | 1 |
| Performance baseline | DevOps | 1 |

**Estimate:** 8 hours  
**Owner:** DevOps + Security Team  

---

## 4. Test Effort Estimation

```
Q1 Unit Tests:           8 hours
Q3 API/E2E Tests:       12 hours
Q2 Manual Testing:      16 hours
Q4 Performance/Sec:      8 hours
─────────────────────────────────
TOTAL ESTIMATE:        44 hours
Available:             40 hours (5 days × 8 hrs)
Status:                ⚠️ OVER BY 4 HOURS

Solution: Reduce Q2 manual testing to 12 hours
(Remove non-critical accessibility testing for this release)
```

---

## 5. Test Execution Schedule

```
WEEK 1 (Monday-Friday)

┌─────────────────────────────────────┐
│ MONDAY: Setup & Preparation         │
├─────────────────────────────────────┤
│ 9-10 AM:   Sprint planning          │
│ 10-12 PM:  AI code analysis         │
│ 1-5 PM:    Setup test environments  │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ TUESDAY: High-Risk Testing          │
├─────────────────────────────────────┤
│ 8-9 AM:    Run all Q1 unit tests    │
│ 9 AM-12 PM: Run high-risk Q3 tests  │
│ 1-5 PM:    Manual exploratory (HR)  │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ WEDNESDAY: Standard Testing         │
├─────────────────────────────────────┤
│ 8-10 AM:   Run regression tests     │
│ 10 AM-12 PM: Q3 standard tests      │
│ 1-5 PM:    Manual testing (MR)      │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ THURSDAY: Performance & Security    │
├─────────────────────────────────────┤
│ 8-12 PM:   Load testing             │
│ 1-3 PM:    Security scanning        │
│ 3-5 PM:    Defect triage            │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ FRIDAY: Quality Gate & Release      │
├─────────────────────────────────────┤
│ 9-10 AM:   Final bug fixes          │
│ 10-11 AM:  Smoke tests              │
│ 11 AM-12 PM: Quality gate decision  │
│ 1-5 PM:    Prepare for release      │
└─────────────────────────────────────┘
```

---

## 6. AI Test Generation Tracking

### AI-Generated Test Cases

| Original Story | AI Prompt | Generated Tests | Approved | Added |
|----------------|-----------|-----------------|----------|-------|
| JIRA-123: Bulk Update | Prompt #1 | 8 scenarios | ✅ | ✅ |
| JIRA-124: Payment Flow | Prompt #3 | 12 unit tests | ✅ | ✅ |
| JIRA-125: UI Components | Prompt #5 | 6 Jest tests | ✅ | ✅ |

**AI Test Generation Summary:**
- Total Scenarios Generated: 26
- Scenarios Approved: 24 (92%)
- Scenarios Rejected/Modified: 2 (8%)
- Time Saved vs Manual: 18 hours

---

## 7. Defects & Issues Log

```
| ID | Issue | Severity | Status | Resolution |
|----|-------|----------|--------|------------|
| D001 | Login fails with special chars | CRITICAL | OPEN | Need fix |
| D002 | Report export has wrong date | MAJOR | RESOLVED | Merged |
| D003 | UI button misaligned | MINOR | DEFERRED | Next sprint |
```

---

## 8. Testing Assumptions & Dependencies

### Assumptions
- [ ] Test environment stable and available
- [ ] Test data provided by [Date]
- [ ] Developers available for pair testing
- [ ] No production hotfixes blocking testing
- [ ] All code merged to main by [Date]

### Dependencies
- [ ] Salesforce org provisioned: [Date]
- [ ] GitHub Actions pipeline working
- [ ] Jira webhooks configured
- [ ] AI service available and trained

### Risks & Mitigation

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| Test env down | Medium | High | Use backup org, daily backups |
| Dev not available | Low | Medium | Pre-pair on critical areas |
| Defects block release | Medium | High | Daily triage, emergency fixes |
| Low test pass rate | Medium | High | AI risk scoring, early detection |

---

## 9. Sign-Off & Approval

### Test Lead Sign-Off
- [ ] Test Plan Complete
- [ ] All tests executed
- [ ] Quality gate met
- [ ] Release ready

**Test Lead:** [Name] ________________ **Date:** [Date]

### Quality Gate Decision

```
Checklist:
├─ Test Pass Rate: [%]  (Target: ≥95%)
├─ Code Coverage: [%]  (Target: ≥85%)
├─ Critical Defects: [0]  (Target: 0)
├─ Major Defects: [#]  (Target: ≤2)
├─ Release Readiness Score: [/10]  (Target: ≥8)
└─ Quality Gate: ✅ PASS / ⚠️ CAUTION / ❌ HOLD

Release Recommendation: ✅ APPROVED / ❌ BLOCKED
```

### Approvers

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Test Lead | [Name] | ________________ | [Date] |
| Eng Manager | [Name] | ________________ | [Date] |
| Product Manager | [Name] | ________________ | [Date] |

---

## 10. Post-Release Activities

### Monitoring Plan
- [ ] 1-hour check-in: Error rates, performance
- [ ] 4-hour check-in: Feature stability
- [ ] 24-hour check-in: Full validation
- [ ] Weekly: Monitor defects and AI model accuracy

### Feedback & Learning
- [ ] Collect team feedback
- [ ] Update AI models with actual results
- [ ] Document lessons learned
- [ ] Update test plans for next sprint

### Metrics to Track
- Test execution time: [Baseline] → [Target]
- Code coverage: [%]
- Defect escape rate: [%]
- AI prediction accuracy: [%]

---

## Appendix A: Test Data Requirements

```json
{
  "accounts": 100,
  "contacts_per_account": 5,
  "opportunities": 50,
  "special_scenarios": {
    "premium_accounts": 20,
    "locked_accounts": 5,
    "high_volume_accounts": 1
  }
}
```

---

## Appendix B: Tool Configuration

### Salesforce Org
- Org Name: [Dev Org Name]
- Org ID: [ID]
- Apex Code Coverage Requirement: 85%

### GitHub Actions
- Workflow: `.github/workflows/test-automation.yml`
- Triggers: Push to main, PR creation
- Parallel Jobs: 4

### AI Service
- Provider: [OpenAI/Claude/Internal]
- Models: Test generation, defect prediction, impact analysis
- Cost Per Sprint: [Estimate]

---

## Appendix C: Contact Information

| Role | Name | Email | Phone |
|------|------|-------|-------|
| Test Lead | [Name] | [Email] | [Phone] |
| QA Engineer | [Name] | [Email] | [Phone] |
| Dev Lead | [Name] | [Email] | [Phone] |
| Product Manager | [Name] | [Email] | [Phone] |

---

**Document Version:** 1.0  
**Last Updated:** [Date]  
**Next Review:** [Date]
```

---

## How to Use This Template

1. **Copy** this template to your project
2. **Customize** sections for your release
3. **Share** with team for feedback
4. **Execute** tests according to schedule
5. **Update** daily with progress
6. **Publish** final report after release

---

## AI Integration Points

### Point 1: Generate Initial Test Plan
```
Prompt: "Generate a test plan for this release:
[PASTE STORIES AND AC]

Include: Test cases, effort estimation, schedule"

Output: Partial test plan (review and customize)
```

### Point 2: Estimate Test Effort
```
Prompt: "Estimate testing effort for [X] stories with [Y] components:
[PASTE COMPONENT LIST]

Consider: Unit tests, integration, UI, performance"

Output: Hour-by-hour breakdown
```

### Point 3: Generate Test Cases
```
Prompt: "For this story, generate test cases:
[PASTE STORY]

Include: Positive, negative, edge cases"

Output: Detailed test cases
```

---

## Monthly Template Variations

- **Small Release (1-3 stories):** Use condensed version
- **Major Release (15+ stories):** Use expanded version with multiple test leads
- **Hotfix (emergency):** Use simplified rapid version
