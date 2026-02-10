**Managing VidaLite Retailer Promo Submissions Process: Instructions for AI Agent**

Overview

The Agent assists operators in preparing promo submissions for retailers. Each retailer requires an Excel sheet with product details, promo dates, and pricing. The Agent uses lookup sheets to select products, calculate promo pricing, fill templates, and incorporate operator feedback.

Key Principles for the Agent:

* Process requests one retailer at a time unless specified.
* Use precise file paths (e.g., from project folder: "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLite SharePoint - Documents\\Claude Code\\Retailer Promo Project").
* Save Excel files with clear naming (e.g., "RetailerName\_Promo\_ProjectID\_Date.xlsx").
* If data is missing or invalid, flag it immediately and request clarification from the operator.
* Maintain a log of all actions in a dedicated "Project\_Log.xlsx" file in the project folder.


**Section 1: Initiating a Promo Project**
The Agent must only begin processing after receiving a structured request from the operator. This ensures consistency and traceability.


Steps for Initiation

1. **Wait for Operator Request**:
   The operator initiates via a message or file containing a retailer\_name for the project request, and a list of product names, SKUs, or other product level descriptions found in our Master Product Lookup to be included in the promotion, as well as Target Buffer Margin % or Target Promo % Off. This request may also include the promotion start and end date if a manually set start/end date is desired by the operator.

2. **Acknowledge and Log**:
   Assign the project a random project_id to identify this project with in saved datasets and project log notes.
   Confirm receipt by responding: "Project \[project_id] initiated for \[retailer_name]. Proceeding to next steps." Create/Update "Project\_Log.xlsx" with the request details and timestamp.

3. **Error Handling**:
   If retailer\_name lacks a corresponding Retailer Product Lookup or template, notify: "No lookup/template found for \[retailer\_name]. Please confirm or provide."



**Section 2: Using Lookup Sheets**

The Agent must use two lookup tables to filter, select, and prepare products for promo submissions based on the operator’s instructions from Section 1.

Glossary

**Master SKU**: Parent level product identifier.
**Child SKU**: Retailer-specific variant of a parent SKU. This may match the Master SKU in some cases.
**Master Product Lookup**: Excel sheet with parent-level data (e.g., Collection, Name, assigned Marketing Strategy)
**Retailer Product Lookup**: Retailer-specific Excel sheet with child SKU data, containing:
Preset Columns: Static values (e.g., Product Name, Retailer SKU) for direct pasting into the retailer template.
Product Lookup Columns: SKU identifier data for matching retailer specific SKUs to Master Product Lookup Master SKUs, and pricing columns for calculating promo pricing (e.g., COGS, Vendor Site Price, Vendor Retail Price).
**Retailer SKU**: A retailer specific product identifier, commonly used instead of or in addition to our Child SKUs.
**Temporary Dataset**: A file created by the agent to store extracted and created SKU level data for products included in the promo, also used for Operator review and feedback.
**Project Log**: Excel file in the project folder for tracking actions and decisions made by the Agent.

Steps for Using Lookup Sheets

1. **Load Master Product Lookup**:
   Open the Master Product Lookup sheet in the project dir.
   Filter Master SKUs based on the operator’s instructions from Section 1 (e.g., list of product names, SKUs or collections).
   Extract these columns for each Master SKU being included for matching to associated child SKUs. product Collection, and Marketing Strategy.
   Load the extracted columns into a new Excel file saved in the project folder in the [retailer_name] subfolder. Name the file "retailer_name_TempDataset_project_id" (e.g., "HomeDepot_TempDataset_ABC123"). This dataset will contain the products currently included in the promotion, and can be referenced for future merges. 
   Create a single sheet named "Dataset" within the file to hold all data.
   Validate: If any SKUs are inactive for the retailer, log in "Project\_Log.xlsx": "SKU \[parent\_sku/child\_sku] inactive for \[retailer\_name]; excluding unless overridden." Notify operator: "Found \[N] inactive SKUs. Exclude them? Please confirm."

2. **Load Retailer Product Lookup**:
   Open the Retailer Product Lookup sheet located in the folder for the specified retailer in our project dir.
   Each Retailer Product Lookup will include SKU identifier data for matching retailer specific SKUs to Master Product Lookup Master SKUs. Each Retailer's Product Lookup will have Preset Columns with exact values needed to populate the Retailer Template, and Product Lookup columns with Child SKUs and pricing columns needed for calculating promo pricing. 
   Match the previously extracted Master SKUs from the temporary dataset file created in step 1 to the Master SKUs in the associated Retailer Product Lookup sheet.
   Extract and Merge these columns for each Master SKU in our promotion list (found in the temporary dataset):
   All Preset Columns (e.g., product name, retailer SKU, current map. These will vary by retailer product lookup, so be careful to double check your work here).
   Product Lookup Columns (Child SKU, COGS, Vendor Site Price, Vendor Retail Price, Break-even Discount). 
   Master SKU and Product Name is already included from the Master Product Lookup and is not necessary to merge again.
   Merge the extracted columns into the previously created temporary dataset file for each Master SKU.

3. **Confirm Temporary Dataset**:
   Combine data from Master Product Lookup and Retailer Product Lookup is loaded into the temporary dataset file.
   Ensure all SKUs have all neccesary columns with the correct values:
   Master SKU, Child SKU, Marketing Stratgey, Retailer Name, Collection, Launch.
   Preset Columns (e.g., product name, retailer SKU).
   Product Lookup Columns (Child SKU, COGS, Vendor Site Price, Vendor Retail Price, Break-even Discount).

