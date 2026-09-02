# Change Control (QA Governance)

## Overview
Change Control ensures all changes to code, environments, configurations, and processes are tracked, reviewed, approved, and validated. It prevents unauthorized changes and reduces release risk.

---

## 1. Change Types

### 1.1 Code Changes
- Features
- Bug fixes
- Refactoring
- Hotfixes

### 1.2 Environment Changes
- Infrastructure updates
- Configuration changes
- Database refreshes
- Service restarts

### 1.3 Process Changes
- Updates to QA workflows
- SOP modifications
- Checklist updates
- Governance rule changes

### 1.4 Release Changes
- Scope adjustments
- Timeline changes
- Emergency patches

---

## 2. Change Control Process

### Step 1: Change Request
- Change documented in Jira/ADO
- Includes description, impact, risk, and owner

### Step 2: Review & Approval
- Reviewed by QA Lead, Dev Lead, PM
- High-risk changes require leadership approval

### Step 3: Implementation
- Change implemented by Dev/Ops
- QA notified before deployment
- Environment stability validated

### Step 4: Testing & Verification
- Smoke test
- Targeted regression
- Integration validation
- Defect logging (if needed)

### Step 5: Documentation Update
- SOPs, checklists, or release notes updated
- Change logged in governance records

### Step 6: Closure
- QA signs off
- Change marked as completed
- Audit trail maintained

---

## 3. Emergency Change Control (Hotfix)

Emergency changes follow a shortened but strict process:
- Immediate triage
- Leadership approval
- Hotfix deployment
- Smoke + targeted regression
- Post-release validation
- Documentation updated afterward

---

## 4. Change Control Governance
- All changes must have traceability
- No undocumented changes allowed
- All changes must be testable
- All changes must be communicated to QA
- All changes must be included in release readiness review

---

## Conclusion
Change Control ensures stability, predictability, and accountability across all releases. It protects the product from uncontrolled changes and strengthens QA governance.
