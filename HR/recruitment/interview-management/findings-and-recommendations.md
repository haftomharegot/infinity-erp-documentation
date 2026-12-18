# Interview Management - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Interview List and Overview

The current Interviews menu provides a list of records with the following visible information:

- Survey Title.
- Responsible.
- Average Duration.
- Registered participants.
- Attempts.
- Success.
- Success Rate (%).
- Average Score (%).

The interface supports different presentation views, searching, filtering, grouping, and record management.

The list also provides access to survey records and their results.

### 1.2 Survey Record Details

Opening an existing record displays a survey configuration form.

The record contains the following sections:

- **Survey Title and Description:** Provides the survey name and introductory description.
- **Responsible:** Identifies the user responsible for the survey.
- **Restricted To:** Provides options for limiting access to selected users or groups.
- **Questions:** Provides a section for creating and organizing survey questions.
- **Options:** Contains questionnaire presentation and participant-access settings.
- **Description:** Provides an area for entering survey instructions or introductory information.
- **End Message:** Provides a message displayed after survey completion.

The record also provides Test and See Results actions.

### 1.3 Questionnaire Configuration

The Questions section provides a question table with Title and Question Type columns.

It also provides options to add questions and organize them into sections.

The Options section contains settings for question presentation and participant access, including pagination, question selection, navigation, access mode, and login requirements.

### 1.4 New Record Creation

The New form provides the same general survey configuration structure as the existing record.

Users can enter a survey title, assign a responsible user, configure access restrictions, add questions, define questionnaire options, and provide descriptions and completion messages.

The form provides Save and Cancel actions.

### 1.5 Findings on the Current Implementation

Although the menu is named Interviews and appears under Recruitment Configuration, its actual functionality is primarily survey and questionnaire management.

The available fields, actions, and reporting indicators relate to surveys, participants, questionnaire attempts, completion, and scores rather than interview scheduling, interviewer assignment, or candidate evaluation.

Therefore, the current implementation does not provide a complete Interview Management workflow.

## 2. Recommendations

### 2.1 Separate Interview Management from Survey Management

The existing Interviews feature should not be treated as the organization's complete interview management solution.

Its current functionality is more appropriate for a general Survey and Questionnaire Management feature.

If the organization requires surveys for employee feedback, satisfaction assessments, or other purposes, retain this functionality as a separate feature with an appropriate name.

It may be positioned as a shared survey management capability rather than being presented as the main interview management workflow.

### 2.2 Establish an Independent Interview Management Workflow

Introduce a dedicated Interview Management workflow directly under the main Recruitment module, outside Configuration.

This should provide a centralized workspace for creating, scheduling, assigning, conducting, and evaluating interviews.

The workflow should support both individual interview records and an overall interview schedule.

### 2.3 Link Interviews Directly to Applications and Candidates

Every recruitment interview should be associated with a specific job application and candidate.

The interview record should automatically provide access to relevant information, including:

- Candidate profile.
- Applied job position.
- Department.
- Assigned recruiter.
- Application stage.
- Relevant candidate qualifications and documents.

This avoids repeatedly entering information that already exists in Candidate and Application Management.

### 2.4 Introduce Structured Interview Scheduling

Provide a dedicated interview form with the following information:

- Candidate and application.
- Job position.
- Interview type or stage.
- Interview date and time.
- Interview duration.
- Interview location or meeting method.
- Assigned interviewer or interview panel.
- Interview instructions and notes.

Support in-person, telephone, and online interviews.

Allow interviews to be rescheduled or cancelled while retaining their history.

### 2.5 Introduce Structured Interview Evaluation

Provide interview evaluation forms based on the requirements of the relevant job position.

Evaluation criteria may include:

- Technical knowledge.
- Relevant experience.
- Problem-solving ability.
- Communication skills.
- Role-specific competencies.
- Overall suitability.

Allow interviewers to submit individual assessments and feedback.

Where multiple interviewers participate, maintain their assessments separately and provide a consolidated evaluation for the recruitment team.

### 2.6 Establish an Interview Decision Process

After an interview, authorized users should record its outcome.

Possible outcomes include:

- Passed.
- Failed.
- Requires another interview.
- Pending further evaluation.
- Cancelled.
- Candidate did not attend.

The system should support moving successful candidates to the next recruitment stage while retaining the interview results and decision history.

### 2.7 Provide Interview Calendar and Monitoring

Provide a centralized interview calendar showing upcoming, completed, rescheduled, and cancelled interviews.

Allow filtering by candidate, job position, interviewer, department, and date.

Provide reminders and notifications to candidates, interviewers, and responsible recruiters to reduce missed interviews and scheduling conflicts.

### 2.8 Maintain Interview History and Reporting

Maintain a complete history of interview activities, including scheduling changes, assigned interviewers, submitted evaluations, and final decisions.

Provide reports on:

- Interviews scheduled and completed.
- Upcoming and overdue interviews.
- Candidate interview outcomes.
- Interviewer participation.
- Average time between interview stages.
- Candidate success rates across interview stages.

These reports should help recruitment teams monitor interview activities and identify delays in the hiring process.
