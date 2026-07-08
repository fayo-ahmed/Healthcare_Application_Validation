# Operational Qualification (OQ)

**Project:** Healthcare Appointment Management System (HAMS)  
**Document ID:** OQ-HAMS-001  
**Version:** 1.0  
**Prepared By:** Fayo Ahmed  
**Date:** April 2026  
**Status:** Approved

---

# 1. Purpose

The purpose of Operational Qualification (OQ) is to verify that the Healthcare Appointment Management System performs according to the approved User Requirements Specification (URS). Functional testing was conducted to confirm that system features operate as intended under normal operating conditions.

---

# 2. Scope

Operational Qualification verifies the application's functional requirements, including:

- User authentication
- Appointment scheduling
- Appointment management
- Data validation
- User authorization
- Notification functionality

---

# 3. Test Execution Summary

| Metric | Result |
|---------|--------|
| Total Requirements | 15 |
| Total Test Cases Executed | 15 |
| Passed | 15 |
| Failed | 0 |
| Blocked | 0 |
| Overall Status | Pass |

---

# 4. Requirement Coverage

| Requirement | Description | Test Case | Status |
|-------------|-------------|-----------|--------|
| URS-001 | User Login | TC-001 | Pass |
| URS-002 | Invalid Login | TC-002 | Pass |
| URS-003 | Schedule Appointment | TC-003 | Pass |
| URS-004 | Prevent Double Booking | TC-004 | Pass |
| URS-005 | Cancel Appointment | TC-005 | Pass |
| URS-006 | Reschedule Appointment | TC-006 | Pass |
| URS-007 | Appointment Confirmation | TC-007 | Pass |
| URS-008 | Appointment History | TC-008 | Pass |
| URS-009 | Mandatory Fields | TC-009 | Pass |
| URS-010 | Prevent Past Dates | TC-010 | Pass |
| URS-011 | Session Timeout | TC-011 | Pass |
| URS-012 | Patient Access Control | TC-012 | Pass |
| URS-013 | Audit Timestamp | TC-013 | Pass |
| URS-014 | Administrator Access | TC-014 | Pass |
| URS-015 | Confirmation Notification | TC-015 | Pass |

---

# 5. Detailed Test Cases

## TC-001 — User Login

**Requirement:** URS-001

**Risk Level:** High

### Objective

Verify that a registered user can successfully log into the application using valid credentials.

### Preconditions

- Application is available
- Test user account exists
- User is on the Login page

### Test Data

| Field | Value |
|------|------|
| Email | patient@test.com |
| Password | Password123 |

### Test Steps

1. Open the application.
2. Enter a valid email address.
3. Enter a valid password.
4. Click **Login**.

### Expected Result

The user is successfully authenticated and redirected to the dashboard.

### Actual Result

The user successfully logged in and was redirected to the dashboard.

### Status

✅ Pass

---

## TC-002 — Invalid Login

**Requirement:** URS-002

**Risk Level:** High

### Objective

Verify that invalid credentials are rejected.

### Preconditions

- User is on Login page.

### Test Data

| Field | Value |
|------|------|
| Email | patient@test.com |
| Password | WrongPassword |

### Test Steps

1. Enter an invalid password.
2. Click Login.

### Expected Result

Access is denied and an error message is displayed.

### Actual Result

The application displayed an error message and prevented login.

### Status

✅ Pass

---

## TC-003 — Schedule Appointment

**Requirement:** URS-003

**Risk Level:** High

### Objective

Verify that a patient can successfully schedule an appointment.

### Preconditions

- User is logged in.
- Appointment slots are available.

### Test Steps

1. Navigate to Appointments.
2. Select a provider.
3. Select an available date.
4. Select an available time.
5. Click **Schedule Appointment**.

### Expected Result

The appointment is created successfully and a confirmation message is displayed.

### Actual Result

Appointment was created successfully and confirmation was displayed.

### Status

✅ Pass

---

## TC-004 — Prevent Double Booking

**Requirement:** URS-004

**Risk Level:** High

### Objective

Verify that an already reserved appointment slot cannot be booked by another patient.

### Preconditions

- Appointment slot already exists.

### Test Steps

1. Attempt to book an occupied appointment slot.
2. Submit the request.

### Expected Result

The application prevents scheduling and displays an appropriate message.

### Actual Result

The application rejected the request and displayed a scheduling conflict message.

### Status

✅ Pass

---

## TC-005 — Patient Access Control

**Requirement:** URS-012

**Risk Level:** High

### Objective

Verify that patients cannot access another patient's records.

### Preconditions

- Patient A and Patient B accounts exist.

### Test Steps

1. Log in as Patient A.
2. Attempt to access Patient B's appointment information using a direct URL.

### Expected Result

Access is denied.

### Actual Result

The application denied access and redirected the user to an authorization error page.

### Status

✅ Pass

---

# 6. Deviations

No deviations were identified during Operational Qualification.

---

# 7. Conclusion

Operational Qualification was successfully completed. All planned test cases passed, and the Healthcare Appointment Management System met the functional requirements defined in the User Requirements Specification (URS). The system is approved to proceed to Performance Qualification (PQ).

---

# Revision History

| Version | Date | Description | Author |
|---------|------|-------------|--------|
| 1.0 | April 2026 | Initial release | Fayo Ahmed |