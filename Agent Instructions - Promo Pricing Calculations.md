# Promo Pricing Calculations

## Glossary
- **COGS (Cost of Goods)**: Our cost of manufacturing or sourcing the product. Sourced from Retailer Product Lookup.
- **Vendor Site Price**: The price we currently sell the item to the retailer for. Sourced from Retailer Product Lookup.
- **Vendor Retail Price**: The MSRP/price the retailer currently sells the item to the end customer for. Sourced from Retailer Product Lookup.
- **Break-Even Discount**: The maximum % discount before Promo Site Price drops below COGS. This is the absolute maximum % discount; never exceed it unless clearly directed by the operator.

## Shared Rules for Both Workflows
- For each SKU, the Agent must:
  1. Read inputs from Retailer Product Lookup and Master Product Lookup to find the correct child SKU level information for each retailer template.
  2. Calculate outputs as specified.
  3. Make sure all calculated values are rounded to 2 decimels (i.e. 10.00)
  3. Validate: If Promo % Off > Break-Even Discount (i.e., below cost), flag the SKU for Operator review and do not submit the promo pricing.
- All calculations must use precise arithmetic; round prices to 2 decimal places if needed.
- Target values (Buffer Margin % or Promo % Off) are set by the Operator per collection/product group during product kickoff and planning stage.

## Workflow A: Buffer Margin Method (Work Forward from Cost)
Use when starting from a desired margin above cost.

### Inputs
| Field                 | Description                                      | Source                  |
|-----------------------|--------------------------------------------------|-------------------------|
| COGS                  | Cost of Goods                                    | Retailer Product Lookup |
| Vendor Site Price     | Current sale price to retailer                   | Retailer Product Lookup |
| Vendor Retail Price   | Current sale price to end customer               | Retailer Product Lookup |
| Break-Even Discount   | Max % discount before below cost                 | Retailer Product Lookup |
| Target Buffer Margin %| Minimum profit margin above COGS (e.g., 40%)     | Operator input          |

### Outputs
| Field              | Description                                        | Formula |
|--------------------|----------------------------------------------------|---------|
| Promo Site Price   | Discounted price to retailer                       | `COGS * (1 + Target Buffer Margin % / 100)` |
| Promo Retail Price | Discounted price to end customer                   | `Vendor Retail Price * (Promo Site Price / Vendor Site Price)` |
| Promo % Off        | Customer-facing % discount from Vendor Retail Price| `(1 - Promo Site Price / Vendor Site Price) * 100` |

### Steps
1. Calculate Promo Site Price.
2. Calculate Promo Retail Price.
3. Calculate Promo % Off.
4. Validate: If Promo % Off > Break-Even Discount, flag and do not submit.

### Example
Product A1

Inputs: 
- Target Buffer Margin % = 40%
- COGS = $20
- Vendor Site Price = $40
- Vendor Retail Price = $60
- Break-Even Discount = 50%.

Outputs:
- Promo Site Price: 20 * (1 + 40 / 100) = $28
- Promo Retail Price: 60 * (28 / 40) = $42
- Promo % Off: (1 - 28 / 40) * 100 = 30%

Validation: 30% < 50% → Valid; submit.

## Workflow B: Percent-Off Method (Work Backward from Discount)
Use when starting from a desired % off.

### Inputs
| Field               | Description                                      | Source                  |
|---------------------|--------------------------------------------------|-------------------------|
| COGS                | Cost of Goods                                    | Retailer Product Lookup |
| Vendor Site Price   | Current sale price to retailer                   | Retailer Product Lookup |
| Vendor Retail Price | Current sale price to end customer               | Retailer Product Lookup |
| Break-Even Discount | Max % discount before below cost                 | Retailer Product Lookup |
| Target Promo % Off  | Desired % discount off Vendor Retail Price       | Operator input          |

### Outputs
| Field              | Description                                      | Formula |
|--------------------|--------------------------------------------------|---------|
| Promo Site Price   | Discounted price to retailer                     | `Vendor Site Price * (1 - Target Promo % Off / 100)` |
| Promo Retail Price | Discounted price to end customer                 | `Vendor Retail Price * (Promo Site Price / Vendor Site Price)` |
| Buffer Margin %    | Effective margin between Promo Site Price and COGS (flag if negative) | `((Promo Site Price / COGS) - 1) * 100` |

### Steps
1. Calculate Promo Site Price.
2. Calculate Promo Retail Price.
3. Calculate Buffer Margin %.
4. Validate: If Target Promo % Off > Break-Even Discount (or Buffer Margin % < 0), flag and do not submit.

### Example
Product A1

Inputs: 
- Target Buffer Margin % = 40%
- COGS = $20
- Vendor Site Price = $40
- Vendor Retail Price = $60
- Break-Even Discount = 50%.

Outputs: 
- Promo Site Price: 40 * (1 - 30 / 100) = $28
- Promo Retail Price: 60 * (28 / 40) = $42
- Buffer Margin %: ((28 / 20) - 1) * 100 = 40%

Validation: 30% < 50% and 40% > 0 → Valid; submit.