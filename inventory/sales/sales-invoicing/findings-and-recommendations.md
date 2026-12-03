# Sales Invoicing - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Order Invoicing Workspace

The Orders to Invoice workspace displays sales orders with information including:

- Order number and dates.
- Customer and salesperson.
- Sales team and company.
- Untaxed amount, taxes, and total.
- Warehouse.
- Sales order status, delivery status, and invoice status.
- Customer reference and expiration date.

The workspace provides different views and search/filter options for accessing sales orders.

### 1.2 Sales Order Details

Opening a sales order provides customer and address information, quotation details, order summary, and order lines.

The order details include:

- Customer, invoice address, and delivery address.
- Order date, payment terms, salesperson, and company.
- Untaxed amount, taxes, and total.
- Product, ordered quantity, delivered quantity, invoiced quantity, unit of measure, packaging information, unit price, taxes, discount, and line amount.

Available actions include:

- **Create Invoice**
- **Send Pro-Forma Invoice**
- **Send by Email**
- **Unlock**
- **Preview**

### 1.3 Invoice Creation

Selecting Create Invoice opens a dialog with three invoice options:

- Regular Invoice.
- Down Payment (percentage).
- Down Payment (fixed amount).

The dialog also includes a Bill Due Date and provides Create Draft and Cancel actions.

Selecting Create Draft generates a customer invoice in Draft status.

### 1.4 Customer Invoice

The draft invoice contains the following information:

- **Invoice Details:** Customer and delivery address.
- **Payment & Reference:** Invoice date, payment terms, and journal.
- **Invoice Totals:** Untaxed amount, taxes, and total.
- **Invoice Lines:** Product, account, analytic information, quantity, and unit of measure.
- **Journal Items, Other Info, and Finance Integration:** Additional invoice and financial information.

The draft invoice provides Confirm and Cancel actions. The invoice also displays Draft and Posted status indicators.

### 1.5 Invoice Status and Sales Order Relationship

The observed invoice actions and status changes include:

- Confirming a draft invoice attempts to post it.
- Cancelling an invoice changes its status to Cancelled.
- A cancelled invoice remains accessible, and the related sales order becomes visible again in Orders to Invoice.
- Reset to Draft returns a cancelled invoice to Draft status and restores the Confirm and Cancel actions.
- After Reset to Draft, the related sales order disappears from Orders to Invoice.

The relationship between invoice status and sales order eligibility is therefore reflected in the Orders to Invoice workspace.

### 1.6 Orders to Upsell

The Orders to Upsell workspace identifies sales orders where delivered quantities exceed initially ordered quantities and the invoicing policy is based on ordered quantities.

This supports identifying additional quantities or service consumption that may require further invoicing.

The workspace provides the same general sales order list structure as Orders to Invoice. However, no qualifying records were available during the investigation, so the processing of an actual upsell order was not verified.

## 2. Recommendations

### 2.1 Improve Invoice Eligibility Visibility

Clearly indicate why a sales order is eligible or ineligible for invoicing. Display its invoiced quantities, remaining quantities, and related invoice status in a way that helps users understand the next action.

### 2.2 Improve Invoice Creation and Review

Keep regular and down-payment invoice options, but provide clear explanations of each option and its effect on the invoice. Allow users to review the generated draft before posting.

### 2.3 Improve Invoice Status Management

Make the effects of Confirm, Cancel, and Reset to Draft clear to users. Clearly display the current invoice status and explain how each status affects the related sales order's eligibility for invoicing.

### 2.4 Strengthen Invoice and Order Traceability

Provide direct access between a sales order and all its related invoices. Clearly distinguish draft, posted, and cancelled invoices so users can identify the billing history of an order.

### 2.5 Improve Upsell Visibility

Display the original ordered quantity, delivered quantity, and additional quantity requiring invoicing. Provide a clear way to review and invoice eligible additional quantities without confusing them with the original order.

### 2.6 Control Invoice Posting

Restrict invoice confirmation and posting to authorized users. Maintain a clear history of invoice creation, confirmation, cancellation, and draft restoration, including the responsible user and date.
