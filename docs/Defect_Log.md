# Defect Log

**Project:** Healthcare Appointment Management System (HAMS)  
**Document ID:** DL-HAMS-001  
**Version:** 1.0  
**Prepared By:** Fayo Ahmed  
**Date:** April 2026  
**Status:** Approved

---

# 1. Purpose

This document records software defects identified during Operational Qualification (OQ) testing of the Healthcare Appointment Management System. Each defect is linked to the originating requirement and test case, documented through resolution, and verified by re-executing the associated validation test.

---

# 2. Defect Summary

| Metric | Value |
|---------|------:|
| Total Defects Identified | 6 |
| Critical | 0 |
| High | 1 |
| Medium | 3 |
| Low | 2 |
| Closed | 6 |
| Open | 0 |
| Reopened | 0 |
| Resolution Rate | 100% |

---

# 3. Defect Details

| Defect ID | Requirement | Test Case | Severity | Priority | Description | Assigned To | Resolution | Verification | Status |
|-----------|-------------|-----------|----------|----------|-------------|-------------|------------|--------------|--------|
| BUG-001 | URS-002 | TC-002 | High | High | Invalid login displayed a generic system error instead of an authentication message. | Development | Updated authentication exception handling to display the correct validation message. | TC-002 re-executed (Pass) | Closed |
| BUG-002 | URS-004 | TC-004 | Medium | High | Appointment slot could be selected after another user had already reserved it. | Development | Added server-side availability validation before saving appointments. | TC-004 re-executed (Pass) | Closed |
| BUG-003 | URS-007 | TC-007 | Low | Medium | Appointment confirmation displayed an incorrect date format. | Development | Updated date formatting to match application standards. | TC-007 re-executed (Pass) | Closed |
| BUG-004 | URS-009 | TC-009 | Medium | High | Appointment submission allowed a blank "Reason for Visit" field. | Development | Added validation for mandatory appointment fields. | TC-009 re-executed (Pass) | Closed |
| BUG-005 | URS-011 | TC-011 | Medium | Medium | User session remained active after the configured inactivity timeout. | Development | Corrected session timeout configuration and verified automatic logout. | TC-011 re-executed (Pass) | Closed |
| BUG-006 | URS-015 | TC-015 | Low | Low | Duplicate confirmation notifications were generated after appointment cancellation. | Development | Removed duplicate notification trigger during cancellation workflow. | TC-015 re-executed (Pass) | Closed |

---

# 4. Defect Workflow

Each defect followed the standard software defect lifecycle:

1. Defect identified during Operational Qualification testing.
2. Defect documented and assigned severity and priority.
3. Defect reviewed and assigned for correction.
4. Corrective action implemented.
5. Original test case re-executed.
6. Regression testing completed where applicable.
7. Defect closed after successful verification.

---

# 5. Defect Metrics

### Defects by Severity

| Severity | Count |
|----------|------:|
| High | 1 |
| Medium | 3 |
| Low | 2 |

### Defects by Status

| Status | Count |
|--------|------:|
| Closed | 6 |
| Open | 0 |
| Reopened | 0 |

---

# 6. Regression Testing

Following implementation of corrective actions, the affected Operational Qualification test cases were re-executed. Regression testing confirmed that:

- The reported defects were successfully resolved.
- Existing functionality continued to operate as expected.
- No regression defects were introduced.

---

# 7. Conclusion

Six defects were identified during validation testing and tracked through investigation, correction, verification, and closure. All corrective actions were confirmed by re-executing the associated Operational Qualification test cases. No open defects remained at the completion of validation testing.

---

# Revision History

| Version | Date | Description | Author |
|---------|------|-------------|--------|
| 1.0 | April 2026 | Initial release | Fayo Ahmed |