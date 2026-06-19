# AGENTS.md
# Auto-maintained by Project Brain. Do not edit manually.
# Last updated: 2026-06-19 11:10 UTC by maneesh-kumar-thakur <maneeshkumar.thakur@gmail.com>

## Instructions for AI Agents
# Follow these steps before modifying ANY file in this repository:
#
# 1. Call MCP tool: get_context(file="<path of file you are about to change>")
#    This returns constraints, failures, business rules, and decisions specific
#    to that file. Read them before writing a single line.
#
# 2. Do NOT violate any [HIGH] severity constraint without explicit
#    developer approval.
#
# 3. If you discover new constraints or decisions during your session,
#    call MCP tool: record_memory(...) to capture them immediately.
#
# MCP server name: project-brain
# Available tools: get_context, get_file_context, get_business_rules,
#                  get_decisions, get_constraints, get_failures,
#                  record_memory, get_status


## Intent — Why these features exist

- 💡 To pre-cache application logos for improved performance during runtime.
  > Feature: Logo initialization and caching
  > Files: init_logos.py
  > Source: init_logos.py
  > Captured: 2026-06-19
