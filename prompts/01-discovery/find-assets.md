# Find assets

**Goal:** Locate existing emails/assets by name, campaign, or date.
**Knak tools used:** `list-assets`, `list-campaigns`, `get-asset`
**Author:** Jared Fackrell
**Last tested:** _not yet_
**Status:** ✅ Works

## Prompt

```
In Knak, find assets whose name contains "{{search_term}}" in the campaign "{{campaign_name}}" (if blank, search all campaigns). List name, ID, type, campaign, and last updated date, newest first.
```

## Placeholders

| Placeholder | What to enter | Example |
|---|---|---|
| `{{search_term}}` | Part of the asset name | Term Start |
| `{{campaign_name}}` | Optional campaign filter | 2027 Enrollment |
