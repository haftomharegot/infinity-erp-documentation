# Fixed Asset Configuration - Findings and Recommendations

## 1. Current System Functionality and Findings

The Fixed Asset Management module provides six configuration areas for defining the settings and reference information used throughout asset management.

### 1.1 Depreciation Entry

The Depreciation Entry configuration provides a list of depreciation settings.

The list displays:

- Name
- Depreciate By
- Depreciation Frequency
- Depreciation Value Type
- Company

The creation form provides fields for defining these depreciation settings.

### 1.2 Tags

The Tags configuration allows users to create and manage asset tags.

The creation form contains:

- Name
- Color
- Company

Tags provide a way to classify and visually distinguish fixed assets.

### 1.3 Locations

The Locations configuration allows users to define and manage asset locations.

The form contains:

- Name
- Parent
- Company
- Valuation section, with Asset and Location entries.

The Parent field supports a hierarchical location structure.

### 1.4 Asset/Product Categories

The Asset/Product Categories configuration provides category-based settings for products and assets.

The category form contains several sections:

**Category**
- Category Name
- Parent Category

**Fixed Asset Legacy Defaults**
- Default Depreciation Entry
- Legacy Asset Expense Account
- Asset Account
- Depreciation Account
- Maintenance Account
- Disposal Account

**Company Finance Configurations**
- Company
- Finance Journal
- Capital Asset Account
- Acquisition Clearing Account
- Active

**Logistics**
- Routes
- Force Removal Strategy
- Reserve Packaging

**Inventory Valuation**
- Costing Method
- Inventory Valuation

**Account Properties**
- Income Account
- Expense Account
- Depreciation Account

The configuration combines product classification, inventory-related settings, logistics, and fixed asset-related accounting information.

### 1.5 Disposal Type

The Disposal Type configuration allows users to define asset disposal categories.

The form contains:

- Name
- Accounting Treatment
- Description
- Company

The Accounting Treatment field provides a dropdown for selecting the applicable treatment, with options associated with disposal methods such as sale and scrap.

### 1.6 Finance Configurations

Finance Configurations define the financial accounts and journals associated with fixed asset operations.

The main form contains:

- Asset Category
- Company
- Finance Journal
- Active

The configuration is organized into two tabs.

**Acquisition and Depreciation**

- Capital Asset Account
- Acquisition Clearing Account
- Depreciation Expense Account
- Accumulated Depreciation Account

**Maintenance and Disposal**

- Maintenance Expense Account
- Maintenance Clearing / Payable Account
- Disposal Process Account
- Disposal Gain Account
- Disposal Loss Account

These settings provide the financial account mappings required for different asset-related operations.

## 2. Recommendations

### 2.1 Improve Depreciation Configuration

Make depreciation settings clear and consistent. Users should be able to understand the depreciation method, frequency, and value type before applying a configuration to an asset.

Where supported by the organization's accounting policy, provide clear settings for useful life, residual value, and depreciation schedule management.

### 2.2 Maintain Consistent Asset Classification

Keep Tags simple and reusable across asset records. For Locations, maintain a clear parent-child hierarchy and ensure that assets can be assigned to the appropriate location.

Prevent duplicate or confusing location records where possible.

### 2.3 Clarify Asset/Product Category Responsibilities

Separate fixed asset-related settings from ordinary inventory and logistics settings where their purposes differ.

Keep product classification and inventory-related properties within the relevant category structure, while making fixed asset-specific defaults clearly identifiable.

Avoid creating duplicate category structures for fixed assets unless there is a specific business requirement.

### 2.4 Centralize Financial Account Mapping

Avoid maintaining duplicate financial account mappings across Asset/Product Categories and Finance Configurations without a clearly defined purpose.

Use Asset/Product Categories primarily for classification and relevant defaults, while Finance Configurations should provide the company-specific journals and financial account mappings used in asset transactions.

Clearly define which configuration takes priority when both contain similar account settings.

### 2.5 Strengthen Finance Configuration Validation

Validate required financial accounts before allowing a configuration to be activated or used in asset transactions.

Ensure that account mappings are appropriate for their intended operations, including acquisition, depreciation, maintenance, and disposal.

Provide clear validation messages when required accounts or journals are missing or incorrectly configured.

### 2.6 Improve Disposal Type Configuration

Make disposal types and their accounting treatments clear and consistent.

Ensure that the selected accounting treatment is applied correctly when processing an asset disposal. Avoid allowing disposal types to be configured without the required accounting information.

### 2.7 Maintain Configuration History

Maintain a record of important configuration changes, particularly changes to depreciation settings and financial account mappings.

The history should identify the responsible user, the date of the change, and the settings that were modified. This will improve accountability and help explain changes affecting asset and financial records.

### 2.8 Provide Configuration Guidance

Provide brief descriptions or help information for configuration fields that have significant operational or financial effects.

This will help administrators understand the purpose of each setting and reduce configuration mistakes.
