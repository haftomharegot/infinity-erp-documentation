# Purchase Orders - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Purchase Workspaces

The Purchase module provides separate menu entries for:

- **Requests for Quotation:** Provides access to purchasing records through the quotation workspace.
- **Purchase Orders:** Provides access to confirmed purchase orders.
- **Vendors:** Provides access to vendor records.

Requests for Quotation and Purchase Orders use the same underlying record structure and form layout. They appear to provide different views of the purchasing process rather than independent document types.

### 1.2 Purchase Record Creation

Both the Requests for Quotation and Purchase Orders workspaces provide the same New form.

The form is organized into the following sections:

- **Vendor & Delivery:** Vendor, vendor reference, and currency.
- **Order Details:** Order deadline, expected arrival, and delivery destination.
- **Order Summary:** Untaxed amount, taxes, total, approved baseline, procurement savings, and savings percentage.
- **Products:** Product, quantity, unit of measure, packaging quantity, packaging, unit price, approved baseline, taxes, and amount.
- **Other Information:** An additional information tab is available.

The product section supports adding products, sections, and notes, as well as selecting products through the catalog.

### 1.3 Purchase Record Status and Actions

The purchase record displays a process indicator with the following stages:

- RFQ
- RFQ Sent
- Purchase Order

The New form provides actions including:

- **Save:** Saves the newly entered purchasing record.
- **Confirm Order:** Confirms the order.
- **Send by Email:** Provides an option to communicate the request to the vendor.
- **Print RFQ:** Prints the request for quotation.
- **Cancel:** Cancels the record.

On existing records, additional actions include Create Bill, Print GRV, and Lock.

In the observed tests, both saving a new record and using Confirm Order resulted in the record moving directly to the Purchase Order status.

The RFQ Sent transition is to confirm if a request is sent or not to vendors.

### 1.4 Purchase Order Information and Tracking

The existing purchase record displays the following main sections:

- **Vendor & Delivery:** Vendor, vendor reference, and currency.
- **Order Details:** Confirmation date, expected arrival, delivery destination, and arrival information.
- **Order Summary:** Untaxed amount, taxes, total, approved baseline, procurement savings, and savings percentage.
- **Products:** Ordered quantities, received quantities, billed quantities, units of measure, packaging details, prices, taxes, and line amounts.

The purchase order list also provides information such as vendor, company, buyer, confirmation date, untaxed amount, total, receipt status, billing status, and expected arrival.

The receipt and billing statuses provide separate information about the fulfillment and financial processing of an order.

### 1.5 Related Records

The existing purchase record displays links or indicators for related Vendor Bills and Receipts. These provide access to records associated with the purchasing transaction.

The available actions also include Create Bill and Print GRV.

## 2. Recommendations

### 2.1 Separate RFQ Creation from Purchase Order Confirmation

Allow users to save a new record as an RFQ without immediately converting it into a Purchase Order.

Provide distinct actions for saving a draft, sending the RFQ, and confirming the purchase order. This will make the purchasing stages clear and prevent an unconfirmed request from being treated as an approved order.

### 2.2 Clarify the RFQ Sending Process

Make the RFQ Sent status dependent on successful communication with the vendor. Require the relevant vendor contact information when sending, rather than making it necessary just to create or save an RFQ.

Provide clear feedback when an RFQ is successfully sent or when sending fails.

### 2.3 Improve Purchase Order Status Visibility

Clearly distinguish between quotation, confirmation, receipt, and billing stages. Display the current purchasing status and the outstanding actions required at each stage.

Keep receipt and billing statuses separate because they represent different aspects of order fulfillment.

### 2.4 Improve Purchase Form Organization

Keep the vendor, delivery, order details, and product information easy to locate. Make calculated amounts and status information clearly identifiable, and avoid displaying fields that are not relevant to the current stage of the purchasing process.

### 2.5 Strengthen Purchasing Traceability

Maintain clear links between the purchase order, its related receipts, and vendor bills. Track changes to ordered, received, and billed quantities so users can identify outstanding deliveries and billing activities.
