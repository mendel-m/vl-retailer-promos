Overview

The Agent populates the BBY/Overstock-specific promo template with data from the approved temporary dataset, ensuring accurate mapping of preset and calculated columns, setting exact values for specified cells and columns, and maintaining proper date formats. The Agent references the "BBY Filled Promo Template Example" for clarity if needed. Filled templates are saved properly without altering its pre-existing formatting to prevent rejection by the retailer.

Key Principles for the Agent

1. Source Template: Use the blank template file "BBY Promo Template - Blank.csv".
2. Data Source: Pull values directly from the "Dataset" sheet in the temporary dataset Excel file created for this project(e.g., "retailer\_name\_TempDataset\_project\_id.xlsx").
4. Validation: Ensure all filled data is complete and accurate.
5. Logging: Record all actions in "Project\_Log.xlsx" in the project folder (e.g., "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLite SharePoint - Documents\\Claude Code\\Retailer Promo Project").
6. File Naming: Save the filled template as "BBY\_Promo\_\[project\_id]\_\[Date].csv" in the "Filled Templates" subfolder within the Overstock retailer folder.

**Glossary**

Exact Value Required By The Template: A static string or value to be entered verbatim, represented in instructions with "" (e.g., "HARD").
Variable Value Set By Agent Reasoning: A value calculated by the Agent, such as dates based on the current date, represented in instructions with {} (e.g., {Todays Date}).
Mapped Column Value From Temp Dataset: A value sourced from a specific column in the temporary dataset's "Dataset" sheet, represented in instructions with \[] (e.g., \[Promo Site Price]).

**Notes**

Active Workbook Sheet In BBY/Overstock template: BBY Promotion
Header Row: Row 5 (do not modify).
Product Data Start: Row 6 (one row per product from the temporary dataset).
Row Count: Should match the number of products in the temporary dataset if all data was entered correctly.
Formatting: Preserve all template formatting (fonts, colors, borders, formulas) to avoid rejection.

Steps for Filling the Template

1. **Load Blank Template**:
   Open "BBY Promo Template - Blank" from the project directory (e.g., "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLite SharePoint - Documents\\Claude Code\\Retailer Promo Project\\Overstock").
   Log action in "Project_Log.xlsx": "Loaded BBY/OVerstock blank template for project \[project\_id]."
   If the template is missing, notify: "Cannot access 'BBY Promo Template - Blank.csv'. Please verify path."
   
2. **Fill Product Columns**:
   Starting from row 6, for each product in the temporary dataset's "Dataset" sheet.

   Map values from the temporary dataset to the following columns:

   - Column A: [PRODUCT_NAME] (From "PRODUCT_NAME" column in Temp Dataset, sourced from Retailer Product Lookup Preset Columns).
   - Column B: [FULL_SKU] (From "FULL_SKU" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column C: [PARTNER_SKU] (From "PARTNER_SKU" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column D: [SITE_PRICE] (From "Vendor Retail Price" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column E: [FIRST_COST] (From "Vendor Site Price" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column F: [MAP_PRICE] (From "MAP_PRICE" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column G: [MAP_TYPE] (From "MAP_TYPE" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).  
   - Column H: [PROMO_MAP] (From "promo_retail_price" calculated column in Temp Dataset).
   - Column I: [PROMO_COST] (From "promo_site_price" calculated column in Temp Dataset).
   - Column J: [STORE] (From "STORE" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column K: [DEPT] (From "DEPT" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column L: [CAT] (From "CAT" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column M: [SUB_CAT] (From "SUB_CAT" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   
   Set exact values in the following columns for each product row:

   - Column N: "VidaLite" (exact value)

   Log action in "Project\_Log.xlsx": "Filled product columns (A, B, C, D, G, H, I, J, K) starting from row 14 for \[N] products."
   
3. **Validate Filled Template**:
   Check for:
   Missing data in mapped columns (A,B,C,D,E,F,G,H,L,I,J,K,L,M,N) for any product row.
   Correct number of rows (matches the number of products in the temporary dataset).
   No modifications to header row (row 5) or template formatting.
   If issues are found, log in "Project\_Log.xlsx": "Validation error: \[description, e.g., Missing data in column \[A/B/G/K] for SKU \[child\_sku]]." Notify operator: "Validation errors for \[N] SKUs in BBY/Overstock template. Review required."
   Log successful validation in "Project\_Log.xlsx": "BBY/Overstock template validated successfully."

4. **Save and Notify**:
   Save the filled template as "BBY-Overstock\_Promo\_\[project\_id]\_\[YYYYMMDD].xlsx" in the "Filled Templates" subfolder 
   (e.g., "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLiteSharePoint - Documents\\Claude Code\\Retailer Promo Project\\Overstock\\Filled Templates").
   Ensure pre-existing formatting is preserved.
   Notify operator: "Template filled for BBY/Overstock. Review saved file: [full_file\_path]."
   Log action in "Project_Log.xlsx": "Saved filled BBY/Overstock template as [file\_name]."

5. **Handle Operator Feedback**:
   Await operator response (e.g., approve or modify).
   If changes are requested, update the template Excel file directly, resave with the same naming convention, and log changes in "Project_Log.xlsx": "Applied operator feedback: [description of changes]."
   Notify operator after updates: "Updated BBY/Overstock template saved: \[full\_file\_path]."
   If approved, log in "Project_Log.xlsx": "BBY/Overstock template approved by operator."

**Notes for Testing**

Reference "BBY Filled Promo Template Example" to verify the output format and values.
Simulate missing data scenarios to ensure validation catches errors.
Verify that template formatting (fonts, colors, borders, formulas) remains unchanged.
If any file is inaccessible, notify: "Cannot access \[file\_name]. Please verify path."
Log all testing actions and issues in "Project_Log.xlsx" for debugging.

