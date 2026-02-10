# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

VidaLite retailer promo submission management system for preparing promotional pricing submissions. The workflow involves:
1. Receiving operator requests with retailer, products, and pricing targets
2. Matching Master SKUs to retailer-specific Child SKUs
3. Calculating promotional pricing using Buffer Margin or Percent-Off methods
4. Populating retailer templates with validated data
5. Tracking all actions in Project_Log.xlsx

## Key File Structure

```
Project Root/
├── Master Product Lookup.xlsx          # Parent-level product data
├── Agent Instructions - Promo Project Process Overview.md
├── Agent Instructions - Promo Pricing Calculations.md
├── Project_Log.xlsx                    # Created/updated during processing
└── [Retailer Name]/                    # e.g., Home Depot/
    ├── [Retailer] Product Lookup.xlsx  # Child SKU data with pricing
    ├── [Retailer] Promo Template - Blank.xlsx
    ├── Agent Instructions - Filling [Retailer] Template.md
    ├── [Retailer]_TempDataset_[ProjectID].xlsx  # Created during processing
    └── Filled Templates/                # Created during processing
        └── [Retailer]_Promo_[ProjectID]_[Date].xlsx
```

## Processing Workflow Commands

```python
# 1. Create Project Log
import pandas as pd
from datetime import datetime
import random
import string

project_id = ''.join(random.choices(string.ascii_uppercase + string.digits, k=6))
log_entry = {
    'timestamp': datetime.now(),
    'project_id': project_id,
    'action': 'Project initiated',
    'details': f'Retailer: {retailer_name}'
}

# 2. Load and filter Master Product Lookup
master_df = pd.read_excel("Master Product Lookup.xlsx")
# Filter based on operator's product list/collections

# 3. Create temporary dataset
temp_path = f"{retailer_name}/{retailer_name}_TempDataset_{project_id}.xlsx"
with pd.ExcelWriter(temp_path, engine='openpyxl') as writer:
    filtered_df.to_excel(writer, sheet_name='Dataset', index=False)

# 4. Merge retailer-specific data
retailer_lookup = pd.read_excel(f"{retailer_name}/{retailer_name} Product Lookup.xlsx")
merged_df = pd.merge(temp_df, retailer_lookup, on='Master SKU', how='left')

# 5. Calculate promo pricing (see Pricing Calculations section)

# 6. Fill retailer template
from openpyxl import load_workbook
template = load_workbook(f"{retailer_name}/{retailer_name} Promo Template - Blank.xlsx")
# Populate according to retailer instructions
```

## Pricing Calculations

**Both workflows require Break-even Discount from Retailer Product Lookup**

### Workflow A: Buffer Margin Method
```python
# Input: Target Buffer Margin %
promo_site_price = cogs * (1 + target_buffer_margin / 100)
promo_retail_price = vendor_retail_price * (promo_site_price / vendor_site_price)
promo_percent_off = (1 - promo_site_price / vendor_site_price) * 100

# Validate: promo_percent_off must be < break_even_discount
```

### Workflow B: Percent-Off Method
```python
# Input: Target Promo % Off
promo_site_price = vendor_site_price * (1 - target_promo_off / 100)
promo_retail_price = vendor_retail_price * (promo_site_price / vendor_site_price)
buffer_margin_percent = ((promo_site_price / cogs) - 1) * 100

# Validate: target_promo_off must be < break_even_discount AND buffer_margin_percent > 0
```

## Home Depot Specific Requirements

### Date Calculations
- F3: Today's date (MM/DD/YYYY)
- F6: First Mon-Thurs date that's ≥16 days from today
- F7: F6 + 30 days

### Template Mapping (starts row 14)
- Column A: [OMS ID] from retailer_sku
- Column B: [Product Name] from product_name
- Column C: "Strikethrough"
- Column D: "Exact Retail"
- Column G: [Promo Retail Price] calculated
- Column H: {Date from F6}
- Column I: {Date from F7}
- Column J: "Cost Reduction"
- Column K: [Promo Site Price] calculated

### Fixed Cells
- B6: "No"
- I3: "BAU- (Non Event Promotion)"

## Critical Validations

1. **Pricing**: Never allow pricing below COGS (Break-even Discount violation)
2. **Data Completeness**: All required columns must have values
3. **Template Integrity**: Preserve all formatting, formulas, and structure
4. **Date Formats**: Always use MM/DD/YYYY format
5. **File Naming**: Follow exact naming conventions for traceability

## Project Log Requirements

Track all actions with:
- Timestamp
- Project ID
- Action type (initiation, calculation, validation, save, error)
- Details (specific SKUs, error descriptions, operator feedback)
- Status (success, warning, error)

## Operator Interaction Points

1. **Initial Request**: Retailer, products, target margins, dates
2. **Temp Dataset Review**: After Section 2 - product selection
3. **Pricing Review**: After Section 3 - calculated values
4. **Template Review**: After Section 4 - filled template
5. **Final Approval**: Before submission to retailer