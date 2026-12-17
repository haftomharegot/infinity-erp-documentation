# Application Management - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Application Workspaces

The Applications area provides two main workspaces:

**By Job Positions**

This workspace presents job positions in list and card views. It allows users to access position records and view recruitment-related information, including:

- Job position name.
- Company.
- Application count and recruitment information.
- Publication status.
- Access to the public job page.
- New Applications action.

The card view also provides access to applications associated with each position.

The New action opens a quick-create form for a job position, containing Job Position and Application Email fields. This is a position creation action rather than the creation of an application.

**All Applications**

This workspace provides centralized access to application records. It supports different presentation views, including list and kanban views, as well as search, filtering, grouping, and other list-management options.

The workspace also displays an application overview with summary information about people and applications.

These two workspaces provide different ways to access and manage recruitment applications: one through job positions and the other through the overall application list.

### 1.2 Application Records

An existing application record contains the following main information:

**Candidate and Application Information**

- Candidate name.
- Email and phone.
- LinkedIn profile.
- Job Position.
- Recruiter.
- Interviewers.
- Tags.

**Notes, Details, and Skills**

The record provides three tabs:

- **Notes:** Provides an area for recording internal notes.
- **Details:** Contains additional applicant, job, salary package, and sourcing information.
- **Skills:** Provides a separate area for recording candidate skills.

The Details tab contains:

- **Applicant:** Degree and availability.
- **Job:** Department and company.
- **Salary Package:** Expected salary, proposed salary, and other benefits.
- **Sourcing:** Source and medium.

The application record also provides a communication and activity panel with options such as Send Message, Log Note, and Activities.

### 1.3 Application Stages

The application record displays recruitment stages, including:

1. New
2. Initial Qualification
3. First Interview
4. Second Interview
5. Contract Proposal

These stages provide a visual indication of the application's progress through the recruitment process.

### 1.4 Application Refusal

The existing application record provides a Refuse action.

Clicking it opens a refusal dialog with predefined reasons, including:

- Refused by applicant: salary.
- Refused by applicant: job.
- Does not fit the job requirements.
- Job already fulfilled.
- Duplicate.
- Spam.

The dialog provides Refuse and Cancel actions.

### 1.5 New Application Form

The New Application form contains the same general information structure as the existing application record.

It provides:

- Candidate information and contact details.
- Job position and recruiter.
- Interviewers and tags.
- Notes, Details, and Skills tabs.
- Salary and sourcing information.
- Save and Cancel actions.

The form also provides access to the recruitment stages and the communication and activity panel.

## 2. Recommendations

### 2.1 Establish a Clear Application Management Workspace

Keep By Job Positions and All Applications as complementary views of the same application management process.

Make the distinction clear:

- By Job Positions should focus on vacancies and their associated applications.
- All Applications should provide the centralized workspace for reviewing and managing individual applications.

Avoid creating separate application records when accessing applications through different workspaces.

Keep full job position creation and configuration within Job Position Management. The By Job Positions workspace may provide a shortcut to create a position, but it should not introduce a separate or incomplete position management process.

### 2.2 Separate Candidate Profiles from Application Records

Maintain Candidate Management and Application Management as distinct but connected workflows.

A candidate should have one reusable profile containing general personal, contact, education, experience, and skills information. Each application should represent that candidate's application for a particular job position.

Allow one candidate to have multiple applications without requiring duplicate candidate profiles.

Application-specific information, such as the applied position, recruiter, interviewers, recruitment stage, salary expectations, and evaluation results, should remain within the relevant application.

### 2.3 Improve Application Information Organization

Organize the application form into clearly defined sections:

- **Candidate:** Candidate profile and contact information.
- **Application:** Job position, application date, recruiter, source, and medium.
- **Qualifications:** Education, experience, and skills.
- **Recruitment:** Interviewers, recruitment stages, evaluation, and decisions.
- **Compensation:** Salary expectations and proposed package.
- **Communication:** Notes, messages, attachments, and activity history.

Avoid displaying the same candidate information repeatedly in different sections.

### 2.4 Improve Recruitment Stage Management

Make recruitment stages configurable so organizations can define stages that match their actual hiring process.

Each stage should have a clear purpose and appropriate actions. The system should maintain the history of stage changes, including the responsible user and date.

Provide clear options for moving applications forward, returning them for further review, or closing them with a recorded decision.

### 2.5 Strengthen Application Evaluation and Decision-Making

Provide a structured evaluation process for reviewing candidate qualifications and interview results.

Allow authorized recruiters and interviewers to record their assessments against defined job requirements.&#x20;

Moving between the **new, Initial Qualification, First Interview, Second Interview and contract Proposal** needs to have specific action and **role based approval**.

Keep evaluation records and recruitment decisions linked to the relevant application.

### 2.6 Improve Refusal and Closure Management

Maintain clear refusal reasons and allow organizations to configure additional reasons according to their recruitment policies.

Require an appropriate reason when an application is refused and retain the decision in its history.

Distinguish between rejected applications, applications withdrawn by candidates, and positions that have already been filled. These represent different outcomes and should not be treated as interchangeable.

### 2.7 Improve Application Tracking and Reporting

Provide useful recruitment indicators, including:

- Applications received per job position.
- Applications by recruitment stage.
- Candidates awaiting review or interview.
- Successful and unsuccessful applications.
- Recruitment progress and time spent at each stage.

Allow users to filter and analyze these indicators by job position, department, recruiter, company, and period.
