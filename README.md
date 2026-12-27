# Free n8n Workflow: Freight Rate Confirmation Intake & Validation

This is the free Freight360 rate-confirmation intake and validation n8n workflow referenced in the tutorial video.

- **Direct JSON download (no login or payment required):** [template_01_rate_con_intake_validation_rev2.json](https://raw.githubusercontent.com/zakmac89-lang/n8n-freight-rate-con-intake/main/template_01_rate_con_intake_validation_rev2.json)

## What it does

- Watches a Gmail label for incoming rate-confirmation PDFs (or runs via the built-in Manual Test Trigger with synthetic sample data).
- Extracts text from digital PDFs and parses/validates key load and rate fields (load number, carrier, MC/DOT, pickup/delivery, linehaul, fuel, and total rate).
- Logs clean loads to a Google Sheet and routes incomplete, mismatched, or unreadable/scanned files to an exceptions path for human review.

## How to import into n8n

1. Download `template_01_rate_con_intake_validation_rev2.json` from this repository.
2. In n8n, open a new workflow, click the **⋯** menu, and select **Import from File**.
3. Run the **Manual Test Trigger** first to verify the flow, then connect your own Gmail and Google Sheets credentials and replace the placeholder sheet ID and email fields.

## Scope note

This repository includes only the single free rate-confirmation intake and validation workflow JSON. The separate paid kit contains additional workflows, templates, and setup materials that are not included here.
