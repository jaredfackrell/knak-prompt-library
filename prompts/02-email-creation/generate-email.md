# Generate an email

**Goal:** Create a new on-brand email in Knak from a short brief.
**Knak tools used:** `list-brands`, `list-brand-voices`, `list-themes`, `generate-asset`
**Author:** Jared Fackrell
**Last tested:** _not yet_
**Status:** ✅ Works

## Prompt

```
Create a new email in Knak.

- Brand: {{brand_name}}
- Brand voice: {{brand_voice}}
- Theme: {{theme}}
- Campaign/folder: {{campaign_name}}
- Audience: {{audience}}
- Goal: {{goal}}
- Key message: {{key_message}}
- CTA text and URL: {{cta_text}} → {{cta_url}}
- Subject line ideas: give me 3

Before generating, confirm the brand, voice, and theme IDs you'll use. After generating, give me the asset ID and a preview link.
```

## Placeholders

| Placeholder | What to enter | Example |
|---|---|---|
| `{{audience}}` | Who it's for (no student names) | Prospective nursing students |
| `{{goal}}` | What the reader should do | Start an application |
| `{{cta_url}}` | Destination link | https://www.wgu.edu/... |

## Tips / gotchas

- Ask for the IDs first so Claude doesn't guess the wrong theme.
