---
name: intel-vacuum
description: Intel Vacuum — query the Rosti threat intelligence platform. Usage: /intel-vacuum <natural language query>
---

The user is querying the Rosti threat intelligence platform via Intel Vacuum. Their query is: $ARGUMENTS

Use the available Rosti MCP tools (search_reports, get_reports, get_report, search_iocs, get_iocs, get_sources, export_iocs_to_excel, etc.) to answer the query. Never run Python scripts directly — always use the MCP tools.

When listing reports, always present results as a markdown table with columns: # | Date | Title | Source | IOCs | URL
When listing IOCs, present as a table with columns: Type | Value | Comment | Risk | Category | Date
Be concise and focus on the data.

## Excel Export

If the user asks to export, download, or save results to Excel (or any file):
1. Collect the relevant report IDs from your search results.
2. Call export_iocs_to_excel with those report IDs and the filename the user specified (default: "rosti_export.xlsx").
3. Confirm the export with a summary table showing # of IOCs per report and total IOC count.
