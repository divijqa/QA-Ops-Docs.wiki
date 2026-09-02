# Bug Lifecycle (QA Operations)

## Overview
The Bug Lifecycle defines how defects are identified, documented, triaged, fixed, verified, and closed within QA Operations. It ensures consistency, transparency, and predictable quality across all projects.

---

## 1. Bug Identification
- Issue discovered during functional, regression, exploratory, or smoke testing.
- QA validates that the behavior is reproducible and not expected.
- Evidence captured (screenshots, logs, recordings).

---

## 2. Bug Logging
A defect must include:
- Clear **title**
- **Steps to reproduce**
- **Expected vs actual behavior**
- **Environment details**
- **Impact assessment**
- **Attachments** (logs, screenshots, recordings)

All bugs must be logged in the designated tracking system (Jira, Azure DevOps, etc.).

---

## 3. Bug Categorization
QA assigns:
- **Severity** — Impact on system or user.
- **Priority** — Urgency for fix.
- **Component/Module** — Area of the application affected.
- **Tags/Labels** — Regression, environment, performance, etc.

---

## 4. Bug Triage
The triage team (QA + Dev + PM) reviews:
- Validity of the defect
- Severity/Priority adjustments
- Assignment to the correct developer/team
- Target fix version
- Dependencies or blockers
- Need for hotfix vs regular release

---

## 5. Bug Assignment
- Developer receives the bug with full context.
- Clarifications requested if needed.
- QA ensures the defect is actionable and unambiguous.

---

## 6. Bug Fixing
Developer:
- Reproduces the issue
- Implements fix
- Performs unit testing
- Marks bug as **Ready for QA / Resolved**

---

## 7. Fix Verification
QA:
- Reproduces original steps
- Confirms fix works as expected
- Performs targeted regression on impacted areas
- Marks bug as **Verified** if successful
- Reopens bug if issue persists or fix introduces new problems

---

## 8. Bug Closure
A bug is closed only when:
- Fix is verified
- No regressions found
- Acceptance criteria met
- Documentation updated (if needed)

---

## 9. Post-Release Monitoring
QA monitors production for:
- Recurrence of the defect
- Related issues
- Hotfix requirements
- RCA (Root Cause Analysis) if defect escapes to production

---

## 10. Continuous Improvement
- Add learnings to QA Ops knowledge base
- Update triage rules, severity definitions, or workflows
- Improve test coverage to prevent recurrence
- Feed insights into regression suite and automation backlog

---

## Conclusion
The Bug Lifecycle ensures defects are handled consistently, transparently, and efficiently — reducing risk, improving product stability, and strengthening QA operational maturity.
