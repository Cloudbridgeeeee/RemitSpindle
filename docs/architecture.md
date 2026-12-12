# RemitSpindle — proposed AWS architecture

RemitSpindle is planned as accounts receivable SaaS on AWS for distributors receiving bulk payments that cover several invoices. The first release accepts remittance documents, bank transaction exports and open invoice files, and every proposed allocation is approved by finance staff before export.

## Request flow

1. Remittance files
2. Amazon S3
3. Amazon Textract
4. Amazon Bedrock
5. AWS Lambda
6. DynamoDB
7. Staff approval
8. Reconciliation export

## Services

### Amazon S3

**Role:** Store source files

Stores remittance documents, bank transaction exports and open invoice files, encrypted at rest and versioned so every allocation links back to its original source.

### Amazon Textract

**Role:** Extract remittance fields

Extracts invoice references, amounts, dates and deduction lines from PDF remittance advice, including tables and multi-page documents.

### Amazon Bedrock

**Role:** Interpret references and deductions

Interprets inconsistent customer references and free-text deduction notes, proposing which invoice numbers and deduction reasons they most likely refer to.

### AWS Lambda

**Role:** Apply matching rules

Applies amount, tolerance and date rules to rank candidate allocations across open invoices, and routes uncertain payments to the exception queue.

### Amazon DynamoDB

**Role:** Record review state

Records proposed allocations, exception status and every staff approval, adjustment or rejection, with approver and timestamp for the export trail.

### AWS KMS

**Role:** Manage encryption keys

Manages the encryption keys protecting customer remittance files and review records, with key usage logged for audit.

## Principles

- **Suggestions, not postings** — Allocations stay proposals until a finance user approves them.
- **Traceable to source** — Each extracted reference links back to the remittance page it came from.
- **Rules you can read** — Amount and date tolerances are configured by your team and shown on every match.

## Safeguards

- **Staff approve every allocation** — RemitSpindle ranks likely splits. A finance user approves, adjusts or rejects each one before export.
- **Reasons on every match** — Each suggestion shows which references, amounts and dates agreed, and which did not.
- **Uncertainty goes to a person** — Missing references, short payments and competing matches are never resolved automatically.
- **Protected financial data** — Encrypted files, role-based access and a full log of who approved what and when.

## MVP scope

We start with one entity and its existing exports. Your team uploads remittance documents, a bank transaction export and the open invoice file; RemitSpindle proposes allocations and flags exceptions; staff approve and export a reconciliation file for the accounting system.

- Remittance, bank export and open invoice upload
- Reference and deduction extraction
- Ranked split-payment suggestions
- Exception queue with notes
- Approved reconciliation file export
