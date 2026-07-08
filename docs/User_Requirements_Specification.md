# User Requirements Specification (URS)

**Project:** Healthcare Appointment Management System (HAMS)  
**Document ID:** URS-HAMS-001  
**Version:** 1.0  
**Prepared By:** Fayo Ahmed 
**Date:** April 2026  
**Status:** Approved

---

# 1. Purpose

The purpose of this document is to define the business and user requirements for the Healthcare Appointment Management System (HAMS). These requirements establish the expected functionality of the application and provide the foundation for validation activities, ensuring the system performs as intended.

---

# 2. Scope

The Healthcare Appointment Management System allows patients to securely manage healthcare appointments through a web-based application.

The application supports:

- User authentication
- Appointment scheduling
- Appointment rescheduling
- Appointment cancellation
- Appointment history
- Confirmation notifications
- Administrative appointment management

The requirements documented in this specification will be verified through software validation testing and traced to corresponding test cases.

---

# 3. Intended Users

The system is intended for:

- Patients
- Healthcare providers
- Clinic administrators

---

# 4. Functional Requirements

| Requirement ID | Requirement | Priority |
|---------------|-------------|----------|
| URS-001 | The system shall allow registered users to log in using a valid email address and password. | High |
| URS-002 | The system shall reject invalid login credentials and display an appropriate error message. | High |
| URS-003 | The system shall allow patients to schedule appointments by selecting an available provider, date, and time. | High |
| URS-004 | The system shall prevent double-booking of appointment time slots. | High |
| URS-005 | The system shall allow patients to cancel future appointments. | Medium |
| URS-006 | The system shall allow patients to reschedule existing appointments. | Medium |
| URS-007 | The system shall display an appointment confirmation after successful scheduling. | Medium |
| URS-008 | The system shall maintain appointment history for each patient. | Medium |
| URS-009 | The system shall require all mandatory fields before saving an appointment. | High |
| URS-010 | The system shall prevent appointments from being scheduled in the past. | High |
| URS-011 | The system shall automatically log users out after 15 minutes of inactivity. | Medium |
| URS-012 | The system shall restrict patients from accessing another patient's information. | High |
| URS-013 | The system shall record timestamps for appointment creation and modification. | Medium |
| URS-014 | Authorized administrators shall be able to view all scheduled appointments. | High |
| URS-015 | The system shall generate a confirmation notification after appointment creation or cancellation. | Low |

---

# 5. Non-Functional Requirements

| Requirement ID | Requirement |
|---------------|-------------|
| NFR-001 | The application shall load the dashboard within 3 seconds under normal operating conditions. |
| NFR-002 | The application shall support the latest versions of Google Chrome and Microsoft Edge. |
| NFR-003 | User passwords shall be stored securely using industry-standard encryption. |
| NFR-004 | The system shall maintain an audit trail of appointment-related activities. |
| NFR-005 | The application shall be available 99% of scheduled operating hours. |

---

# 6. Assumptions

- Users have valid login credentials.
- The application is connected to the clinic scheduling database.
- Internet connectivity is available.
- Authorized users have been assigned appropriate system permissions.

---

# 7. Acceptance Criteria

The application will be considered validated when:

- All High Priority requirements have been successfully verified.
- All planned validation test cases have been executed.
- Critical defects have been resolved.
- Every requirement is linked to one or more executed test cases through the Requirements Traceability Matrix (RTM).
- Validation documentation has been reviewed and approved.

---

# Revision History

| Version | Date | Description | Author |
|----------|------|-------------|--------|
| 1.0 | April 2026 | Initial release | Fayo Ahmed|