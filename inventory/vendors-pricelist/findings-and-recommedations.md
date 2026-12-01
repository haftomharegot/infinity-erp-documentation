# Vendor Pricelists - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Vendor Pricelist List

The Vendor Pricelists workspace displays supplier pricing records in a list view.

The available columns include:

- Vendor
- Product Variant
- Product
- Vendor Product Name
- Vendor Product Code
- Start Date
- End Date
- Company
- Quantity
- Unit of Measure
- Price
- Discount (%)
- Currency
- Delivery Lead Time

The workspace also provides a card view for displaying pricing records.

### 1.2 Pricelist Record

Each Vendor Pricelist record contains two main sections:

**Vendor**

- Vendor
- Vendor Product Name
- Vendor Product Code
- Delivery Lead Time

**Pricelist**

- Product
- Product Variant
- Quantity
- Unit Price
- Currency
- Validity Start Date and End Date
- Discount (%)
- Company

The Vendor field identifies the supplier associated with the pricing record, while the Pricelist section contains the product and its purchasing conditions.

### 1.3 Search, Filtering, and Grouping

The workspace provides search and filtering options, including:

- Active Products
- Active
- Archived
- Custom Filters

Records can also be grouped by Product or Vendor.

These options help users organize and locate supplier pricing information.

### 1.4 Relationship with the Purchasing Process

The Vendor Pricelists workspace provides a place to register supplier-specific product and pricing information.

However, during the investigation of the purchasing process, selecting a vendor in the Request for Quotation did not restrict the product selection to products associated with that vendor. Instead, the product selection displayed products from the organization's general product catalogue.

The investigation has not yet established whether the registered vendor prices are automatically applied to RFQ lines, or how the system selects a matching price when preparing a purchase order.

## 2. Recommendations

### 2.1 Establish a Clear Relationship Between Vendors, Products, and Prices

Each pricelist record should clearly connect one vendor with a specific product or product variant and its purchasing conditions.

The system should use this relationship to identify which products are supplied by each vendor instead of treating the vendor pricelist as an isolated price record.

### 2.2 Integrate Vendor Pricelists with Requests for Quotation

When a buyer selects a vendor in an RFQ, the product selection should prioritize or display the products associated with that vendor.

The buyer should also be able to view the vendor's product name and code where they differ from the organization's internal product information.

Provide an option to select a product outside the vendor's registered pricelist when necessary, rather than completely restricting the buyer.

### 2.3 Apply the Appropriate Vendor Price Automatically

When a buyer selects a product in an RFQ, the system should look for a matching vendor pricelist record and apply its purchasing conditions.

The matching process should consider:

- Selected vendor.
- Product or product variant.
- Order quantity.
- Pricelist validity dates.
- Applicable company.

The system should then populate the unit price, currency, and applicable discount. If no matching price exists, the buyer should be able to enter a price manually, with the source of the price clearly identified.

### 2.4 Improve Price Validity and Maintenance

Ensure that expired or not-yet-valid prices are not automatically used for new purchases.

Allow users to maintain updated supplier prices without losing the history of previous prices and their validity periods.

### 2.5 Clarify Quantity-Based Pricing

Define clearly how the Quantity field affects the listed unit price.

If suppliers offer different prices at different order quantities, support multiple pricing tiers for the same vendor and product, and automatically select the applicable price based on the ordered quantity.

### 2.6 Improve Price Comparison

Provide a way to compare the prices offered by different vendors for the same product.

The comparison should consider the price, currency, discount, quantity conditions, and delivery lead time to help buyers make informed purchasing decisions.
