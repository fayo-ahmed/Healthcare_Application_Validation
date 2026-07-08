# Installation Qualification (IQ)

**Project:** Healthcare Appointment Management System (HAMS)  
**Document ID:** IQ-HAMS-001  
**Version:** 1.0  
**Prepared By:** Fayo Ahmed  
**Date:** April 2026

---

# 1. Purpose

The purpose of the Installation Qualification (IQ) is to verify that the Healthcare Appointment Management System has been installed correctly and that the required environment is properly configured before validation testing begins.

---

# 2. Test Environment

| Component | Configuration |
|-----------|---------------|
| Operating System | Windows 11 |
| Browser | Google Chrome (Latest) |
| Browser | Microsoft Edge (Latest) |
| Application | Healthcare Appointment Management System |
| Database | SQL Database |
| Network | Internal Test Environment |

---

# 3. Prerequisites

Before testing begins, verify that:

- The application has been successfully deployed.
- The database is connected.
- User accounts have been created.
- Test data has been loaded.
- Network connectivity is available.
- Supported web browsers are installed.

---

# 4. Installation Verification

| Test ID | Verification Step | Expected Result | Status |
|----------|-------------------|-----------------|--------|
| IQ-001 | Launch application | Login page loads successfully | Pass |
| IQ-002 | Verify database connection | Application connects without errors | Pass |
| IQ-003 | Verify test user account | User can authenticate successfully | Pass |
| IQ-004 | Verify supported browsers | Application loads correctly in Chrome and Edge | Pass |
| IQ-005 | Verify network connectivity | Application communicates with the database successfully | Pass |

---

# 5. Acceptance Criteria

Installation Qualification is considered successful when:

- The application launches successfully.
- Required software components are installed.
- Database connectivity is verified.
- Test users can authenticate.
- No installation-related defects are identified.

---

# 6. Conclusion

The Healthcare Appointment Management System was successfully installed in the validation environment. All installation verification activities passed, confirming that the system is ready for Operational Qualification (OQ) testing.

---

# Revision History

| Version | Date | Description | Author |
|----------|------|-------------|--------|
| 1.0 | April 2026 | Initial release | Fayo Ahmed |