# Asset Maintenance - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Maintenance Request Creation

The Asset Maintenance form provides fields for recording:

- **Title and Description:** Identify and describe the required work.
- **Asset:** Select the asset requiring maintenance.
- **Disposed Asset:** Used when the Repair maintenance type is selected.
- **Quantity:** Specify the quantity involved.
- **Maintenance Type:** Select Maintenance or Repair.
- **Request Date:** Record the request date.
- **Proposed Date:** Specify the proposed maintenance date.
- **Due Date:** Available after the request is confirmed.
- **Assigned Department and Assigned Employee:** Identify the responsible department and employee.
- **Expense Amount:** Record the maintenance expense.
- **After Maintenance:** Choose Add to Existing Asset or New Asset.
- **Tags, Company, and Remote Voucher No:** Additional record information.

The fields displayed for the asset depend on the selected maintenance type.

### 1.2 Maintenance and Repair Validation

The system applies different asset validation rules:

- **Maintenance:** Requires an active asset that has not been disposed of.
- **Repair:** Requires a disposed asset and no active asset.

The form therefore treats maintenance and repair as different asset-related processes.

### 1.3 Maintenance Workflow

The maintenance record follows these stages:

1. **Draft:** The record is being created.
2. **New:** The record moves to this stage after confirmation.
3. **Received:** The record moves here after acceptance.
4. **In Progress:** The record moves here after starting the work.
5. **Done:** The work is marked as completed.
6. **Fail:** The work is marked as unsuccessful.

The available actions change according to the current stage.

### 1.4 Maintenance Assignment

The form provides Assigned Department and Assigned Employee fields for identifying the department and employee responsible for the maintenance activity.

The employee selection is not restricted to the selected department. Employees from other departments can also appear in the selection list.

### 1.5 Maintenance Information and History

The maintenance record retains its information as it progresses through the workflow. The system also provides an activity history showing record creation and workflow actions.

## 2. Recommendations

### 2.1 Clarify Maintenance and Repair Logic

Make the distinction between maintenance and repair clear in both the form and the validation rules.

Maintenance should apply to active assets requiring servicing or preventive work. Repair should apply to assets requiring restoration after damage or malfunction.

Review the requirement that a repair must involve a disposed asset. If this is intended for recovering previously disposed assets, make that purpose explicit. Otherwise, allow repairs to be registered against active assets that require repair.

### 2.2 Improve Asset Result Handling

Clarify the purpose of the After Maintenance options:

- **Add to Existing Asset:** Retain the existing asset record when the work does not result in a separate asset.
- **New Asset:** Create a separate asset record when the maintenance process results in a replacement or distinct asset.

Provide short explanations for these options and ensure the selected option determines the appropriate asset-record handling.

### 2.3 Improve Employee Assignment

Filter the Assigned Employee field according to the selected Assigned Department. Only employees belonging to the selected department should be available for selection.

If the department changes, clear the previously selected employee only when that employee does not belong to the newly selected department. Do not remove the department selection when an employee is selected.

### 2.4 Clarify Workflow Stages

Use stage names that clearly communicate the maintenance process. In particular, consider replacing Received with Accepted or Ready for Maintenance to make its meaning clearer.

Provide clear status transitions and available actions at each stage so users understand what they should do next.

### 2.5 Improve Maintenance Completion Records

When a maintenance activity is completed or marked as failed, record the outcome, completion date, responsible employee, and actual expense where applicable.

Require a failure reason when a task is marked as failed. This will help maintain a useful history of maintenance outcomes and support future maintenance planning.
