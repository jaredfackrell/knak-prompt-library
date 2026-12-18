# Knak Prompt Library

Shared, tested prompts for using Claude with the **Knak MCP** at WGU. Copy a prompt, fill in the `{{placeholders}}`, and run it.

## Quick start

1. Make sure the Knak connector is enabled in Claude.
2. Browse `prompts/` and open the prompt that fits your task.
3. Copy the text in the **Prompt** block, replace every `{{placeholder}}`, and paste it into Claude.
4. Check the output before anything goes live.

## Folders

| Folder | Use it for |
|---|---|
| `prompts/01-discovery` | Finding brands, themes, modules, assets, campaigns |
| `prompts/02-email-creation` | Generating new emails/assets |
| `prompts/03-campaigns-and-folders` | Organizing work in Knak |
| `prompts/04-review-and-qa` | Previewing and checking assets |
| `prompts/05-dynamic-content` | Dynamic content use cases (some need future MCP support) |

## Knak MCP tools (reference)

`list-brands` · `list-brand-voices` · `list-themes` · `list-color-kits` · `list-font-kits` · `search-modules` · `get-module-by-name` · `list-assets` · `get-asset` · `get-asset-preview` · `generate-asset` · `list-campaigns` · `create-campaign` · `create-folder`

## Rules

- **No student data.** Never put student names, IDs, or other PII/FERPA-protected info in a prompt.
- **Review before launch.** Claude-generated content gets a human check before it's sent.
- **Use the template.** New prompts follow [`TEMPLATE.md`](TEMPLATE.md).

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md).

**Maintainer:** Jared Fackrell (Marketing Automation)
