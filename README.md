# Application Review Workflow — Excel Portfolio Project

**Author:** Jo-Ann De Gracia
**LinkedIn:** https://linkedin.com/in/jo-ann-de-gracia-6b40b9b1

## Problem
Team received Salesforce exports of Skills Assessment applications in Preparation status with no visibility into how long each had been open. No prioritisation logic meant oldest applications risked missing outreach windows, creating compliance exposure and reputational risk.

## Solution
Built a self-initiated multi-tab Excel workbook that:
- Pulls raw Salesforce data via cross-sheet references — source data never altered
- Uses VLOOKUP to pull country-specific documentation requirements and priority flags automatically
- Uses DATEDIF to calculate days open between submission date and date actioned
- Uses nested IF logic to classify each application into a priority tier and generate required action
- Uses an Action Complete dropdown to suppress flagging for closed applications
- Tracks Current Status and Quality Checked Date as an independent audit trail

## Result
- Approximately 50% reduction in daily processing time
- All decision-relevant information visible in one view — no need to open individual Salesforce records
- Independent QA trail eliminated recurring reputational risk from undetected Salesforce update errors

## Tools
Excel — VLOOKUP, DATEDIF, nested IF, IFERROR, COUNTIF, conditional formatting, data validation, cross-sheet references, multi-tab architecture

## File
Open JoAnn_Portfolio_ApplicationReview_v2.xlsx directly in Excel or Google Sheets.
