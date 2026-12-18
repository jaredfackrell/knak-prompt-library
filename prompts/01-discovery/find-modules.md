# Find modules

**Goal:** Find existing Knak modules for a content need.
**Knak tools used:** `search-modules`, `get-module-by-name`
**Author:** Jared Fackrell
**Last tested:** _not yet_
**Status:** ✅ Works

## Prompt

```
Search Knak modules for "{{keyword}}" in the {{brand_name}} brand. List the top matches with name, ID, and a one-line description. Then show full details for the best match.
```

## Placeholders

| Placeholder | What to enter | Example |
|---|---|---|
| `{{keyword}}` | What the module is for | hero banner, CTA, footer |
| `{{brand_name}}` | Brand | WGU |
