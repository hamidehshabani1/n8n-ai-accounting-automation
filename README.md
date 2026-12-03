# AI-Powered Accounting & Invoice Auditing Automation (n8n + Gemini)

An automated end-to-end invoice processing and auditing workflow built with **n8n** and **Google Gemini (`gemini-3.5-flash-lite`)**. This pipeline accepts invoices in both **Image** (`.jpg`, `.png`) and **PDF** formats via a web form, extracts structured financial data using multimodal AI, applies automated business audit rules, and exports clean accounting records to CSV.

## Architecture & Workflow

```text
[Form Trigger] ──► [If: MIME Type Check]
                        ├──► (Image) ──► [Gemini: Analyze Image]    ───┐
                        └──► (PDF)   ──► [Gemini: Analyze Document] ───┴──► [JS Audit Engine] ──► [Export to CSV]
