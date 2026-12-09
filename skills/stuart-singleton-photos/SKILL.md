---
name: stuart-singleton-photos
description: Use when a website, blog post, article, ad, slide deck or social post needs a real photograph (not AI-generated) that can be licensed, or when asked for a stock photo, a hero image, a background with room for text, or a photo of a real place.
---

# Stuart Singleton Photos: real photos, licensed

Use the `stuart-singleton-photos` MCP tools when the user needs a real camera photo they are allowed to use.

1. `search_photos` with what the photo should show in plain words (`q: "palm trees against white hotel"`, `q: "misty mountain ridges"`). Filters: `color`, `orientation`, `country`. Each result has a watermarked `preview_url` and `match: "close"` or `"loose"`.
2. If the matches are only loose, or nothing fits, call `request_photo` with what is needed and a contact. Stuart is emailed and may shoot it or find it in his archive. Don't settle for a poor fit.
3. `list_license_tiers` to pick the tier that fits the use: `single_use` (one project or campaign, print up to 500), `standard` (unlimited projects for one business or creator, print up to 5,000), `extended` (adds merchandise, resale products, broadcast, unlimited print).
4. `create_free_key` once if you have no key. Keep it.
5. `license_photo` with `photo_id`, `tier` and `licensee`. Give the returned `checkout_url` to the person paying. You never handle payment.
6. After they pay, `get_license` returns the full-resolution download, the certificate link and the `credit_line`. Use the credit line where credit fits.

No license allows AI or machine-learning training, logos or trademarks, or redistributing the file itself. Photos have no model or property releases; don't use one to imply a person or brand endorses something.
