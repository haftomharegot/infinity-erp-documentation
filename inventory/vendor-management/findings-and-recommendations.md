# Vendor Management - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Shared Contact Directory

The Vendors workspace displays records from a shared contact directory rather than only supplier records.

The directory includes:

- Individuals and companies.
- Organizational branches.
- Employees.
- Customers registered in the billing system.
- Other contacts registered through the Vendors workspace.

The list supports both card and table views. The table displays information such as Name, Activities, EDI Format, and Tags.

The workspace provides filters for Individuals, Companies, Customer Invoices, Vendor Bills, Employees, and Archived records. Users can also create custom filters and group records by Salesperson, Company, or Country.

Applying the Vendor Bills filter narrows the list to contacts associated with vendor purchasing and billing activities, helping distinguish vendor-related records from the broader contact directory.

### 1.2 Vendor Registration and General Information

The New Vendor form supports creating an individual or company contact.

The main information includes:

- **Contact Type:** Individual or Company.
- **Name:** Name of the individual or organization.
- **Address:** Street, Street 2, City, State, ZIP, and Country.
- **Identification:** Tax ID.
- **Contact Details:** Phone, Mobile, Email, and Website.
- **Tags:** Contact classification.
- **Profile Image:** An image can be associated with the contact.

The form also provides Save and Cancel actions.

### 1.3 Contacts and Additional Information

The vendor record provides the following tabs:

- **Contacts & Addresses:** Supports adding additional contact and address records.
- **Sales & Purchase:** Contains sales-related and purchasing-related settings.
- **Invoicing:** Contains banking, invoice communication, and accounting information.
- **Internal Notes:** Provides space for internal information.

### 1.4 Sales & Purchase Information

The Sales & Purchase tab contains separate settings for sales and purchasing activities.

**Sales**

- Salesperson.
- Payment Terms.
- Payment Method.
- Pricelist.

**Purchase**

- Buyer.
- Payment Terms.
- Payment Method.
- Supplier Currency.

**Fiscal Information**

- Fiscal Position.

**Miscellaneous**

- Company ID.
- Reference.
- Company.
- Website.
- Industry.

These fields are available on the contact record, although many existing records may be optional or have no values entered in this tab.

### 1.5 Invoicing Information

The Invoicing tab contains the following sections:

**Bank Accounts**

- Account Number.
- Bank.
- Send Money.
- Add a line for additional bank account information.

**Customer Invoices**

- Invoice sending.
- eInvoice format.
- XML format.
- Peppol ID.

**Accounting Entries**

- Account Receivable.
- Account Payable.

**Automation**

- Auto-post bills.
- An option displayed as asking after three validations without edits.

The accounting section allows receivable and payable accounts to be associated with the contact.

### 1.6 Related Activities and Records

The vendor record displays indicators and access points for related business activities, including:

- Meetings.
- Sales.
- Invoiced amounts.
- Purchases.
- On-time Rate.
- Lot/Serial Numbers.

These provide access to information associated with the contact across different business operations.

## 2. Recommendations

### 2.1 Separate Vendor Classification from General Contact Registration

Do not automatically display every customer, employee, branch, or other contact as a vendor.

Maintain the shared contact directory, but introduce a clear vendor classification or activation mechanism. Only contacts explicitly registered or enabled as vendors should appear in the Vendors workspace by default.

Provide clear filters for accessing other contact types when necessary.

### 2.2 Support Converting Existing Contacts into Vendors

Allow users to register an existing customer, employee, or other contact as a vendor without creating another contact record.

The system should:

- Allow users to search for and select an existing contact.
- Enable the vendor role on the selected contact.
- Preserve the existing contact information and other roles.
- Allow users to complete additional supplier-specific information.
- Display the contact as a vendor while retaining its existing customer, employee, or other classifications.

This avoids duplicate records while allowing an existing contact to participate in purchasing activities.

### 2.3 Improve Vendor List Organization

Make the Vendors workspace display only contacts classified as vendors by default.

Keep access to the wider contact directory available through search and filters, so users can select existing contacts when registering new vendors.

Clearly distinguish vendors from customers, employees, and other contact types.

### 2.4 Organize Supplier-Specific Information

Keep purchasing settings separate from general contact information and sales settings.

Display supplier-related fields, such as Buyer, Payment Terms, Payment Method, and Supplier Currency, when the contact is registered as a vendor.

Avoid overwhelming users with unrelated fields when maintaining contacts that do not participate in purchasing activities.

### 2.5 Improve Invoicing Information Organization

Separate customer-related invoice settings from supplier-related financial settings.

Keep relevant supplier banking details, payable accounts, and vendor bill automation settings accessible for vendor records. Display customer invoice settings according to the contact's customer role.

Make the purpose of each field clear and avoid requiring users to configure information that is not relevant to the contact's business relationship.

### 2.6 Improve Field Guidance and Usability

Provide clear labels and short explanations for financial and purchasing settings, especially Payment Terms, Payment Method, Fiscal Position, Account Receivable, Account Payable, and Auto-post bills.

Use appropriate defaults where applicable and make optional fields distinguishable from required information.
