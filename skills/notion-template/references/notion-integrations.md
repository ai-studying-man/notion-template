# Notion CLI and API Integration Rules

These rules adapt the installed `notion-cli` and `notion-api` skills for `notion-template`.

## Preferred Order

1. Use the local Notion MCP connector when it can safely create, update, fetch, or verify the target.
2. Use `ntn` CLI patterns when the task benefits from self-documenting CLI help, Markdown page create/update, file uploads, or target discovery.
3. Use direct REST API patterns only when MCP/CLI cannot express the operation.

## Notion CLI Rules

- Check `NOTION_API_TOKEN` first. Do not echo or log it.
- Do not guess CLI syntax. Run one of these first:
  - `ntn <command> --help`
  - `ntn api ls`
  - `ntn api <path> --help`
  - `ntn api <path> --docs`
  - `ntn api <path> --spec`
- Prefer `ntn pages get <page-id>` for reading a page as Markdown.
- Prefer `ntn pages create` or `ntn pages update` for Markdown page content when MCP is unavailable.
- Show a dry-run preview before write commands: title, selected template, target, main headings, and whether content is create/update/replace.

## Notion REST API Rules

- Use `https://api.notion.com` as the base URL.
- Use `Notion-Version: 2025-09-03` for raw REST requests unless the user or official docs require a different version.
- Never display, log, or persist `NOTION_API_TOKEN`; send it only as the bearer token.
- Verify auth with `/v1/users/me` when using REST and the token state is uncertain.
- Respect rate limits: average 3 requests per second; on HTTP 429, honor `Retry-After` and use backoff.
- Respect request limits: 100 block children per append request, 1000 block elements per payload, and 500KB maximum payload size.
- Handle pagination until `has_more` is false.
- Fetch current state before updates.
- For databases, fetch schema/data source details first and preserve exact property names.
- Prefer `data_source_id` for API 2025-09-03+ database writes when a data source is present.

## Confirmation Rules

Ask for explicit confirmation before:
- creating pages in a shared parent, database, or data source
- updating or replacing existing page content
- archiving/deleting pages or blocks
- modifying database schemas
- running batch operations

For a logical group of related writes, one confirmation is enough if the preview lists every target and action.

## Verification Rules

After a write:
1. Fetch the created or updated page.
2. Confirm the title.
3. Confirm selected template headings.
4. Confirm at least three distinctive facts from the original source content.
5. Return the URL and note any missing or delayed Notion template/application behavior.
