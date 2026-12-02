# Sales Quotation and Order Management - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Quotation and Order Workspaces

The Sales module provides separate menu entries for Quotations and Orders.

Both workspaces provide different ways to access sales records, including list and card views. The list views display information such as the document number, order date, delivery date, customer, salesperson, sales team, company, untaxed amount, taxes, total, warehouse, status, delivery status, invoice status, customer reference, and expiration date.

The workspaces also provide search, filtering, grouping, and saved-search options. Available filters include My Quotations, Quotations, Sales Orders, My Orders, To Invoice, and To Upsell.

Quotations and Orders use the same underlying sales records and share the same detail and creation form structure. Their main distinction is the stage of the sales process they represent.

### 1.2 Quotation and Order Creation

The creation form is organized into the following sections and tabs:

**Customer & Addresses**

- Customer
- Invoice Address
- Delivery Address
- Quotation Template

**Quotation Details**

- Expiration
- Payment Terms
- Salesperson
- Company

**Order Lines**

The Order Lines tab allows users to add products, sections, and notes. Product lines contain information such as:

- Product
- Quantity
- Unit of Measure
- Packaging Quantity
- Packaging
- Unit Price
- Taxes
- Discount Percentage
- Amount

The form also provides an order summary showing the untaxed amount, taxes, and total.

**Optional Products**

The Optional Products tab allows additional products to be associated with the quotation or order. Its line information includes Product, Description, Quantity, Unit of Measure, Unit Price, and Discount Percentage.

**Other Information**

This tab contains additional information organized into the following sections:

- **Sales:** Salesperson, Sales Team, Company, Online Signature, Online Payment, Customer Reference, and Tags.
- **Invoicing:** Fiscal Position.
- **Delivery:** Warehouse, Incoterm, Incoterm Location, Shipping Policy, and Delivery Date.
- **Tracking:** Source Document, Campaign, Medium, and Source.

The form provides Save and Cancel actions during creation.

### 1.3 Quotation and Order Lifecycle

The system uses the following stages to represent the sales document lifecycle:

- **Quotation:** The sales offer is being prepared.
- **Quotation Sent:** The quotation has been sent to the customer.
- **Sales Order:** The quotation has been confirmed and converted into a sales order.

The creation form provides actions such as Send by Email, Send PRO-FORMA Invoice, Confirm, and Preview.

For an existing quotation, the available actions include Send by Email, Unlock, and Preview. After confirmation, the record becomes a Sales Order and is displayed as a locked document.

The quotation and sales order detail views share the same main layout and display customer and address information, quotation details, order lines, and an order summary.

### 1.4 Quotation Communication and Customer Preview

The system provides communication options for sending quotations and pro-forma invoices by email.

Both actions open a similar communication interface where the recipient information and message template can be reviewed before sending.

The Preview action displays the quotation in a customer portal format. The preview includes:

- Quotation number and total amount.
- Quotation date and expiration date.
- Customer contact information.
- Invoicing and shipping addresses.
- Products, quantities, unit prices, taxes, and amounts.
- Untaxed amount, taxes, and total.
- Payment terms.
- Communication history.

### 1.5 Quotation Templates

The system provides a Quotation Templates configuration area for creating reusable quotation templates.

The template form contains:

- Quotation Template name.
- Quotation Validity.
- Confirmation Mail.
- Company.
- Invoicing Journal.
- Online Signature.
- Online Payment.
- Lines.
- Optional Products.
- Terms & Conditions.
- Quote Builder.

When creating a quotation, available templates appear in the Quotation Template field. Selecting a template automatically populates the quotation with the information configured in that template.

### 1.6 Headers, Footers, and Tags

**Headers/Footers**

The Headers/Footers configuration area provides New and Upload actions for managing document headers and footers.

The creation form contains:

- Document Type.
- Header or footer .
- File Content (base64), to upload.
- Attached To.
- Company.

**Tags**

The Tags configuration area allows users to create and manage tags. The creation form contains Tag Name and Color.

Tags can be used to classify and organize sales records.

### 1.7 Delivery and Invoice Integration

Confirmed sales orders provide access to related delivery and invoice records.

**Delivery**

The delivery action opens a related stock transfer record. The transfer includes delivery address, operation type, source location, scheduled date, deadline, product availability, source document, status, and priority.

The delivery record also provides actions such as Check Availability, Validate, Sign, Print, Return, and Cancel.

The source document links the delivery record to its originating sales order.

**Invoice**

The invoice action opens a draft customer invoice associated with the sales order.

The invoice contains customer and delivery information, invoice date, payment terms, journal, invoice totals, and invoice lines. It also provides Journal Items, Other Info, and Finance Integration tabs.

The invoice is therefore generated from the sales order, while its further processing is handled through the invoicing process.

## 2. Recommendations

### 2.1 Simplify Quotation and Order Workspaces

Keep the separate Quotation and Order workspaces because they serve different stages of the sales process. However, maintain consistent layouts and clearly distinguish records according to their status.

Ensure that quotations move out of the quotation workspace when confirmed and become accessible through the order workspace without creating duplicate sales records.

### 2.2 Improve Quotation Form Organization

Organize the quotation form around the information users need to complete a sales offer.

Keep customer and address information, quotation details, order lines, and totals easily accessible. Place less frequently used information, such as tracking and additional delivery details, under Other Info.

Clearly distinguish mandatory fields from optional fields and automatically populate information that can be derived from the selected customer, product, company, or quotation template.

### 2.3 Strengthen Quotation Lifecycle Controls

Make the quotation lifecycle clear and ensure that actions are available according to the document's current stage.

Provide clear feedback when a quotation is sent, confirmed, unlocked, or cancelled. Maintain the history of important changes and prevent unauthorized modifications to confirmed sales orders.

### 2.4 Improve Quotation Template Management

Make quotation templates reusable and easy to maintain. Allow users to configure standard products, optional products, terms and conditions, validity periods, and communication settings within each template.

Ensure that selecting a template consistently populates the intended quotation information while allowing authorized users to adjust the quotation when necessary.

### 2.5 Improve Document Presentation and Communication

Provide a consistent quotation format across the preview, downloaded document, and email communication.

Allow users to configure document headers, footers, and company information without requiring technical knowledge of file formats. Ensure that the customer-facing preview displays all relevant quotation information clearly.

### 2.6 Clarify Optional Products

Make the purpose of Optional Products clear to users and customers. Distinguish optional items from the main ordered products so that their quantities and prices are not mistakenly included in the confirmed order total unless the customer selects them.

### 2.7 Strengthen Delivery and Invoicing Integration

Maintain clear links between each sales order and its related delivery and invoice records.

Display delivery and invoicing progress directly on the sales order. Ensure that invoice creation uses the appropriate ordered or delivered quantities according to the organization's invoicing policy, and avoid creating duplicate invoices for the same order quantities.

### 2.8 Improve Sales Record Classification

Provide consistent use of tags, customer references, sales teams, and tracking information to support searching, filtering, and sales analysis.

Avoid requiring users to enter information that is already available elsewhere in the system. Make optional classification fields available when they provide meaningful value to sales operations.
