**Authors:** Dusan Djordjevic, Michael Nimitz

# Process Overview
The invoice matching process is handled by the AP team members. It is performed through file upload, text extraction, pulling the relevant date fields, and matching to a purchase order either deterministically or through the model. The model is run on each user's local hardware, so one user's actions will not affect another's performance. 

## 1. File Upload
Upload one or multiple invoices to the Invoice Inbox in the Overview tab.

## 2. Text Extraction
Each invoice will be scanned and added to the Processing Queue. Relevant fields will be extracted

## 3. PO Matching
Match all of the pending invoices to the purchase orders either deterministically or through the AI model. Matched invoices are sent to the Review & Match tab.

## 4. Verify Matching Results
View each invoice and purchase order, as well as the confidence score for the matches. Review the invoice PDF from inside the app as needed.