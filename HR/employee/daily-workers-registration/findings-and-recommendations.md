# Daily Worker Registration - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Daily Worker Workspace

The Daily Worker Registration workspace provides access to registered daily workers through a list view.

The workspace includes summary indicators, search and filtering options, and a table displaying registered workers and their information.

### 1.2 Worker Registration and Record Management

The system provides individual detail views for existing daily workers and a New form for registering additional workers.

The detail view and registration form follow almost the same general structure as the previously reviewed Employee and Permanent/Contract Employee Registration workflows.

This indicates that the system uses a similar approach to maintaining employee information across different employment categories.

## 2. Recommendations

### 2.1 Establish a Shared Employee Information Structure

Use a common employee information structure for permanent employees, contract employees, and daily workers.

Avoid maintaining separate copies of the same personal and organizational information across different registration workflows.

Each employee should have one central record, with the relevant employment category determining the additional information and processes applicable to that person.

### 2.2 Separate Employment Arrangements from Employee Records

Keep daily worker registration as a distinct employment-management workflow without unnecessarily duplicating the general employee registration functionality.

The workflow should focus on daily employment arrangements, including:

- Daily work assignments.
- Workday and attendance records.
- Daily wage information.
- Employment periods and assignment history.
- Related daily worker payment information.

These details should be connected to the central employee record.

### 2.3 Improve Integration with Attendance and Payroll

Connect daily worker records with attendance and payroll processes so that recorded working days and approved attendance information can support the calculation and processing of daily wages.

Avoid requiring users to enter the same worker and employment information repeatedly in different workflows.

### 2.4 Maintain Employment History

Preserve the history of daily worker engagements and assignments rather than treating each engagement as an entirely new employee registration.

This allows organizations to identify returning workers and maintain their employment history.
