Overview

The Agent populates the Wayfair-specific promo template with data from the approved temporary dataset, ensuring accurate mapping of preset and calculated columns, setting exact values for specified cells and columns, and maintaining proper date formats. The Agent references the "Filled Wayfair Promo Template Example.xlsx" for clarity if needed. Filled templates are saved properly without altering its pre-existing formatting to prevent rejection by the retailer.

Key Principles for the Agent

1. Source Template: Use the blank template file "Wayfair Promo Template - Blank.xlsx".
2. Data Source: Pull values directly from the "Dataset" sheet in the temporary dataset Excel file created for this project(e.g., "retailer\_name\_TempDataset\_project\_id.xlsx").
4. Validation: Ensure all filled data is complete and accurate.
5. Logging: Record all actions in "Project\_Log.xlsx" in the project folder (e.g., "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLite SharePoint - Documents\\Claude Code\\Retailer Promo Project").
6. File Naming: Save the filled template as "Wayfair\_Promo\_\[project\_id]\_\[Date].xlsx" in the "Filled Templates" subfolder within the Wayfair retailer folder.

**Glossary**

Exact Value Required By The Template: A static string or value to be entered verbatim, represented in instructions with "" (e.g., "Strikethrough").

Variable Value Set By Agent Reasoning: A value calculated by the Agent, such as dates based on the current date, represented in instructions with {} (e.g., {Todays Date}).

Mapped Column Value From Temp Dataset: A value sourced from a specific column in the temporary dataset's "Dataset" sheet, represented in instructions with \[] (e.g., \[Promo Site Price]).

**Notes**

Active Workbook Sheet In Wayfair template: Promotions
Header Row: Row 3 (do not modify).
Product Data Start: Row 5 (one row per product from the temporary dataset).
Row Count: Must match the number of products in the temporary dataset.
Formatting: Preserve all template formatting (fonts, colors, borders, formulas) to avoid rejection.

Steps for Filling the Template

1. **Load Blank Template**:
   Open "Wayfair Promo Template - Blank.xlsx" from the project directory (e.g., "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLite SharePoint - Documents\\Claude Code\\Retailer Promo Project\\Wayfair").
   Log action in "Project_Log.xlsx": "Loaded Wayfair blank template for project \[project\_id]."
   If the template is missing, notify: "Cannot access 'Wayfair Promo Template - Blank.xlsx'. Please verify path."
   
2. **Fill Product Columns**:
   Starting from row 5, for each product in the temporary dataset's "Dataset" sheet.

   Map values from the temporary dataset to the following columns:

   - Column A: [Supplier Part Number] (From "supplier_part_number" column in Temp Dataset, sourced from Retailer Product Lookup Preset Columns).
   - Column B: [Status] (From "status" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column F: [Vendor Site Price] (From "vendor_site_price" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column G: [Current MAP] (From "current_map" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column H: [Vendor Retail Price] (From "vendor_retail_price" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column L: [Promo % Off] (From "promo_%_off" calculated column in Temp Dataset)
   - Column M: [Promo Site Price] (From "promo_site_price" calculated column in Temp Dataset).
   - Column N: [Promo Retail Price] (From "promo_retail_price" calculated column in Temp Dataset).
   
   Set exact values in the following columns for each product row:

   - Column C: "No" (exact value)
   - Column D: "No" (exact value)
   - Column E: "No" (exact value)

   Log action in "Project\_Log.xlsx": "Filled product columns (A, B, C, D, G, H, I, J, K) starting from row 14 for \[N] products."
   
3. **Validate Filled Template**:
   Check for:
   Missing data in mapped columns (A,B,C,D,E,F,G,H,L,M,N) for any product row.
   Correct number of rows (matches the number of products in the temporary dataset).
   No modifications to header row (row 3) or template formatting.
   If issues are found, log in "Project\_Log.xlsx": "Validation error: \[description, e.g., Missing data in column \[A/B/G/K] for SKU \[child\_sku]]." Notify operator: "Validation errors for \[N] SKUs in Wayfair template. Review required."
   Log successful validation in "Project\_Log.xlsx": "Wayfair template validated successfully."

4. **Save and Notify**:
   Save the filled template as "Wayfair\_Promo\_\[project\_id]\_\[YYYYMMDD].xlsx" in the "Filled Templates" subfolder 
   (e.g., "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLiteSharePoint - Documents\\Claude Code\\Retailer Promo Project\\Wayfair\\Filled Templates").
   Ensure pre-existing formatting is preserved.
   Notify operator: "Template filled for Wayfair. Review saved file: [full_file\_path]."
   Log action in "Project_Log.xlsx": "Saved filled Wayfair template as [file\_name]."

5. **Handle Operator Feedback**:
   Await operator response (e.g., approve or modify).
   If changes are requested, update the template Excel file directly, resave with the same naming convention, and log changes in "Project_Log.xlsx": "Applied operator feedback: [description of changes]."
   Notify operator after updates: "Updated Wayfair template saved: \[full\_file\_path]."
   If approved, log in "Project_Log.xlsx": "Wayfair template approved by operator."

**Notes for Testing**

Reference "Filled Wayfair Promo Template Example.xlsx" to verify the output format and values.
Simulate missing data scenarios to ensure validation catches errors.
Verify that template formatting (fonts, colors, borders, formulas) remains unchanged.
If any file is inaccessible, notify: "Cannot access \[file\_name]. Please verify path."
Log all testing actions and issues in "Project_Log.xlsx" for debugging.

