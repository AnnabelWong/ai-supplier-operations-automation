# ai-supplier-operations-automation
AI-powered supplier operations automation, SLA management and operational analytics using n8n, Claude AI and Looker Studio.


# AI-Powered Supplier Operations Automation

An n8n project for supplier issue intake, case management, SLA monitoring, and operational reporting.

The project combines AI-assisted information extraction with rule-based validation and prioritization to turn supplier submissions into structured, trackable cases.

## Workflow Overview

| Workflow | Purpose |
|---|---|
| `supplier-intake-sanitized.json` | Collect supplier issues, extract information with Claude, validate order and SKU references, assess priority, and calculate SLA deadlines. |
| `supplier-case-management-sanitized.json` | Record first responses and resolutions, and manage SLA pauses and resumptions. |
| `sla-monitoring-sanitized.json` | Periodically check cases and update SLA statuses when they change. |
| `supplier-operations-kpi-dashboard-sanitized.json` | Calculate operational KPIs and synchronize summaries and case details to Google Sheets. |

## How It Works

1. A supplier submits an issue through an n8n form.
2. Claude extracts the issue summary, supplier intent, order IDs, and supplier SKUs.
3. The workflow checks submitted identifiers against reference data.
4. Business rules assign a priority and identify cases requiring human review.
5. SLA deadlines are calculated using working days and a holiday calendar.
6. Case management workflows record progress and update SLA status.
7. Reporting workflows prepare data for operational dashboards.

AI supports information extraction and assessment of information requirements. Priority thresholds, reference-data validation, and SLA calculations are handled by explicit rules.

## Features

- Structured supplier issue intake
- AI-assisted issue summaries and identifier extraction
- Order and SKU validation
- Rule-based priority assessment
- Human-review flags for incomplete or uncertain cases
- Business-day SLA calculation
- First-response and resolution tracking
- Resolution SLA pause and resume handling
- Google Sheets reporting for dashboard use

The acknowledgement step currently simulates sending a confirmation. It does not send an email.

## Reporting

The reporting workflow produces:

- Total, open, and resolved case counts
- Resolution rate
- First-response and resolution SLA compliance
- Overdue resolution case counts
- Average first-response and resolution times
- Case-level reporting data

Google Sheets serves as the reporting output and can be connected to Looker Studio. A Looker Studio report is not included in these workflow exports.

## Setup

1. Import the four JSON files into an n8n environment that supports their node versions.
2. Create or connect the required n8n Data Tables:
   - `order_master`
   - `sku_mapping`
   - `holiday_calendar`
   - `case_tracker`
3. Re-select the appropriate table in every Data Table node. All four workflows must use the same `case_tracker` table.
4. Configure the Anthropic model connection and select an available compatible model.
5. Connect Google Sheets and select the target spreadsheet and its `KPI Summary` and `Case Details` worksheets.
6. Confirm the new form URLs and test the workflows before activating them.

Data Table records, external credentials, and dashboard resources are not included.

## Default SLA Rules

The intake workflow uses:

- Time zone: `Europe/Berlin`
- First-response deadline: 2 working days
- Resolution deadline: 3 working days
- Deadline time: 18:00
- Weekends and dates in the holiday calendar excluded from working days

Review these settings against your own operational requirements.

## Sanitization and Validation

These exports have been sanitized for sharing. Credential references, private resource IDs, cached resource URLs, instance metadata, original webhook identifiers, and pinned test data have been removed or cleared.

The original workflow code, field mappings, node names, and connections have been preserved.

Static validation confirmed:

- Valid JSON in all four files
- 49 nodes and 48 connections retained
- Connection endpoints and named node references resolve
- Code and non-sanitized parameters remain unchanged

The sanitized copies have not been imported or executed in a fresh n8n environment. External dependencies must be configured before use.

## Known Limitation

The intake form uses the field label `Affected Order IDs /Supplier SKUs`, while the Information Extractor expression references `Affected Order IDs / Supplier SKUs`.

Align these labels before running the workflow so the submitted identifiers are passed to the extractor correctly.
