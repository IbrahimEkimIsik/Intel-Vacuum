# Intel Vacuum

A Claude Code skill that turns natural language into threat intelligence queries against the [Rosti](https://rosti.io) platform — search reports, pull IOCs, and export to Excel, all from your terminal.

## What it does

- Search threat intel reports by actor, malware family, or topic
- List IOCs from any report in a clean table
- Export IOCs from multiple reports to a single `.xlsx` file
- Works with any query: `Lazarus 2026`, `Scattered Spider ransomware`, `LummaC2 infrastructure`, etc.

## Requirements

- [Claude Code](https://claude.ai/code) installed and running
- A [Rosti](https://rosti.io) account with API access
- The Rosti MCP server configured in Claude Code

## Setup

### 1. Install the Rosti MCP server

The skill depends on the Rosti MCP server. Add it to your Claude Code MCP config:

```json
{
  "mcpServers": {
    "rosti": {
      "command": "uvx",
      "args": ["rosti-mcp"],
      "env": {
        "ROSTI_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

You can edit this file via Claude Code settings or directly at:
- **Mac/Linux:** `~/.claude/settings.json`
- **Windows:** `%USERPROFILE%\.claude\settings.json`

Get your API key from your Rosti account dashboard.

### 2. Install the skill

Copy the `intel-vacuum/` folder into your Claude Code skills directory:

**Mac/Linux:**
```bash
mkdir -p ~/.claude/skills
cp -r intel-vacuum ~/.claude/skills/
```

**Windows (Git Bash):**
```bash
mkdir -p ~/.claude/skills
cp -r intel-vacuum ~/.claude/skills/
```

### 3. Restart Claude Code

The skill will be available as `/intel-vacuum` after restarting.

## Usage

```
/intel-vacuum <natural language query>
```

### Examples

```
/intel-vacuum give me Lazarus 2026 intel reports
/intel-vacuum last 10 Scattered Spider reports
/intel-vacuum LummaC2 IOCs from the last 3 months
/intel-vacuum export Cobalt Strike reports to cobalt.xlsx
```

### Output formats

**Reports** are returned as a markdown table:

| # | Date | Title | Source | IOCs | URL |
|---|------|--------|--------|------|-----|

**IOCs** are returned as a markdown table:

| Type | Value | Comment | Risk | Category | Date |
|------|-------|---------|------|----------|------|

**Excel export** saves a `.xlsx` with one sheet per report, confirmed with an IOC count summary.

## Available MCP tools

The skill uses these Rosti MCP tools under the hood:

| Tool | Purpose |
|------|---------|
| `search_reports` | Search reports by keyword/actor/malware |
| `get_reports` | List recent reports |
| `get_report` | Fetch a single report by ID |
| `search_iocs` | Search IOCs across the platform |
| `get_iocs` | Get IOCs from a specific report |
| `get_sources` | List available intel sources |
| `export_iocs_to_excel` | Export IOCs from multiple reports to `.xlsx` |
| `export_iocs_to_csv` | Export IOCs to `.csv` |
| `export_iocs_to_json` | Export IOCs to `.json` |

## License

MIT
