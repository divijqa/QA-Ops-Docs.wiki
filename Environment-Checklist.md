# Environment Checklist (QA Operations)

## Overview
The Environment Checklist ensures that all QA environments are stable, configured correctly, and ready for testing. It prevents environment‑related blockers, reduces test flakiness, and improves overall release quality.

---

## 1. Pre‑Deployment Checklist

### Build & Deployment
- [ ] Deployment completed successfully
- [ ] Correct build version deployed
- [ ] Deployment logs reviewed for errors
- [ ] Rollback plan documented

### Configuration
- [ ] Feature flags set correctly
- [ ] Environment variables configured
- [ ] API endpoints updated and reachable
- [ ] Third‑party integrations configured

---

## 2. Environment Stability Checklist

### Services & APIs
- [ ] All core services running
- [ ] API health checks passing
- [ ] No major errors in logs
- [ ] Latency within acceptable range

### Application Health
- [ ] Application loads without errors
- [ ] No broken pages or missing assets
- [ ] Basic navigation functional
- [ ] No critical UI rendering issues

---

## 3. Data & Accounts Checklist

### Test Data
- [ ] Required test data available
- [ ] Data refresh completed (if applicable)
- [ ] No corrupted or missing data sets

### Test Accounts
- [ ] QA test accounts active
- [ ] Roles and permissions validated
- [ ] MFA/SSO working as expected

---

## 4. Integration Checklist

### Internal Integrations
- [ ] Database connections stable
- [ ] Cache services functioning
- [ ] Message queues operational

### External Integrations
- [ ] Payment gateway reachable
- [ ] Email/SMS services functioning
- [ ] Third‑party APIs responding correctly

---

## 5. Environment Access Checklist

- [ ] QA team has required access
- [ ] Dev and PM access validated
- [ ] No permission issues
- [ ] VPN/SSO/MFA functioning

---

## 6. Monitoring & Logging Checklist

### Monitoring
- [ ] Dashboards accessible
- [ ] Alerts configured correctly
- [ ] No critical alerts active

### Logging
- [ ] Logs accessible (ELK, Splunk, CloudWatch)
- [ ] Error logs reviewed
- [ ] No recurring critical errors

---

## 7. Pre‑Testing Checklist

### Smoke Readiness
- [ ] Environment stable for smoke testing
- [ ] No open environment blockers
- [ ] Deployment validated by Ops

### QA Readiness
- [ ] QA notified of deployment completion
- [ ] Test plan updated for environment changes
- [ ] Tools and integrations validated

---

## 8. Environment Issue Handling Checklist

- [ ] Issue logged with full details
- [ ] Severity assigned correctly
- [ ] Ops notified immediately
- [ ] Status tracked until resolution
- [ ] QA validates fix and rechecks environment

---

## Conclusion
The Environment Checklist ensures QA teams operate in stable, predictable environments. It reduces test flakiness, prevents delays, and strengthens release confidence across all projects.
