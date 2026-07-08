# Requirements Traceability Matrix (RTM)

**Project:** Healthcare Appointment Management System (HAMS)  
**Document ID:** RTM-HAMS-001  
**Version:** 1.0  
**Prepared By:** Fayo Ahmed  
**Date:** April 2026  
**Status:** Approved

---

# 1. Purpose

The Requirements Traceability Matrix (RTM) provides end-to-end traceability between user requirements, risk assessments, validation test cases, execution results, and identified defects. This ensures every approved requirement has been verified and its validation status is documented.

---

# 2. Traceability Matrix

| Requirement | Description | Risk | Test Case | Execution Result | Defect | Retest | Final Status |
|-------------|-------------|------|-----------|------------------|--------|--------|--------------|
| URS-001 | User Login | High | TC-001 | Pass | — | — | Verified |
| URS-002 | Invalid Login Handling | High | TC-002 | Fail | BUG-001 | Pass | Verified |
| URS-003 | Schedule Appointment | High | TC-003 | Pass | — | — | Verified |
| URS-004 | Prevent Double Booking | High | TC-004 | Fail | BUG-002 | Pass | Verified |
| URS-005 | Cancel Appointment | Medium | TC-005 | Pass | — | — | Verified |
| URS-006 | Reschedule Appointment | Medium | TC-006 | Pass | — | — | Verified |
| URS-007 | Appointment Confirmation | Medium | TC-007 | Fail | BUG-003 | Pass | Verified |
| URS-008 | Appointment History | Medium | TC-008 | Pass | — | — | Verified |
| URS-009 | Mandatory Fields | High | TC-009 | Fail | BUG-004 | Pass | Verified |
| URS-010 | Prevent Past Appointments | Medium | TC-010 | Pass | — | — | Verified |
| URS-011 | Session Timeout | Medium | TC-011 | Fail | BUG-005 | Pass | Verified |
| URS-012 | Patient Access Control | High | TC-012 | Pass | — | — | Verified |
| URS-013 | Audit Timestamp | Medium | TC-013 | Pass | — | — | Verified |
| URS-014 | Administrator Access | High | TC-014 | Pass | — | — | Verified |
| URS-015 | Confirmation Notification | Low | TC-015 | Fail | BUG-006 | Pass | Verified |

---

# 3. Traceability Summary

| Metric | Value |
|---------|------:|
| Total Requirements | 15 |
| Requirements Verified | 15 |
| Test Cases Executed | 15 |
| Defects Identified | 6 |
| Defects Closed | 6 |
| Requirements Without Test Coverage | 0 |
| Requirements Successfully Verified | 100% |

---

# 4. Conclusion

All user requirements defined in the User Requirements Specification (URS) were successfully traced to one or more Operational Qualification (OQ) test cases. Requirements associated with identified defects were revalidated following corrective actions and confirmed through successful retesting. At the conclusion of validation, all requirements achieved a final verification status of **Verified**.

---

# Revision History

| Version | Date | Description | Author |
|---------|------|-------------|--------|
| 1.0 | April 2026 | Initial release | Fayo Ahmed |