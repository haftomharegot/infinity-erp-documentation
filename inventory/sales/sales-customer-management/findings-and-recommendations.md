# Sales Customer Management - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Customer List and Views

The Customer section provides two ways to display customer records:

- **List View:** Displays customer information in a table.
- **Kanban View:** Displays customer records as individual cards.

The list provides contact-related information, including name, phone, mobile, email, salesperson, activity, street, city, state, country, tax ID, invoice-sending information, and company.

The search and filtering options include:

- Filters for Individuals, Companies, Customer Invoices, Vendor Bills, Employees, and Archived records.
- Grouping by Salesperson, Company, and Country.
- Favorites and the option to save searches.
- The ability to add custom filters.

### 1.2 Customer Creation and Basic Information

The customer form supports two contact types:

- **Individual**
- **Company**

The basic information section includes:

- Customer name.
- Address details: Street, Street 2, City, State, ZIP, and Country.
- Tax ID.
- Phone and Mobile.
- Email and Website.
- Tags.

The form also provides an image field for the contact.

### 1.3 Contacts and Addresses

The Contacts & Addresses tab provides an area for adding additional contact and address records associated with the main customer.

### 1.4 Sales & Purchase Information

The Sales & Purchase tab uses the same structure and fields observed in the Purchase Vendor Management workflow.

It includes:

- **Sales Information:** Salesperson, payment terms, payment method, and pricelist.
- **Purchase Information:** Buyer, payment terms, payment method, and supplier currency.
- **Additional Information:** Fiscal Position, Company ID, Reference, Company, Website, and Industry.

The tab combines information relevant to both sales and purchase relationships within the same contact record.

### 1.5 Invoicing Information

The Invoicing tab includes:

- **Bank Accounts:** A section for maintaining customer bank account information, with fields including Account Number, Bank, and Send Money.
- **Customer Invoices:** A separate section for customer invoice-related information.

### 1.6 Customer Records and Indicators

An existing customer record displays indicators and shortcuts for accessing related information, including:

- Meetings.
- Sales.
- Invoiced.
- Purchases.
- On-time Rate.
- Lot/Serial Numbers.

## 2. Recommendations

### 2.1 Improve Customer Classification

Use an explicit customer classification or role to determine which contacts belong in the Customer list.

The system should distinguish customers, vendors, and contacts that do not currently have either business role. A contact should not automatically become a customer simply because it exists in the shared contact directory.

Allow one contact to have both customer and vendor roles when necessary, without creating duplicate records.

### 2.2 Simplify Customer List Information

Keep the list focused on information that helps users identify and manage customers.

Keep filters and grouping options organized around meaningful customer-management activities.

### 2.3 Separate Shared Contact Information from Business-Specific Settings

Retain one shared contact record for common information such as name, address, and communication details.

Clearly separate customer-specific settings from vendor-specific settings. Display the relevant fields according to the contact's assigned business roles rather than presenting all sales and purchase fields without distinction.

### 2.4 Organize Customer Information More Clearly

Organize the customer form into clear sections for:

- Basic contact information.
- Additional contacts and addresses.
- Sales settings.
- Invoicing and financial information.
- Internal notes.

Avoid displaying unnecessary fields when they are not relevant to the selected contact type or business role.

### 2.5 Improve Customer-Related Information Access

Make the customer indicators and shortcuts clearly identify the information they open. Ensure users can easily access related quotations, sales orders, invoices, meetings, and other relevant records from the customer profile.

Provide clear and meaningful activity indicators so users can understand the customer's transaction and communication history.
