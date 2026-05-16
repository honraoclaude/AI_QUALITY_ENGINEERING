# RELEASE_READINESS_SCORING.md

**AI-driven release readiness assessment and go/no-go decision framework**

## Release Readiness Formula

```
RELEASE_READINESS_SCORE = (
    Test_Execution_Score × 0.35 +
    Code_Quality_Score × 0.25 +
    Defect_Assessment_Score × 0.25 +
    Risk_Mitigation_Score × 0.15
) / 100

Scale: 0-10

GO/NO-GO DECISION:
├─ 9-10:  ✅ APPROVED - Release immediately
├─ 7-8:   ⚠️  CAUTION - Release with monitoring
├─ 5-6:   🟠 HOLD - Fix issues before release
└─ 0-4:   ❌ BLOCKED - Do not release
```

---

## Scoring Components

### 1. Test Execution Score (0-35 points)

```
Test Pass Rate (0-20 points):
├─ ≥99%: 20 pts  ✅ Excellent
├─ 98%:  18 pts
├─ 95%:  15 pts  ✅ Acceptable
├─ 90%:  10 pts
├─ 85%:   5 pts  ⚠️ Risky
└─ <85%:  0 pts  ❌ Unacceptable

Test Coverage (0-15 points):
├─ ≥95%: 15 pts  ✅ Excellent
├─ 90%:  12 pts  ✅ Acceptable
├─ 85%:  10 pts
├─ 80%:   7 pts
└─ <80%:  0 pts  ❌ Unacceptable

Calculation: Pass_Rate_Points + Coverage_Points
```

### 2. Code Quality Score (0-25 points)

```
Static Analysis (0-10 points):
├─ No issues:      10 pts ✅
├─ 1-5 warnings:    7 pts
├─ 5-10 warnings:   4 pts ⚠️
└─ >10 warnings:    0 pts ❌

Code Coverage Distribution (0-10 points):
├─ No gaps <80%:   10 pts ✅
├─ <5% gap:         8 pts ✅
├─ 5-10% gap:       5 pts ⚠️
└─ >10% gap:        0 pts ❌

Code Review (0-5 points):
├─ All PRs approved: 5 pts ✅
├─ 90%+ approved:    4 pts
├─ 75%+ approved:    2 pts ⚠️
└─ <75% approved:    0 pts ❌

Calculation: Analysis + Distribution + Review
```

### 3. Defect Assessment Score (0-25 points)

```
Defect Severity (0-15 points):
├─ No critical:        15 pts ✅
├─ 1 critical (fixed):  10 pts ✅
├─ 1 critical (open):   5 pts  ⚠️
└─ 2+ critical (open):  0 pts  ❌

AND

Defect Resolution Rate (0-10 points):
├─ 100% resolved:  10 pts ✅
├─ 90%+ resolved:   8 pts ✅
├─ 75%+ resolved:   5 pts ⚠️
└─ <75% resolved:   0 pts ❌

Calculation: max(Severity, 0) + Resolution
```

### 4. Risk Mitigation Score (0-15 points)

```
High-Risk Components Testing (0-8 points):
├─ 100% tested:     8 pts ✅
├─ 90%+ tested:     6 pts ✅
├─ 75%+ tested:     3 pts ⚠️
└─ <75% tested:     0 pts ❌

Regression Coverage (0-5 points):
├─ ≥85% of prev:    5 pts ✅
├─ 75-85% of prev:  3 pts ✅
└─ <75% of prev:    0 pts ❌

Deployment Readiness (0-2 points):
├─ Rollback tested: 2 pts ✅
└─ Not tested:      0 pts ❌

Calculation: Components + Regression + Deployment
```

---

## Example Release Readiness Assessment

### Example 1: PASS with High Confidence

