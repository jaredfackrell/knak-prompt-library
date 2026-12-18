# Brand and theme inventory

**Goal:** See which brands, voices, themes, color kits, and font kits are available before building.
**Knak tools used:** `list-brands`, `list-brand-voices`, `list-themes`, `list-color-kits`, `list-font-kits`
**Author:** Jared Fackrell
**Last tested:** _not yet_
**Status:** ✅ Works

## Prompt

```
Using Knak, list every brand we have. For {{brand_name}}, also list its brand voices, themes, color kits, and font kits. Return it as a short table per category with names and IDs.
```

## Placeholders

| Placeholder | What to enter | Example |
|---|---|---|
| `{{brand_name}}` | Brand to drill into | WGU |

## Expected result

Tables of brand assets with IDs you can reuse in other prompts.
