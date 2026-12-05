# Sales Pricelist - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Pricelist Management

The Pricelists menu provides a list of existing pricelists. The list includes:

- Pricelist Name
- Country Groups
- Currency
- Company

The pricelist form contains the same main information and a **Price Rules** section for defining pricing conditions.

### 1.2 Pricelist Rules

Users can add multiple pricing rules to a pricelist. Each rule includes the following configuration:

**Apply To**

Defines the products to which the rule applies:

- **Product:** Allows the rule to target a product. The product selector also displays an All Products option.
- **Category:** Allows the rule to target a product category.

**Price Type**

Provides three pricing methods:

- **Fixed Price:** Provides a Fixed Price field for entering a specific selling price.
- **Discount:** Provides a discount rate field and a Sales field for selecting where the discount applies.
- **Formula:** Provides a Base Price dropdown with options including Sales, Cost, and another Pricelist.

**Additional Conditions**

- **Min Qty:** Defines the minimum quantity associated with the rule.
- **Validity Period:** Defines the period during which the rule applies.

The rule form provides Save & Close, Save & New, and Discard actions.

## 2. Recommendations

### 2.1 Clarify Pricing Rule Application

Clearly define how the system selects and applies pricing rules when multiple rules target the same product through different conditions, such as an individual product, its category, or all products.

### 2.2 Improve Formula Configuration

Provide clear descriptions of the available base prices and formula components. Include a price preview so users can understand the resulting selling price before saving the rule.

### 2.3 Improve Rule Management

Make minimum quantity and validity conditions easy to understand and validate. Clearly indicate when a rule becomes applicable and when it expires, helping users avoid unintended pricing configurations.

### 2.4 Improve Pricing Transparency

Make the resulting price and applied discount visible during sales order creation. Users should be able to understand which pricelist rule determined the product's selling price.