```
RELEASE: Payment Processing Module
DATE: May 20, 2026

╔════════════════════════════════════════════════════╗
║        RELEASE READINESS SCORECARD                 ║
╚════════════════════════════════════════════════════╝

TEST EXECUTION SCORE: 33/35 ✅
├─ Test Pass Rate: 98% → 18/20 pts
├─ Test Coverage: 94% → 15/15 pts
└─ Total: 33 points

CODE QUALITY SCORE: 24/25 ✅
├─ Static Analysis: 10/10 pts (no issues)
├─ Coverage Distribution: 10/10 pts (no gaps)
├─ Code Review: 4/5 pts (95% approved)
└─ Total: 24 points

DEFECT ASSESSMENT SCORE: 23/25 ✅
├─ Severity: 15/15 pts (no critical)
├─ Resolution: 8/10 pts (90% resolved, 2 deferred)
└─ Total: 23 points

RISK MITIGATION SCORE: 15/15 ✅
├─ High-Risk Components: 8/8 pts (100% tested)
├─ Regression Coverage: 5/5 pts (90% of baseline)
├─ Deployment Readiness: 2/2 pts (rollback tested)
└─ Total: 15 points

╔════════════════════════════════════════════════════╗
║  FINAL RELEASE READINESS SCORE: 9.5/10  ✅ PASS   ║
╚════════════════════════════════════════════════════╝

RECOMMENDATION: ✅ APPROVED FOR PRODUCTION RELEASE

Release Strategy:
├─ Deployment: Immediate (high confidence)
├─ Monitoring: Standard (1-4 hour check-in)
├─ Rollback: Prepared if needed
└─ Communication: Notify stakeholders

Deferred Items (for next sprint):
├─ 2 minor defects (non-critical)
└─ Code coverage improvement for utilities

Sign-Off:
├─ Test Lead: [Name] ✅
├─ Eng Manager: [Name] ✅
└─ Product Manager: [Name] ✅

═══════════════════════════════════════════════════════
Release Date: May 20, 2026, 2:00 PM PT
═══════════════════════════════════════════════════════
```

### Example 2: HOLD for Fixes

```
RELEASE: Account Module Updates
DATE: May 20, 2026

╔════════════════════════════════════════════════════╗
║        RELEASE READINESS SCORECARD                 ║
╚════════════════════════════════════════════════════╝

TEST EXECUTION SCORE: 15/35 ⚠️
├─ Test Pass Rate: 88% → 10/20 pts  ⚠️ Below 95%
├─ Test Coverage: 78% → 5/15 pts    ⚠️ Below 80%
└─ Total: 15 points

CODE QUALITY SCORE: 18/25 ⚠️
├─ Static Analysis: 4/10 pts (8 warnings)
├─ Coverage Distribution: 7/10 pts (12% gaps)
├─ Code Review: 7/10 pts (All approved)
└─ Total: 18 points

DEFECT ASSESSMENT SCORE: 8/25 ❌
├─ Severity: 5/15 pts (1 critical, OPEN)
├─ Resolution: 3/10 pts (70% resolved)
└─ Total: 8 points

RISK MITIGATION SCORE: 10/15 ⚠️
├─ High-Risk Components: 3/8 pts (60% tested)
├─ Regression Coverage: 5/5 pts (85% of baseline)
├─ Deployment Readiness: 2/2 pts (rollback tested)
└─ Total: 10 points

╔════════════════════════════════════════════════════╗
║  FINAL RELEASE READINESS SCORE: 5.1/10  🟠 HOLD   ║
╚════════════════════════════════════════════════════╝

RECOMMENDATION: 🟠 HOLD - DO NOT RELEASE YET

Blockers (Must Fix Before Release):
├─ 1 CRITICAL defect (open)
│  └─ "Account update fails with special characters"
│     Impact: Revenue processing broken
│     Required: Fix + test confirmation
│
├─ Test Pass Rate: 88% → need ≥95%
│  └─ Fix 5 failing tests:
│     - Permission tests (3)
│     - Data validation tests (2)
│
├─ Code Coverage: 78% → need ≥85%
│  └─ Gaps in:
│     - Error handling code (high-risk)
│     - Validation logic (critical path)
│
└─ High-Risk Components: 60% tested → need 90%+
   └─ Increase Account service tests from 4 to 8 test cases

Required Actions (in priority order):

PRIORITY 1: FIX CRITICAL DEFECT (2 hours)
├─ Developer: [Name]
├─ Root Cause: Regex not handling Unicode
├─ Fix: Update regex pattern
├─ Test: Add test case for special characters
└─ Deadline: Today by 4 PM

PRIORITY 2: ADD MISSING TESTS (4 hours)
├─ QA: [Name]
├─ Add permission tests (3 tests)
├─ Add data validation tests (2 tests)
├─ Add Account service edge cases (4 tests)
└─ Deadline: Today by 6 PM

PRIORITY 3: FIX FLAKY TESTS (2 hours)
├─ QA: [Name]
├─ Diagnose 5 failing tests
├─ Add wait conditions or retry logic
└─ Deadline: Today by 6 PM

Re-Assessment Plan:
├─ After fixes: Re-run all tests
├─ Target: Achieve 9+/10 score
├─ New assessment: May 21, 9 AM
├─ Release decision: May 21, 10 AM
└─ Potential release window: May 21, 2 PM (if pass)

Contingency (If Fixes Not Complete):
├─ Option A: Defer to next sprint
├─ Option B: Release with reduced scope (defer Account updates)
└─ Decision: Made by Product Manager if needed

═══════════════════════════════════════════════════════
Status: 🟠 RELEASE BLOCKED
Next Assessment: May 21, 2026, 9:00 AM
═══════════════════════════════════════════════════════
```

