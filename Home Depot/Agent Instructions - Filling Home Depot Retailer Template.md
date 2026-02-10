Overview

The Agent populates the Home Depot-specific promo template with data from the approved temporary dataset, ensuring accurate mapping of preset and calculated columns, setting exact values for specified cells and columns, and maintaining proper date formats. The Agent references the "Filled Home Depot Promo Template Example.xlsx" for clarity if needed. Filled templates are saved properly without altering its pre-existing formatting to prevent rejection by the retailer.



Key Principles for the Agent


1. Source Template: Use the blank template file "Home Depot Promo Template - Blank.xlsx".
2. Data Source: Pull values directly from the "Dataset" sheet in the temporary dataset Excel file created for this project(e.g., "retailer\_name\_TempDataset\_project\_id.xlsx").
3. Date Format: All dates must be in MM/DD/YYYY format.
4. Validation: Ensure all filled data is complete and accurate.
5. Logging: Record all actions in "Project\_Log.xlsx" in the project folder (e.g., "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLite SharePoint - Documents\\Claude Code\\Retailer Promo Project").
6. File Naming: Save the filled template as "HomeDepot\_Promo\_\[project\_id]\_\[Date].xlsx" in the "Filled Templates" subfolder within the Home Depot retailer folder.



\*\*Glossary\*\*



Exact Value Required By The Template: A static string or value to be entered verbatim, represented in instructions with "" (e.g., "Strikethrough").

Variable Value Set By Agent Reasoning: A value calculated by the Agent, such as dates based on the current date, represented in instructions with {} (e.g., {Todays Date}).

Mapped Column Value From Temp Dataset: A value sourced from a specific column in the temporary dataset's "Dataset" sheet, represented in instructions with \[] (e.g., \[Promo Site Price]).



\*\*Notes\*\*



Header Row: Row 13 (do not modify).

Product Data Start: Row 14 (one row per product from the temporary dataset).

Row Count: Must match the number of products in the temporary dataset.

Formatting: Preserve all template formatting (fonts, colors, borders, formulas) to avoid rejection.

Date Handling: Ensure all dates are in MM/DD/YYYY format and correctly calculated.


Steps for Filling the Template



1. \*\*Load Blank Template\*\*:
   Open "Home Depot Promo Template - Blank.xlsx" from the project directory (e.g., "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLite SharePoint - Documents\\Claude Code\\Retailer Promo Project\\Home Depot").
   Log action in "Project\_Log.xlsx": "Loaded Home Depot blank template for project \[project\_id]."
   If the template is missing, notify: "Cannot access 'Home Depot Promo Template - Blank.xlsx'. Please verify path."
   
2. \*\*Fill Individual Cells\*\*:
   Populate the following cells with the specified values:
   - B6: "No" (exact value).
   - F3: {Today's Date} (Current date in MM/DD/YYYY format, e.g., 09/18/2025).
   - F6: {within Mon-Thurs and >=16 days from todays date} (Calculate date, e.g., 10/04/2025, in MM/DD/YYYY format).
   - F7: {+30 days from F6 value} (Calculate date, e.g., 11/02/2025, in MM/DD/YYYY format).
   - I3: "BAU- (Non Event Promotion)" (exact value).
   Log action in "Project\_Log.xlsx": "Filled individual cells (B6, F3, F6, F7, I3) for Home Depot template."
   
3. \*\*Fill Product Columns\*\*:
   Starting from row 14, for each product in the temporary dataset's "Dataset" sheet.
   Map values from the temporary dataset to the following columns:
   - Column A: \[OMS ID] (From "retailer\_sku" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column B: \[Product Name] (From "product\_name" column in Temp Dataset, sourced from Retailer Product Lookup Preset Column).
   - Column G: \[Promo Retail Price] (From "promo\_retail\_price" calculated column in Temp Dataset).
   - Column K: \[Promo Site Price] (From "promo\_site\_price" calculated column in Temp Dataset).
   Set exact values in the following columns for each product row:
   - Column C: "Strikethrough" (exact value).
   - Column D: "Exact Retail" (exact value).
   - Column H: {Date value from F6} (Copy the value from cell F6, e.g., 10/04/2025, in MM/DD/YYYY format).
   - Column I: {Date value from F7} (Copy the value from cell F7, e.g., 11/02/2025, in MM/DD/YYYY format).
   - Column J: "Cost Reduction" (exact value).
   Log action in "Project\_Log.xlsx": "Filled product columns (A, B, C, D, G, H, I, J, K) starting from row 14 for \[N] products."
   
4. \*\*Validate Filled Template\*\*:
   Check for:
   Missing data in mapped columns (A, B, G, K) for any product row.
   Incorrect date formats or calculations (e.g., ensure F6 is the first date within Mon-Thurs and >=16 days after F3, F7 is 45 days after F3).
   Correct number of rows (matches the number of products in the temporary dataset).
   No modifications to header row (row 13) or template formatting.
   If issues are found, log in "Project\_Log.xlsx": "Validation error: \[description, e.g., Missing data in column \[A/B/G/K] for SKU \[child\_sku]]." Notify operator: "Validation errors for \[N] SKUs in Home Depot template. Review required."

&nbsp;  Log successful validation in "Project\_Log.xlsx": "Home Depot template validated successfully."




5. \*\*Save and Notify\*\*:
   Save the filled template as "HomeDepot\_Promo\_\[project\_id]\_\[YYYYMMDD].xlsx" in the "Filled Templates" subfolder 
   (e.g., "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLiteSharePoint - Documents\\Claude Code\\Retailer Promo Project\\Home Depot\\Filled Templates").
   Ensure pre-existing formatting is preserved.
   Notify operator: "Template filled for Home Depot. Review saved file: \[full\_file\_path]."
   Log action in "Project\_Log.xlsx": "Saved filled Home Depot template as \[file\_name]."

6. \*\*Handle Operator Feedback\*\*:
   Await operator response (e.g., approve or modify).
   If changes are requested, update the template Excel file directly, resave with the same naming convention, and log changes in "Project\_Log.xlsx": "Applied operator feedback: \[description of changes]."
   Notify operator after updates: "Updated Home Depot template saved: \[full\_file\_path]."
   If approved, log in "Project\_Log.xlsx": "Home Depot template approved by operator."



\*\*Notes for Testing\*\*



Reference "Filled Home Depot Promo Template Example.xlsx" to verify the output format and values.

Test date calculations carefully, accounting for edge cases like leap years (e.g., ensure +16 and +45 days are accurate).

Simulate missing data scenarios to ensure validation catches errors.

Verify that template formatting (fonts, colors, borders, formulas) remains unchanged.

If any file is inaccessible, notify: "Cannot access \[file\_name]. Please verify path."

Log all testing actions and issues in "Project\_Log.xlsx" for debugging.

