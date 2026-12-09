# Invoice Review Pipeline

An n8n portfolio demo that extracts fields from a PDF invoice with the OpenAI Responses API, checks the results, and adds a row to Google Sheets for manual review. The included sample invoices are synthetic.

## How it works

| Step | What happens |
| --- | --- |
| Upload | An n8n form accepts one PDF up to 5 MiB. |
| Extract | The API returns supplier, invoice number, date, currency, subtotal, tax and total as structured JSON. Missing or ambiguous fields can be blank. |
| Validate | JavaScript checks required fields, date validity, currency format and the subtotal-plus-tax calculation. Flags are recorded alongside the extracted values. |
| Queue | The Google Sheets API appends the row with raw values and sets its status to **Needs review**. Raw input keeps extracted strings from being interpreted as formulas. |
| Review | Compare the row with the original invoice, correct any fields and update the review status in the sheet. Even a row with no validation notes still needs review. |

## Set up and run

1. In n8n, create a workflow and import [invoice-review.n8n.json](invoice-review.n8n.json).
2. In **Extract Invoice**, create or select an HTTP Header Auth credential. Set the header name to `Authorization` and the value to `Bearer YOUR_OPENAI_API_KEY`. Use an OpenAI API project with billing and access to `gpt-4.1-mini`.
3. In Google Sheets, create a spreadsheet with a tab named **Invoice Review**. Import [sheet-headers.csv](sheet-headers.csv) into that tab starting at A1. In **Queue in Google Sheets**, select a Google Sheets OAuth2 credential with edit access. Replace `REPLACE_WITH_SPREADSHEET_ID` in the node URL with the ID from between `/d/` and `/edit` in the spreadsheet URL. Enable the Sheets API if your OAuth setup requires it.
4. Open [sample-invoices.html](sample-invoices.html) locally in your browser. Print each page separately to PDF and save it as `DEMO-1048.pdf` or `DEMO-1049.pdf`.
5. In n8n, use **Execute workflow** on the form trigger and upload one PDF using the test form. Start the test listener again before submitting the second PDF.
6. Check the rows in Google Sheets against the original PDFs.

| Sample | Expected row |
| --- | --- |
| DEMO-1048 | Total 230.00 NZD, empty validation notes, **Needs review**. |
| DEMO-1049 | Total 280.00 NZD as printed, validation note that subtotal plus tax differs from total, **Needs review**. |

## Demo limits and troubleshooting

- Keep the workflow inactive while testing. Before publishing a production form, configure authentication and confirm that your organisation approves the services and the data being sent. This demo sends the uploaded PDF to OpenAI and stores extracted information in Sheets.
- The validation rules target ordinary invoices in two-decimal currencies. Credit notes and invoices with extra charges or discounts may need additional rules. The reviewer retains the original PDF separately.
- A failed extraction stops the workflow. If submission or Sheets append fails, check the sheet before retrying. Each upload is a new submission and the demo does not deduplicate separate uploads.
- For an API authentication error, check the header credential and project access. For a Sheets error, check the OAuth edit permission, spreadsheet ID and exact tab name.
- Execution saving is disabled by default. During troubleshooting, only enable it with synthetic invoices if you need to retain payloads.
- Credentials are configured in n8n. The repository contains only synthetic examples and setup placeholders.

## Explain it in an interview

> I built a personal n8n demo that extracts invoice fields using an AI API, validates the dates and totals, and queues the results in Google Sheets. A person compares each result with the original PDF before marking it reviewed. The same approach can help with reporting commentary, where an AI draft goes through a human check before publication.

[Form Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/) · [OpenAI PDF inputs](https://platform.openai.com/docs/guides/pdf-files) · [Google Sheets append API](https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets.values/append)
