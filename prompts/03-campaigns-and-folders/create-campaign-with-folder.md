# Create a campaign and folder

**Goal:** Set up a new Knak campaign and folder using team naming conventions.
**Knak tools used:** `list-campaigns`, `create-folder`, `create-campaign`
**Author:** Jared Fackrell
**Last tested:** _not yet_
**Status:** ✅ Works

## Prompt

```
In Knak, check whether a campaign named "{{campaign_name}}" already exists. If not, create a folder "{{folder_name}}" under "{{parent_folder}}" and then create the campaign "{{campaign_name}}" in it. Confirm with me before creating anything, then return the new IDs.
```

## Placeholders

| Placeholder | What to enter | Example |
|---|---|---|
| `{{campaign_name}}` | Campaign name | FY27 – Term Start – Feb |
| `{{folder_name}}` | New folder | Term Start |
| `{{parent_folder}}` | Existing parent folder | FY27 |
