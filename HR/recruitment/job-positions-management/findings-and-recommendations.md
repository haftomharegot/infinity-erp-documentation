# Job Position Management - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Job Position Management Access and Organization

The actual Job Position Management workflow is currently accessible through:

**Employees → Configuration → Recruitment → Job Positions**

This area provides the job position records, including list view, existing-record details, and a form for creating new positions.

Under the Recruitment module, the Configuration section also contains a Job Positions parent menu. However, this menu does not provide an independent Job Position Management workflow. Its only child is Employment Types.

The Employment Types workflow is accessible through both menu areas and provides the same records and functionality.

### 1.2 Job Position List

The Job Positions list provides access to existing position records and supports searching, filtering, and viewing records.

The list also provides actions for accessing and managing job position records.

### 1.3 Job Position Information

The job position form contains a position name and description, together with a publication status indicated by the Not Published or Published option.

The form organizes additional information into three tabs:

**Recruitment**

This tab contains the recruitment and position configuration fields:

- Department
- Job Location
- Industry
- Email Alias and associated domain
- Employment Type
- Expected Skills
- Company
- Mission Dates
- Target
- Recruiter
- Interviewers
- Interview Form

Some fields are marked as required in the form.

**Job Summary**

This tab contains the summary or description presented for the job position.

**Application Info**

This tab contains Process Details, where information about the recruitment and application process is provided.

### 1.4 Position-Related Actions

The existing position detail view provides access to related functions, including:

- Job Applications
- Trackers
- Go to Website

These actions connect job position records with recruitment activities and the public-facing vacancy page.

### 1.5 Employment Types

Employment Types maintains the employment categories available for organizational use.

Its records include:

- Name
- Country
- Code
- Description
- Status

The workflow supports viewing existing records and creating new employment types.

The same Employment Types records are accessible through both the Recruitment and Employee configuration areas. Employment Type is also available as a field in the Job Position form.

The relationship between employment types, job positions, and employee records should be considered when reviewing the wider Employee Management workflow.

## 2. Recommendations

### 2.1 Establish Job Position Management Under Recruitment

Move the actual Job Position Management workflow from Employee Configuration to Recruitment Configuration.

Provide a complete Job Positions list, detail view, and creation form under Recruitment. Remove the separate Job Positions management entry from Employee Configuration to avoid duplicate access points and unclear ownership.

Employee records should reference the shared job position records managed under Recruitment.

### 2.2 Organize Employment Types as Shared Configuration

Maintain one Employment Types configuration workflow and make it accessible wherever required.

Avoid maintaining separate employment type records for Recruitment and Employee Management. Both functions should use the same records.

### 2.3 Improve Job Position Information Structure

Organize job position fields according to their purpose:

- **Position Details:** Position name, description, department, location, industry, company, and employment type.
- **Recruitment Requirements:** Expected skills, recruitment target, and required qualifications.
- **Recruitment Coordination:** Recruiter, interviewers, interview form, email alias, and recruitment schedule.
- **Applicant Information:** Job summary and application process details.

Keep related information together and avoid requiring users to enter the same information in multiple places.

### 2.4 Improve Position Publication Management

Make the publication status clear and provide a straightforward way to publish, unpublish, and manage vacancies.

Ensure that only complete and approved job positions can be published. The public job page should display the relevant position description, requirements, and application information.

### 2.5 Connect Job Positions with Recruitment Applications

Ensure that each published position is directly connected to its applications, recruitment activities, and interview process.

Provide a clear view of the applicants associated with each position and their progress through the recruitment stages.

### 2.6 Connect Job Positions with Employee Records

Use the same job position records when registering and managing employees.

This avoids creating duplicate position information and ensures that the position used during recruitment can be consistently associated with the employee after hiring.
