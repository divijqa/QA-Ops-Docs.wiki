# Bug Triage Workflow (QA Operations)

## Overview
The Bug Triage Workflow defines how defects are reviewed, prioritized, assigned, and tracked. It ensures consistent severity assignment, efficient resolution, and clear communication across QA, Dev, and PM.

---

## 1. Triage Preparation
- QA logs all new defects with complete details
- Screenshots/logs attached
- Environment details included
- Steps to reproduce validated
- Duplicate check performed
- Defects grouped by module or feature

---

## 2. Triage Meeting Participants
- QA Lead
- QA Engineer(s)
- Dev Lead
- Assigned Developer(s)
- Product Manager (optional)
- Ops (if environment issues present)

---

## 3. Triage Review Process

### 3.1 Review Defect Details
- Validate description clarity
- Confirm reproducibility
- Review logs and evidence
- Identify impacted modules

### 3.2 Severity Assignment
- **Critical:** System unusable, production impact
- **High:** Major functionality broken
- **Medium:** Partial impact, workaround exists
- **Low:** Minor or cosmetic issue

### 3.3 Priority Assignment
- **P1:** Immediate fix required
- **P2:** Fix in next release
- **P3:** Fix when capacity allows
- **P4:** Backlog item

### 3.4 Categorization
- Component/module tagging
- Labels (regression, environment, performance, UI, API)
- Root cause hints (if known)

---

## 4. Assignment
- Defect assigned to correct developer/team
- Dependencies identified
- Clarifications requested (if needed)
- Target fix version set

---

## 5. Communication
- Blockers escalated immediately
- High‑severity defects communicated to PM
- Environment issues communicated to Ops
- Fix timelines shared with QA

---

## 6. Post‑Triage Actions
- Defects updated with triage decisions
- Severity/priority finalized
- QA prepares verification plan
- Dev begins fix implementation
- PM reviews high‑impact defects

---

## 7. Tracking & Follow‑Up
- QA monitors fix progress
- Reopened defects tracked separately
- Blockers reviewed daily
- Triage summary shared with stakeholders

---

## Conclusion
The Bug Triage Workflow ensures defects are handled consistently, prioritized correctly, and resolved efficiently — improving release stability and cross‑team alignment.
