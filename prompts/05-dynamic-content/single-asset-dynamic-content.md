# Update dynamic content in one asset

**Goal:** Change one segment's content in a single email.
**Knak tools used:** `get-asset` (+ future update tool)
**Author:** Jared Fackrell
**Last tested:** _not yet_
**Status:** 🧪 Needs MCP support

## Prompt

```
Open Knak asset {{asset_id_or_name}}. List its dynamic content blocks and the segments each uses. In the "{{block_name}}" block, update the "{{segment_value}}" variation to:

{{new_content}}

Show me the before/after and wait for approval before saving.
```

## Placeholders

| Placeholder | What to enter | Example |
|---|---|---|
| `{{asset_id_or_name}}` | Asset | 123456 |
| `{{block_name}}` | Block to change | Hero |
| `{{segment_value}}` | Segment | Default |
| `{{new_content}}` | New copy | — |
