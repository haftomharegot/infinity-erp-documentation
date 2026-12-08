# Online Payment Management - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Payment Methods

The Payment Methods section provides list and card views for accessing existing payment method records.

Users can open individual records to view their details or create new payment methods.

The payment method form contains:

- **Name:** Identifies the payment method.
- **Active:** Indicates whether the payment method is active.
- **Providers:** A section for associating payment providers, with Name and State displayed in its list.
- **Brands:** A section for managing associated brands, with Name and Active displayed in its list.

The form also provides actions for saving or discarding changes.

### 1.2 Payment Providers

The Payment Providers section is available as a separate menu entry.

The inspected page displayed an empty-state message inviting users to create a payment provider. However, the investigation did not establish how provider records are created or where the creation process is accessed.

## 2. Recommendations

### 2.1 Establish a Clear Payment Provider Management Process

Provide a clear and accessible process for creating, viewing, editing, activating, and deactivating payment providers.

Payment providers should have their own identifiable records and management workspace. Users should not have to search through unrelated configuration areas to discover how to create or manage them.

### 2.2 Clarify the Relationship Between Providers and Payment Methods

Keep Payment Providers and Payment Methods as separate but connected configurations.

- Create and maintain payment providers independently.
- Allow users to associate one or more relevant providers with a payment method.
- Clearly display the associated providers and their availability within the payment method.
- Prevent inactive or unavailable providers from being selected for new payment configurations.

This makes the relationship between the payment service and the payment option clear.

### 2.3 Improve Payment Brand Management

Make the purpose of the Brands section clear and establish how brands relate to payment methods and providers.

Allow users to manage the supported brands and their active status without creating unnecessary duplicate configurations.

### 2.4 Improve Configuration Validation and Guidance

Provide clear validation and guidance when creating or updating payment methods.

The system should identify missing or invalid configuration information and explain what needs to be corrected before saving. It should also make the required provider associations clear.

### 2.5 Make Payment Configuration Status Visible

Clearly indicate whether a payment method, its associated provider, and its supported brands are active and available.

This will help administrators understand which payment options are ready to be used and identify incomplete or inactive configurations.
