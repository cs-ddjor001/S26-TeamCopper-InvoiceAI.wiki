**Author:** Quin Elson

**Author:** Quin Elson

## Purpose
Invoices that arrive in AI² must be assigned to a specific AP team member who is responsible for reviewing and completing them. Assignment can happen automatically based on routing rules, or manually by the Administrator. This page explains both methods.

## Automatic Assignment
When an incoming invoice matches a vendor that has been seen previously, AI² automatically routes it to the AP team member assigned to that vendor.

The automatic assignment process works as follows:

1. A new invoice is received and extracted.
2. The system checks the vendor name against existing routing rules.
3. If a routing rule exists for that vendor, the invoice is placed in the assigned AP team member's queue.
4. The AP team member receives a push notification that a new invoice is in their queue.

No user action is required for automatic assignment.

## Manual Assignment by the Administrator
For invoices from new vendors, or when the Administrator needs to override the default routing, invoices can be assigned manually:

1. Log into AI² as an Administrator.
2. Navigate to the **Administrator Page**.
3. Open the **Unassigned Invoices** queue.
4. Click on the invoice you want to assign.
5. Click the **Assign** button.
6. Select the AP team member from the dropdown list.
7. Click **Confirm Assignment**.

The selected AP team member will receive a push notification confirming the new invoice in their queue.

## Reassigning an Invoice
If an AP team member is out of office or workload needs to be rebalanced, the Administrator can reassign existing invoices:

1. Navigate to the **Administrator Page**.
2. Open the queue of the AP team member whose invoices need to be reassigned.
3. Select one or more invoices using the checkboxes.
4. Click **Reassign Selected**.
5. Choose the new AP team member from the dropdown list.
6. Click **Confirm**.

When reassignment is performed at the vendor level, all current and future invoices from that vendor are routed to the newly assigned AP team member.

## Configuring Routing Rules
To set up the rules that drive automatic assignment, see the **Admin Configuration Dashboard** section of the [Administrator Page](https://github.com/cs-ddjor001/S26-TeamCopper-InvoiceAI/wiki/Administrator-Page).