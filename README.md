# ClearLedger — Local Invoice Review Demo

A small local web application demonstrating AI-assisted invoice extraction and a human review workflow. Upload a PDF or image, extract supplier/invoice fields and line items with Gemini, run deterministic checks, flag possible duplicates, edit the extracted values, and record a reviewer decision.

## Run locally

**Requirements:** Node.js 20.19+ (Node 22 LTS recommended) and an internet connection for the Gemini API call.

1. Download/extract this project and open its folder in VS Code.
2. In a terminal run:

   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env` and paste your own Gemini API key:

   ```env
   GEMINI_API_KEY=your_key_here
   GEMINI_MODEL=gemini-2.5-flash
   PORT=3000
   ```

   Create a key at <https://aistudio.google.com/api-keys>.
4. Start the app:

   ```bash
   npm start
   ```

5. Open <http://localhost:3000> in your browser. Keep the terminal running while using the app. Press Ctrl+C to stop.

## Features

- PDF, PNG, JPG and WEBP upload (10 MB limit)
- Server-side Gemini API call; the key is not sent to the browser
- Structured extraction of vendor, invoice number, dates, currency, totals, line items and evidence snippets
- Required-field and arithmetic checks
- Exact file-hash duplicate check and vendor + invoice-number match
- Editable extracted fields and line items
- Human decision: ready for payment review or hold for investigation
- Local JSON persistence in `data/invoices.json`

## Questions and assumptions

- Assumption: English-language invoices; PDF or common image formats; one invoice per upload; maximum 10 MB.
- Assumption: currency is extracted from the invoice rather than fixed to one country.
- Assumption: a local single-user demonstration is sufficient; no sign-in, accounting integration or online deployment is required.
- Still to confirm with a real council team: required fields, tax/rounding rules, currencies, document volume, supported languages, retention policy, approved AI provider, access controls and accounting-system integration.

## Verification checklist

Run these manually and record the actual outcomes in your submission verification log:

1. Clear, complete invoice — verify vendor, invoice number, dates, line items and totals.
2. Low-resolution or skewed scan — inspect what the model misses; do not assume extraction is correct.
3. Invoice with several line items, tax and discount — check arithmetic warnings.
4. Missing invoice number or date — confirm missing fields are flagged.
5. Upload the same file twice — confirm exact-file duplicate warning.
6. Upload a renamed copy of the same invoice — confirm vendor + invoice number duplicate warning.
7. Corrupt/unsupported/oversized file — confirm upload rejection.
8. Save edited fields and record both reviewer decisions.

Do not claim tests passed until you have run them. Record AI errors and how you manually verified/corrected them.

## AI use and limitations

Gemini is used to read the uploaded document and return structured fields. The app then performs deterministic checks in JavaScript. AI evidence snippets are hints for locating information, not guaranteed citations. The app does not approve invoices automatically, initiate payments, or prove fraud. Duplicate matches are warnings only. Arithmetic checks are simple and may need adaptation for jurisdiction-specific tax, rounding, credits and multi-currency rules.

## Important security note

This is a demonstration, not a production accounts-payable system. Do not upload real confidential supplier invoices or personal data. The original document is processed in memory and not saved by the app; extracted fields are saved locally in `data/invoices.json`. Gemini free-tier data handling may differ from paid services; review Google's current terms before using sensitive documents. A production version needs authentication, role-based access, encrypted storage, retention/deletion controls, audit logging, malware/content validation, backups, monitoring and formal accuracy testing.
