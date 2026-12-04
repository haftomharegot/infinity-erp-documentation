# Sales Teams - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Sales Team Access and Navigation

The system provides two menu entries named **Sales Teams**:

- **Sales → Orders → Sales Teams:** Opens a dashboard displaying sales team cards and related sales information.
- **Sales → Configuration → Sales Teams:** Opens the Sales Teams management interface, where teams can be created, viewed, and managed.

The two entries provide different functionality. The first focuses on team-related sales information and shortcuts, while the second provides team configuration and management.

### 1.2 Sales Team Dashboard

The dashboard displays individual cards for sales teams. Each card provides sales-related information, including:

- Sales Analysis access.
- Quotation count.
- Orders to Invoice count.
- Sales amount.
- Sales activity chart.
- An invoicing target link.

Clicking the **Click to define an invoicing target** link opens the corresponding Sales Team detail form, where the invoicing target can be configured.

Each card also provides a three-dot action menu containing shortcuts to other Sales functions:

- **View:** Sales Orders and Invoices.
- **New:** Sales and Invoices.
- **Reporting:** Sales and Invoices.
- **Configuration:** Access to configuration.

These actions navigate to their respective Sales functions rather than performing separate operations within the Sales Teams dashboard. The dashboard also provides color options for customizing team cards.

### 1.3 Sales Team List and Management

The configuration interface displays existing sales teams in a list with the following columns:

- Sales Team
- Team Leader
- Company

The list also provides search and filtering options, including filtering archived records and grouping by Company or Team Leader.

### 1.4 Sales Team Creation and Details

The Sales Team form contains the following information:

- **Sales Team:** Name of the team.
- **Team Leader:** User assigned to lead the team.
- **Company:** Company associated with the team.
- **Invoicing Target:** Monthly invoicing target.

The form also contains a **Members** tab for managing the salespeople assigned to the team.

### 1.5 Team Member Management

The Members tab provides an **Add** action that opens an **Add: Salespersons** selection window.

The selection window displays available salespeople with the following information:

- Name
- Login
- Language
- Latest Authentication
- Company

Users can select multiple salespeople and add them to the team. The selected members are displayed under the Members tab, where additional members can be added or existing members removed.

The selection window also provides a **New** action for creating or registering a new salesperson.

### 1.6 Sales Team Performance Information

The dashboard provides access to Sales Analysis and displays sales-related figures, including quotations, orders to invoice, and sales amounts.

The monthly invoicing target configured on the team is also presented as part of the dashboard's performance information.

## 2. Recommendations

### 2.1 Clarify Sales Team Navigation

Keep team management under Configuration and retain the dashboard for team-level sales monitoring. Make the purpose of each menu entry clear so users can distinguish between managing teams and viewing their sales performance.

### 2.2 Improve Dashboard Action Clarity

Keep the shortcuts to Sales Orders, Invoices, Sales Analysis, and other related functions, but make their navigation purpose clear. Users should be able to distinguish between actions that manage the team and links that open other Sales functions.

### 2.3 Improve Team Assignment and Accountability

Ensure that each team has a clearly assigned leader and that team membership is maintained accurately. Prevent duplicate member assignments within the same team and provide clear feedback when members are added or removed.

### 2.4 Improve Performance Monitoring

Clearly define how the monthly invoicing target is measured and how the dashboard calculates team performance. Display actual invoicing results alongside the target so managers can easily evaluate progress.