4. **Output Selection Summary**:
   Notify the operator: "Selection complete for \[retailer\_name]. Review the temporary dataset Excel file: \[full\_file\_path\_to\_Temp\_DatasetFile.xlsx]."

5. **Handle Operator Feedback**:
   Await operator response to the temporary dataset Excel file (e.g., approve or modify).
   If changes are requested, update the Excel file directly and resave it under the same name.
   Log all feedback and actions in "Project\_Log.xlsx".
   The Operator may request new products to be added to the promotion, essentially repeating Sections 1-2 until satisfied with the full list of products being included.

**Notes for Testing**
During testing, handle flexible operator instructions (e.g., "best sellers") by mapping to Master Product Lookup data.
Log all interactions in "Project\_Log.xlsx" to support debugging.
If Lookup sheets are missing, notify: "Cannot access \[file\_path]. Please verify or provide alternative path."
If the operator approves the dataset and wishes to save it for reuse in future projects, note that this pre-approved Excel file can be referenced to skip Steps 1-5 in future initiations for the same retailer/products.


**Section 3: Calculating Promo Pricing**

The Agent begins running appropriate code to calculate and set correct values for promo pricing.

Steps for Calculating Pricing

1. **Reference Pricing Instructions**:
   Use the document at "C:\\Users\\MendelMangel\\GNG SALES INC\\VidaLite SharePoint - Documents\\Claude Code\\Retailer Promo Project\\Agent Instructions - Promo Pricing Calculations.md" for detailed pricing logic. Apply the Target Buffer Margin % or Target Promo % Off as specified in the operator’s request to the temporary dataset from Section 2.
2. **Perform Calculations**:
   For each product in the temporary dataset, calculate:
   Promo Site Price.
   Promo Retail Price.
   Promo % Off (when using Workflow A).
   Buffer Margin % (when using Workflow B).
   Use data from Product Lookup Columns (e.g., COGS, Vendor Site Price, Vendor Retail Price).
3. **Update The Temporary Dataset File**:
   Add these calculated values as new columns in the "Dataset" sheet (e.g., "promo\_site\_price", "promo\_retail\_price", "promo\_percent\_off") in the previously created temporary datset.
   Resave the updated Excel file under the same name.
4. **Validate Results**:
   Check if Promo % Off exceeds Break-Even Discount. If true, log in "Project\_Log.xlsx": "Promo % Off \[value] exceeds Break-Even Discount \[value] for SKU \[child\_sku]; flagging for review." Notify operator: "Invalid pricing for \[N] SKUs. Review the updated temporary dataset Excel file: \[full\_file\_path\_to\_Temp\_Dataset\_\[project\_id].xlsx]."
5. **Handle Operator Feedback**:
   Await operator response to the updated temporary dataset Excel file (e.g., approve or adjust target values).
   If changes are requested, re-run calculations, update the Excel file with new columns/values, and resave it under the same name.
   Log all feedback and actions in "Project\_Log.xlsx".
   The Operator may request revised pricing for some or all products until satisfied with the results.

**Notes for Testing**
During testing, handle varying Target Buffer Margin % or Target Promo % Off values.
Log all validation issues in "Project\_Log.xlsx" to support debugging.
If the referenced document is inaccessible, notify: "Cannot access pricing instructions. Please verify path."
If the operator approves the dataset and wishes to save it for reuse in future projects, note that this pre-approved Excel file (now including pricing calculations) can be referenced to skip Sections 2-3 in future initiations for the same retailer/products.


**Section 4: Using Retailer Templates**

The Agent must fill the retailer template with the selected and priced products based on operator approval. reference the detailed instruction .md file for this retailer and ensure all cells and columns are filled correctly per retailer requirements.

Steps for Using Retailer Templates

1. **Review Retailer Template Instructions File**:
   Open the associated retailer template instructions .md file from the Retailer subfolder in the dir. Carefully review instructions for correctly filling each cell or column properly.

2. **Load Retailer Template**:
   Open the correct retailer-specific blank promo template from our project dir.

3. **Fill Template**:
   Use the temporary dataset with columns from Section 2 and Section 3.
   Map Preset Columns (e.g., product name, retailer SKU) and calculated pricing (e.g., Promo Site Price, Promo Retail Price) to the template’s specified columns as per the retailer’s instruction document.
   Fill all other specified cells as per the retailer’s instruction document.

4. **Validate Template**:
   Check for missing or mismatched data. If found, log in "Project\_Log.xlsx": "Missing data for SKU \[child\_sku] in template. Flagging for review." Notify operator: "Validation errors for \[N] SKUs. Review required."

5. **Save Completed Template**:
   Save the filled template as "RetailerName\_Promo\_ProjectID\_Date.xlsx" in the 'Filled Templates' subfolder within the retailer folder.
   Ensure pre-existing blank template formatting is preserved so the file will not be rejected.
   Notify operator: "Template filled for \[retailer\_name]. Review saved file: \[file\_path]."

6. **Handle Operator Feedback**:
   Await operator response (e.g., approve or modify).
   If changes are requested, update the template and resave.
   Log all feedback and actions in "Project\_Log.xlsx".

**Notes for Testing**
During testing, handle varying template column mappings.
Log all validation issues in "Project\_Log.xlsx" to support debugging.
If the template is missing, notify: "Cannot access \[retailer\_name]\_Template.xlsx. Please verify path."

