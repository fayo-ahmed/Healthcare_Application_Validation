# Risk Assessment

**Project:** Healthcare Appointment Management System (HAMS)  
**Document ID:** RA-HAMS-001  
**Version:** 1.0  
**Prepared By:** Fayo Ahmed 
**Date:** April 2026

---

# 1. Purpose

This document identifies potential risks associated with the Healthcare Appointment Management System and evaluates the impact of each requirement if it does not perform as intended. The results of this assessment help prioritize validation testing activities.

---

# 2. Risk Rating Criteria

## Severity

| Rating | Description |
|---------|-------------|
| High | Failure could affect patient safety, data integrity, or critical business operations. |
| Medium | Failure impacts system functionality but has limited operational impact. |
| Low | Failure causes minor inconvenience without affecting critical functionality. |

## Likelihood

| Rating | Description |
|---------|-------------|
| High | Failure is likely to occur during normal system use. |
| Medium | Failure may occur occasionally. |
| Low | Failure is unlikely under normal operating conditions. |

---

# 3. Risk Assessment Matrix

| Requirement | Description | Severity | Likelihood | Risk Level | Mitigation |
|------------|-------------|----------|------------|------------|------------|
| URS-001 | User Login | High | Medium | High | Functional testing, negative testing |
| URS-002 | Invalid Login Handling | High | Medium | High | Boundary value and negative testing |
| URS-003 | Appointment Scheduling | High | Medium | High | End-to-end workflow testing |
| URS-004 | Prevent Double Booking | High | Medium | High | Concurrency and validation testing |
| URS-005 | Appointment Cancellation | Medium | Medium | Medium | Functional testing |
| URS-006 | Appointment Rescheduling | Medium | Medium | Medium | Functional testing |
| URS-007 | Appointment Confirmation | Low | Medium | Low | UI verification |
| URS-008 | Appointment History | Medium | Low | Medium | Data verification |
| URS-009 | Mandatory Fields | High | Medium | High | Input validation testing |
| URS-010 | Prevent Past Appointments | High | Low | Medium | Date validation testing |
| URS-011 | Session Timeout | Medium | Medium | Medium | Security testing |
| URS-012 | Access Control | High | Low | High | Authorization testing |
| URS-013 | Audit Timestamp | Medium | Low | Medium | Database verification |
| URS-014 | Administrator Access | High | Low | High | Role-based access testing |
| URS-015 | Confirmation Notification | Low | Medium | Low | Functional verification |

---

# 4. Risk Summary

## High Risk Requirements

- User authentication
- Appointment scheduling
- Double-booking prevention
- Mandatory field validation
- User access control
- Administrator permissions

These requirements require comprehensive validation because failures could affect data integrity, security, or essential business operations.

---

## Medium Risk Requirements

- Appointment cancellation
- Appointment rescheduling
- Appointment history
- Session timeout
- Audit trail

These functions support normal application use and require standard functional testing.

---

## Low Risk Requirements

- Confirmation notifications

Failures in these features would have minimal impact on overall system functionality but will still be verified during validation.

---

# 5. Validation Strategy

The validation effort will focus on high-risk functionality first. Operational Qualification (OQ) test cases will provide complete coverage of all High Risk requirements, while medium- and low-risk features will receive validation proportional to their assessed risk.

---

# Revision History

| Version | Date | Description | Author |
|----------|------|-------------|--------|
| 1.0 | April 2026 | Initial release | Fayo Ahmed |