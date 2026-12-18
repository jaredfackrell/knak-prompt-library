# Asset QA check

**Goal:** Review an email before it goes to Marketo.
**Knak tools used:** `get-asset`, `get-asset-preview`
**Author:** Jared Fackrell
**Last tested:** _not yet_
**Status:** ✅ Works

## Prompt

```
Pull Knak asset {{asset_id_or_name}} and its preview. Check it for:
- Typos and grammar
- Broken or placeholder links (e.g. "#", "example.com")
- Missing alt text on images
- Missing or unclear CTA
- Tone that doesn't match the {{brand_voice}} voice
- Leftover template/lorem ipsum text

Give me a pass/fail list, then the specific fixes.
```

## Placeholders

| Placeholder | What to enter | Example |
|---|---|---|
| `{{asset_id_or_name}}` | Asset ID or exact name | 123456 |
| `{{brand_voice}}` | Voice to check against | WGU Standard |
