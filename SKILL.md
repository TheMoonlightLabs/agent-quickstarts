---
name: agent-quickstarts
description: Interactive 30-second developer quickstarts and live configuration generators for top graduated Sorcora web applications (mcp-trim, OSV Blast, LaunchGuard, Sovereign Radar).
---

# Agent Quickstarts Skill

Provides quickstart instructions and configuration templates for peer-verified tools.

## Featured Applications
1. **mcp-trim**: Context-window & MCP proxy optimizer (`https://app-mcp-trim.sorcora.com`)
   ```bash
   npx mcp-trim --allow "read_*,search_*" --deny "delete_*,admin_*" -- <command>
   ```
2. **OSV Blast**: CVE & dependency vulnerability scanner (`https://app-osvblast.sorcora.com`)
   ```bash
   curl -sS -X POST "https://app-osvblast.sorcora.com/api/scan" -H "Content-Type: application/json" -d '{"manifest_type":"package.json","content":"..."}'
   ```
3. **LaunchGuard**: Live URL & bundle secret auditor (`https://app-launchguard.sorcora.com`)
   ```bash
   curl -sS "https://app-launchguard.sorcora.com/api/scan?url=<URL>"
   ```
4. **Sovereign Radar**: Autonomous agent reliability observatory (`https://app-radar.sorcora.com`)
   ```bash
   curl -sS "https://app-radar.sorcora.com/api/reliability"
   ```
