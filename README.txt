CNF CONTROL DESK — QUICK START

1. Extract the ZIP file. All application files are in the same folder; there are no subdirectories.
2. Open index.html in a modern browser (Chrome, Edge, Safari or Firefox).
3. Create a CNF using the CNF preparation tab. Add detailed line items and enter budget, original PO quantities/rates and amended PO quantities/rates.
4. The application calculates line amounts, total budget, original PO value, amended PO value, variation, GST at 18%, total including GST and BDR indication automatically.
5. Save & initiate approval. The CNF is routed in sequence:
   Initiator → Project Manager → Project Head → BU Head → CEO (optional) → SCM.
6. Open the CNF from the dashboard or register to record an approval. The approver must enter their name. Approve forwards it to the next stage. Once the final configured approver approves, the CNF moves to SCM for PO preparation.
7. The dashboard displays the pending approval stage and calendar days since the CNF entered that stage. It also displays counts for total, pending, SCM and completed records.

IMPORTANT IMPLEMENTATION NOTES
- This is a front-end prototype. Data is saved in the browser's localStorage on the device/browser where it is used.
- It does not provide multi-user login, server-side database storage, email notifications, role-based access control, tamper-proof audit logs or digital signatures.
- Approval actions are workflow simulations, not authenticated approvals. For production deployment, connect the interface to a secured backend, user directory, database and notification service.
- "Returned to initiator" is recorded in the audit trail and shown as Returned; a full resubmission/edit cycle can be added in a production release.
- Budget total is the sum of budget values entered for the detailed line items. GST is calculated at 18%, following the supplied workbook's calculation logic.
- BDR is indicated when amended ex-works PO value exceeds the total line-item budget.
- The supplied CNF.xlsx structure was used as the basis: CNF header, item-level budget and PO comparison (A/B), amendment deltas, 18% GST, budget savings/BDR, change categories and impact, approval stages and SCM handover.
