# Bulk update dynamic content

**Goal:** Update a dynamic content variation across many assets in one request.
**Knak tools used:** `list-assets`, `get-asset` (+ future update tool)
**Author:** Jared Fackrell
**Last tested:** _not yet_
**Status:** 🧪 Needs MCP support — the Knak MCP can't edit dynamic content yet. Shared with Knak as a use case.

## Prompt

```
In Knak, find every asset in the campaign "{{campaign_name}}" that uses dynamic content segmented by {{segmentation}}.

For the "{{segment_value}}" variation, replace "{{old_text}}" with "{{new_text}}".

First show me a table of every asset and block that will change (before → after). Wait for my approval, then make the updates and report the result per asset.
```

## Placeholders

| Placeholder | What to enter | Example |
|---|---|---|
| `{{campaign_name}}` | Campaign to scope to | FY27 Enrollment Nurture |
| `{{segmentation}}` | Marketo segmentation | College |
| `{{segment_value}}` | Segment to change | College of Health |
| `{{old_text}}` / `{{new_text}}` | Content swap | Apply by Jan 1 → Apply by Feb 1 |

## Why this matters

Deadline and program changes currently mean opening each email by hand. This would turn hours of edits into one reviewed request.
