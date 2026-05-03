**Authors:** Dusan Djordjevic and Quin Elson

## Purpose
Invoice extraction is the process by which AI² reads an incoming invoice PDF and pulls out the key data fields (invoice number, vendor, PO number, line items, totals, etc.) so they can be matched against a Purchase Order. This page explains how the system extracts invoices automatically and how an AP team member can verify the extracted data.

## Overview of the Extraction Process
When a new invoice PDF arrives in the system — either through the automated email inbox or via manual upload — AI² performs the following steps:

1. The system retrieves the PDF from the invoice inbox.
2. The system extracts raw text from the PDF using a PDF parsing library.
3. The system passes the extracted text to the AI model with a structured prompt.
4. The AI model returns the extracted data as structured JSON, including: invoice number, vendor name, date, PO number, part number, quantity, unit price, and line total.
5. The system runs a quality check on the extracted data before passing it to the matching stage.

The user does not need to trigger any of these steps manually. Extraction begins automatically as soon as a PDF is received.

## Viewing Extracted Invoice Data
After extraction, the AP team member can review the extracted fields:

1. Log into AI² and navigate to your invoice queue.
2. Click on any invoice in your queue to open the **Review & Match** view.
3. The left side of the screen displays the original PDF.
4. The right side displays the extracted fields in editable form.

## Correcting Extracted Fields
If the AI model misread a field, the AP team member can correct it:

1. Locate the incorrect field in the **Review & Match** view.
2. Click the field to edit it.
3. Type the correct value.
4. Click **Save Corrections**.

All corrections are recorded in the audit log and used to retrain the AI model over time, improving extraction accuracy.

## Quality Score
Each extracted invoice receives a quality score between 0 and 100 based on:

- The presence of required fields (PO number, vendor name, line items)
- The validity of numeric values
- The completeness of line item data

If the quality score falls below the configured threshold (default: 50), the invoice is automatically flagged for human review and routed to the AP team member's queue with a summary of the issues identified.