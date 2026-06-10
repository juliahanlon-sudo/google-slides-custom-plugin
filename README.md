# Google Slides Custom Plugin

A Claude Code plugin for creating custom Salesforce-branded Google Slides presentations.

## Overview

This plugin provides MCP tools and skills for generating presentation slides with Salesforce branding, data integration, and automated formatting.

## Features

- **Project Brief Slides**: Generate project brief slides with building portfolio data
- **Google Slides API Integration**: Direct manipulation of slides via Google Slides API
- **Data Integration**: Pull data from Google Sheets (OccCap, Master File)
- **Automated Formatting**: Salesforce color scheme, fonts, and layout standards

## Structure

```
.
├── .claude-plugin/     # Plugin metadata
│   └── plugin.json
├── server/             # MCP server implementation
│   └── slides_server.py
├── skills/             # Claude Code skills
│   └── sf-general-deck/
│       └── skill.md
└── .mcp.json          # MCP server configuration
```

## Installation

This plugin is designed to work within the Claude Code ecosystem. Place it in your `~/.claude/plugins/` directory structure.

## Usage

Invoke via Claude Code skills:
- `/create_project_brief_slide` - Create a project brief slide for a city

## Requirements

- Claude Code
- Google Workspace access
- Authentication via MCP adaptor

## Author

Julia Hanlon

## Version

1.2.0
