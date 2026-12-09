# Fixed Asset Registration and Management - Findings and Recommendations

## 1. Current System Functionality and Findings

### 1.1 Fixed Asset Register

The Fixed Assets workspace provides a centralized list of registered assets.

The list displays:

- Asset Reference
- Associated Product
- Vendor
- Asset Category
- Quantity
- Location
- State

The workspace provides two asset creation options:

- **New:** Opens a form for manually registering an asset.
- **From Stock:** Opens a separate form for registering an asset from stock.

### 1.2 Asset Registration Form

The manual registration form contains the following information:

| Section                     | Fields                                                               |
| --------------------------- | -------------------------------------------------------------------- |
| Asset identification        | Asset Reference, Associated Product, Vendor, Asset Category          |
| Quantity and location       | Quantity, Location                                                   |
| Valuation                   | Gross Value, Salvage Value, Residual Value                           |
| Depreciation                | Accumulated Depreciation, Depreciation Entry, Last Depreciation Date |
| Purchase and responsibility | Purchase Date, Team, Responsible, Company                            |

The form also contains the following tabs:

- **Asset Transfers:** Displays asset movement and assignment information, including source and destination locations, employee, quantity, transfer date, return date, status, and transfer type.
- **Asset Valuation:** Displays asset valuation information, including quantity, purchase price, and unit price.
- **Accounting:** Contains accounting-related information and finance synchronization fields.
- **Finance Events:** Displays financial events associated with the asset.

### 1.3 Registration Status and Actions

The registration process uses the following status progression:

1. **Draft:** The initial status while the asset record is being prepared.
2. **Ready:** Reached after clicking Confirm. The asset remains in this stage awaiting validation.
3. **Received:** Reached after clicking Validate.

The form also provides the following actions:

- **Confirm:** Moves the asset from Draft to Ready.
- **Validate:** Moves the asset from Ready to Received.
- **Cancel:** Attempts to cancel the asset registration.
- **Reset to Draft:** Returns the asset to Draft while preserving its previously entered information.

### 1.4 Asset Count and Maintenance

The Fixed Assets workspace provides Asset Count and Maintenance actions. However, neither action produced a visible result during testing.

### 1.5 Cancellation and Financial Events

The system restricts cancellation when financial events have already been registered against an asset. An Invalid Operation message is displayed when cancellation is attempted in this situation.

## 2. Recommendations

### 2.1 Improve Registration Status Clarity

Keep the existing Draft, Ready, and Received stages, but provide a clear description of what each status means and what actions are permitted at each stage.

In particular, clarify what operational change occurs when an asset reaches Received and whether any additional processing is required before it is considered available for use.

### 2.2 Strengthen Asset Registration Validation

Make the registration process validate the required asset information before confirmation and validation.

Ensure that associated product, asset category, quantity, purchase information, and valuation fields are consistent. Avoid requiring users to enter information that the system can reliably derive from existing product or purchase records.

### 2.3 Improve Financial Record Protection

Keep the restriction that prevents cancellation when financial events exist. However, replace the generic Invalid Operation message with a clear explanation that the asset cannot be cancelled because related financial records already exist.

Provide an appropriate correction or reversal process instead of allowing users to remove or invalidate an asset with existing financial records.

### 2.4 Improve Asset Count and Maintenance Actions

Ensure that Asset Count and Maintenance open their intended functions. If these actions are not currently supported, remove or disable them until the corresponding functionality is available.

### 2.5 Improve Asset Information Management

Keep asset identification, valuation, accounting, transfers, and financial events organized in their respective sections.

Make related information easy to access from the asset record, avoiding unnecessary duplication of information across tabs.

### 2.6 Improve Registration from Stock

Provide a clear connection between inventory records and fixed asset records when using From Stock.

The process should reuse relevant product, quantity, purchase, and valuation information from the selected stock record instead of requiring users to enter the same information again. It should also prevent the same stock quantity from being registered as an asset more than once.
