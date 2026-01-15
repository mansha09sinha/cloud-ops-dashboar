# Cloud Operations Support - Fresher's Guide

Welcome to the world of Cloud Operations! This guide is designed to help you understand the basics of your daily role.

## 1. What is an SOP?
**SOP** stands for **Standard Operating Procedure**.
It is a set of step-by-step instructions compiled by an organization to help workers carry out complex routine operations.

### Why are SOPs important?
- **Consistency**: Ensures everyone performs tasks the same way.
- **Efficiency**: Reduces time spent figuring out "what to do".
- **Safety**: Prevents critical errors (like accidentally shutting down a production server).

In this dashboard, your **Daily SOP Checklist** simulates the morning checks a support engineer does, such as verifying that servers are running and disk space is healthy.

---

## 2. Daily Checklist Explanation
Every day, a cloud support engineer usually starts with a checklist:
- **VM Status**: Are the critical Virtual Machines (VMs) running?
- **Disk Usage**: Is any server running out of space (e.g., >90% full)?
- **Alerts**: Are there any red alerts on the monitoring dashboard?

If you find anything wrong, you don't just "fix" it immediately. You **document it** first (Incident Log) and then follow the specific SOP for that issue.

---

## 3. Common Cloud Incidents
Here are some common issues you might face:
- **Connectivity Loss**: Users cannot connect to the server (SSH/RDP fails).
  - *Check*: Security groups (firewalls), Network ACLs, or if the VM is stopped.
- **High CPU/Memory**: Server is slow.
  - *Check*: What process is eating up resources? (Simulated in Dashboard).
- **Disk Full**: Application stops writing logs or crashes.
  - *Solution*: Clean up old logs (log rotation) or add more disk space.

---

## 4. Fresher Responsibilities
As a fresher, your primary goal is **L1 Support (Level 1)**:
1. **Monitor**: Watch dashboards and alerts.
2. **Triaging**: When an alert comes, identify priority (High/Medium/Low).
3. **Basic Troubleshooting**: Follow the SOP. Restart a service, clear cache, etc.
4. **Escalation**: If the SOP doesn't solve it, pass it to L2/L3 engineers with detailed notes.
5. **Documentation**: LOG EVERYTHING. If it's not written down, it didn't happen.

---

*Remember: In Enterprise Cloud Ops, "Process" is King. Never stick your neck out without an SOP!*
