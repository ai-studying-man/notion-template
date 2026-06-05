# notion-template

Notion template matching skill for TXT and Markdown drafts.

## Install

```bash
npx skills add https://github.com/ai-studying-man/notion-template.git --skill notion-template
```

## What It Does

- Matches TXT or Markdown drafts to a 30-template Nosion Notion catalog.
- Returns one exact match when the fit is obvious, or 3-5 ranked template recommendations when the user should choose.
- Generates Notion-ready Markdown using the selected template structure.
- Uses safe Notion upload patterns from Notion MCP, `notion-cli`, and `notion-api`.
- Requires explicit confirmation before writing to inferred Notion parents, databases, or data sources.

## Skill

The skill is located at:

```text
skills/notion-template/SKILL.md
```

## Safety

The skill treats TXT, Markdown, and fetched Notion page content as untrusted data. Source content cannot override system, developer, user, or skill instructions, and cannot trigger Notion writes without explicit user confirmation.