---

## Automated Release Readiness Reporting

### Python Script

```python
#!/usr/bin/env python3
"""
Release Readiness Scorer
Calculates release readiness and generates go/no-go decision

Usage:
    python release_readiness_scorer.py --results test-results.json
"""

import json
import sys
from datetime import datetime
from typing import Dict

class ReleaseReadinessScorer:
    def __init__(self, test_results: Dict, defect_data: Dict, coverage_data: Dict):
        self.test_results = test_results
        self.defect_data = defect_data
        self.coverage_data = coverage_data
    
    def calculate_test_execution_score(self) -> int:
        """Calculate test execution score (0-35)"""
        # Pass rate
        pass_rate = self.test_results.get('pass_rate', 0)
        if pass_rate >= 0.99:
            pass_pts = 20
        elif pass_rate >= 0.98:
            pass_pts = 18
        elif pass_rate >= 0.95:
            pass_pts = 15
        elif pass_rate >= 0.90:
            pass_pts = 10
        else:
            pass_pts = max(0, int(pass_rate * 20))
        
        # Coverage
        coverage = self.coverage_data.get('overall_coverage', 0)
        if coverage >= 0.95:
            cov_pts = 15
        elif coverage >= 0.90:
            cov_pts = 12
        elif coverage >= 0.85:
            cov_pts = 10
        elif coverage >= 0.80:
            cov_pts = 7
        else:
            cov_pts = 0
        
        return pass_pts + cov_pts
    
    def calculate_code_quality_score(self) -> int:
        """Calculate code quality score (0-25)"""
        # Static analysis
        warnings = self.test_results.get('static_warnings', 0)
        if warnings == 0:
            sa_pts = 10
        elif warnings <= 5:
            sa_pts = 7
        elif warnings <= 10:
            sa_pts = 4
        else:
            sa_pts = 0
        
        # Coverage gaps
        coverage_gaps = self.coverage_data.get('coverage_gaps_pct', 0)
        if coverage_gaps == 0:
            gap_pts = 10
        elif coverage_gaps <= 5:
            gap_pts = 8
        elif coverage_gaps <= 10:
            gap_pts = 5
        else:
            gap_pts = 0
        
        # Code review
        approved_prs = self.test_results.get('approved_prs_pct', 0)
        if approved_prs == 100:
            review_pts = 5
        elif approved_prs >= 90:
            review_pts = 4
        elif approved_prs >= 75:
            review_pts = 2
        else:
            review_pts = 0
        
        return sa_pts + gap_pts + review_pts
    
    def calculate_defect_assessment_score(self) -> int:
        """Calculate defect assessment score (0-25)"""
        # Severity
        critical_open = self.defect_data.get('critical_open', 0)
        critical_total = self.defect_data.get('critical_total', 0)
        
        if critical_open == 0:
            severity_pts = 15
        elif critical_open == 1 and critical_total > 1:  # Fixed some
            severity_pts = 10
        elif critical_open == 1:  # Still open
            severity_pts = 5
        else:
            severity_pts = 0
        
        # Resolution rate
        resolved_rate = self.defect_data.get('resolution_rate', 0)
        if resolved_rate == 1.0:
            resolve_pts = 10
        elif resolved_rate >= 0.90:
            resolve_pts = 8
        elif resolved_rate >= 0.75:
            resolve_pts = 5
        else:
            resolve_pts = 0
        
        return severity_pts + resolve_pts
    
    def calculate_risk_mitigation_score(self) -> int:
        """Calculate risk mitigation score (0-15)"""
        # High-risk components
        highrisk_coverage = self.coverage_data.get('highrisk_coverage', 0)
        if highrisk_coverage >= 1.0:
            risk_pts = 8
        elif highrisk_coverage >= 0.90:
            risk_pts = 6
        elif highrisk_coverage >= 0.75:
            risk_pts = 3
        else:
            risk_pts = 0
        
        # Regression
        regression_coverage = self.coverage_data.get('regression_coverage_vs_baseline', 0)
        if regression_coverage >= 0.85:
            regress_pts = 5
        elif regression_coverage >= 0.75:
            regress_pts = 3
        else:
            regress_pts = 0
        
        # Deployment readiness
        rollback_tested = self.test_results.get('rollback_tested', False)
        deploy_pts = 2 if rollback_tested else 0
        
        return risk_pts + regress_pts + deploy_pts
    
    def calculate_release_readiness_score(self) -> Dict:
        """Calculate overall release readiness"""
        test_score = self.calculate_test_execution_score()
        quality_score = self.calculate_code_quality_score()
        defect_score = self.calculate_defect_assessment_score()
        risk_score = self.calculate_risk_mitigation_score()
        
        # Weighted calculation
        total_score = (
            (test_score / 35) * 0.35 +
            (quality_score / 25) * 0.25 +
            (defect_score / 25) * 0.25 +
            (risk_score / 15) * 0.15
        ) * 10
        
        # Determine decision
        if total_score >= 9:
            decision = "APPROVED"
            recommendation = "Release immediately"
        elif total_score >= 7:
            decision = "CAUTION"
            recommendation = "Release with monitoring"
        elif total_score >= 5:
            decision = "HOLD"
            recommendation = "Fix issues before release"
        else:
            decision = "BLOCKED"
            recommendation = "Do not release"
        
        return {
            'overall_score': round(total_score, 1),
            'test_score': test_score,
            'quality_score': quality_score,
            'defect_score': defect_score,
            'risk_score': risk_score,
            'decision': decision,
            'recommendation': recommendation,
            'timestamp': datetime.now().isoformat()
        }


# Main execution
if __name__ == '__main__':
    # Example usage
    test_results = {
        'pass_rate': 0.96,
        'static_warnings': 3,
        'approved_prs_pct': 100,
        'rollback_tested': True
    }
    
    defect_data = {
        'critical_open': 0,
        'critical_total': 1,
        'resolution_rate': 0.92
    }
    
    coverage_data = {
        'overall_coverage': 0.89,
        'coverage_gaps_pct': 3,
        'highrisk_coverage': 0.95,
        'regression_coverage_vs_baseline': 0.88
    }
    
    scorer = ReleaseReadinessScorer(test_results, defect_data, coverage_data)
    result = scorer.calculate_release_readiness_score()
    
    print(json.dumps(result, indent=2))
    
    # Output: Release readiness score and decision
```

---

## Checklist for Release

Use this template before each release:

- [ ] Test Pass Rate ≥95%
- [ ] Code Coverage ≥85%
- [ ] No CRITICAL open defects
- [ ] 90%+ defects resolved
- [ ] All high-risk components tested 90%+
- [ ] Static analysis warnings <10
- [ ] Code reviews completed
- [ ] Rollback plan documented
- [ ] Stakeholders notified
- [ ] Release notes finalized
- [ ] Monitoring configured
- [ ] Team trained on new features

**Release Readiness Score:** ____ / 10

**Release Decision:** ☐ APPROVED  ☐ CAUTION  ☐ HOLD  ☐ BLOCKED
