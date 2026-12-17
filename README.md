# tourscale-email-assets

Publicly-reachable images and files referenced by email templates and n8n notification
workflows. Every file on `main` is published to GitHub Pages by
`.github/workflows/pages.yml`, so the repo layout *is* the URL:

```
https://tourscale-repos.github.io/tourscale-email-assets/<path-in-repo>
```

e.g. `logos/tourscale-logo-white.png` →
<https://tourscale-repos.github.io/tourscale-email-assets/logos/tourscale-logo-white.png>

A file is live only once it is merged to `main` and the Pages deploy finishes. Reference a new
asset from a template **after** that, or the recipient sees a broken image. That workflow is the
only deploy path, per the
[deployment policy](https://github.com/tourscale-repos/tourscale-engineering-policies/blob/main/deployment.md).

`robots.txt` keeps `/training/` out of search results. Nothing here is access-controlled —
never commit anything that shouldn't be public.

## Layout

| Path | Holds |
|---|---|
| `brands/<brand>/` | per-brand logo variants |
| `logos/` | TourScale corporate logos. `tourscale-logo-h.png` and `tourscale-logo-h-reversed.png` are the brand refresh logo (gradient pin), the same bytes as `email/v1/logo-h*.png`. `tourscale-logo-color.png` and `tourscale-logo-white.png` are the old logo, kept for the CRM drips |
| `email/v1/` | The 2026-11 brand refresh email kit's logos, lockups, status pins and fonts, under the same names the kit templates use (`tourscale-rebrand/brand/12-Email/assets`, gradient pin since 18 Nov 2026). Swap the kit's placeholder host `https://cdn.tourscale.com/email/v1/` for `https://tourscale-repos.github.io/tourscale-email-assets/email/v1/` and the logos and fonts resolve. Fonts are Clarity City (`email/v1/fonts/ClarityCity-*.woff2`, licence `OFL-ClarityCity.txt`), the one TourScale typeface since 17 Nov 2026. The kit's photos and portal screens aren't here yet |
| `fonts/`, `email/v1/fonts/RedHat*` | Red Hat, retired from the TourScale system on 17 Nov 2026. Kept because sent emails load them. Don't use in new templates |
| `email/game-day/` | The Game Day owner and finance email set (27 Nov 2026): `h-<name>.png` Barlow headlines (2x, transparent, white and Sky) and `band-cut.png` (the coral band's 4 degree cut edge). Built by `tools/email/gd_headlines.mjs` in tourscale-rebrand. Logos and fonts come from `email/v1/` |
| `email/signature/` | The TourScale email signature: `band-stripe-low@2x.png` (the navy and coral stripe under the header, a shallower cut than the Game Day band), `brand-<tp\|pp\|tk\|ct\|pd>@2x.png` (the five brand logos, cut from `email/v1/brand-strip-navy@2x.png` so each can link to its brand site) and `photo-placeholder.png` (the grey box each person replaces with their own photo in Gmail). The signature HTML lives in tourscale-rebrand, `brand/13-Collateral/Stationery/Email Signature/` |
| `signatures/` | Gmail signatures in the Nov 2026 look. `<name>.html` is the signature (installed with GAM, `gam user <email> signature file <name>.html html`), `<name>.jpg` its square photo at 2x (144 px for a 72 px slot). The navy band uses `email/v1/logo-h-reversed.png` |
| `sso/` | Photos for the sso.tourscale.com sign-in (`authentik/custom.css` in hetzner-infra). `gameday-*.webp` are the nine full-bleed Game Day photos (1800 px, from the brand kit `09-Photography`, checked for third-party branding). `window-*.webp` are the retired pin-window photos, kept for the rollback CSS |
| `<campaign>/` | photos for one campaign or announcement (`the-port-2026/`, `conference-2026/`, …) |
| `drips/<brand>/` | hero photo per email in that brand's CRM drip, `<n>-<slot>.jpg` |
| `training/` | training material, excluded from robots |

## Logos for email need their own file

Email clients are not browsers, so a brand's website logo is usually the wrong file:

- **PNG, never `.webp`.** Outlook's Word engine does not render WebP.
- **Put the logo on a dark brand cell, not on the page colour.** A logo flattened onto a light
  page colour shows up as a pale box as soon as the client paints a different background —
  dark mode in Gmail, Apple Mail and Outlook does exactly that, and leaves images alone. A dark
  cell is left dark, so a light wordmark on a transparent PNG reads the same in both modes.
- **Size it at 2× the rendered dimensions**, and no larger. Templates set explicit `width`/
  `height` on the `<img>`; a multi-megapixel source just costs the recipient bandwidth.

Name the file for its shape and variant so they don't get confused —
`logo-horizontal-email-light.png` next to `logo-stacked-yellow.png`.

Current n8n notification mastheads, each inside the hero cell of the "Format Email" /
"Format Franchisee Email" node:

| File | Size | Rendered | Sits on | Used by |
|---|---|---|---|---|
| `brands/paddle-pub/logo-long-email-light.png` | 480×71 | 240×35 | `c.primary` `#0E4E64` | `Paddle Pub - Franchisee Forms`, `Paddle Pub - Newsletter Signups` |
| `brands/trolley-pub/logo-long-email-light.png` | 480×58 | 240×29 | `c.primary` `#433E3B` | `Trolley Pub - Franchisee Forms`, `Trolley Pub - Newsletter Signups` |
| `brands/pedal-pub/logo-badge-email.png` | 152×152 | 76×76 | page colour `#F7F4EE`, above the hero | `Pedal Pub - Franchisee Forms`, `Pedal Pub - Newsletter Signups` |
| `brands/tiki-pub/logo-long-email.png` | 480×101 | 240×50 | page colour, above the hero | `Tiki Pub - Franchisee Forms`, `Tiki Pub - Newsletter Signups` |

The Paddle Pub and Trolley Pub files are the franchise kit's `*-mark-long.svg` wordmarks with
the dark letters recoloured white and the wheel kept in its brand colour. The older
`logo-horizontal-email*.png` files stay published because sent emails reference them.

The Pedal Pub and Tiki Pub files are the logos those emails already showed — pedalpub.com's
`favicon.png` sprocket badge and tikipub.com's `images/logo.png` wordmark — scaled to 2×. They
are coloured, with transparent backgrounds, and sit on the page colour rather than a dark cell.

### Cruisin' Tikis notification emails

`brands/cruisin-tikis/email/` holds every image the `Cruisin Tikis - Franchisee Forms` and
`Cruisin Tikis - Newsletter Signups` emails draw. The design is the cruisintikis.com site's, and
its type (Signmaker, Costa Brisa) and art cannot load in a mail client, so each piece set in them
was rendered from the site's own built CSS and fonts in headless Chrome at 2×. Only what varies
per submission — the dock, the date, the field values — is live text.

| File | Rendered | What |
|---|---|---|
| `logo-horizontal-email.png` | 200×31 | the site's header wordmark, on the cream header cell |
| `hero-<form_type>.jpg` | 600×220 | sunrise gradient, palms, script eyebrow and Signmaker title; one per form type (`contact`, `private_charter`, `group_booking`, `newsletter_signup`) plus `hero-default.jpg` for any other |
| `heading-*.png` | 552×40 | "Contact details", "Subscriber details", "Message" |
| `stamp-*.png` | 56×56 | the "Find the dock" postage-stamp icons, one per field kind |
| `wavy-rule.png` | 552×8 | the rule between rows |
| `button-reply.png` | 220×48 | the primary button, "Reply by email" |
| `bamboo-rule.png` | 600×42 | the bamboo cane, half cream and half sunset, joining the body to the footer |
| `footer-crew.jpg` | 600×150 | the site footer's crew and wordmark, on sunset `#FF7733` |

A new form type needs its own `hero-<form_type>.jpg` and an entry in the node's `HEROES`;
until then it gets the default hero. Changing a word on any image means re-rendering it — the
words are not in the HTML.

## CRM drip assets

Moved here from the retired `email-assets` repo, which stays published only because sent
emails reference it. `zoho-mcp/scripts/email_brands.py` builds every URL from these paths.

| File | Use on |
|---|---|
| `brands/pedal-pub/logo-stacked-white.png` | dark grounds (white wordmark, gold sprocket) |
| `brands/trolley-pub/logo-stacked-white.png` | dark grounds (white/gold) |
| `brands/tiki-pub/logo-horizontal-white.png` | dark grounds (white wordmark) |
| `brands/tourcraft/logo-horizontal-white.png` | dark grounds (white/teal) |
| `brands/paddle-pub/logo-horizontal.png` | light grounds only (navy/teal wordmark) |
| `logos/tourscale-logo-color.png` | light grounds (black/blue wordmark) |

Logos are 480px wide for a ~220px display width, transparent PNG32. Drip photos are 1072px
wide (2× a 536px column), cropped 3:2, JPEG q78 progressive, metadata stripped — around
100–140KB each, taken from each brand site's own franchise photography.

## Tyger portal brands

Tyger's franchisee portal shows a project's brand logo on its dark navy header, at 32px tall
(24px on a phone). Settings → Playbooks → Portal brands points each brand at one of these, so
moving or deleting one breaks that brand's portal header. Same format as above: 480px wide,
transparent PNG32.

| File | Brand |
|---|---|
| `brands/pedal-pub/logo-horizontal-on-navy.png` | Pedal Pub (cream wordmark, gold and navy gear; the kit's Horizontal Logo, On Navy) |
| `brands/paddle-pub/logo-horizontal-email-light.png` | Paddle Pub |
| `brands/trolley-pub/logo-horizontal-email-light.png` | Trolley Pub |
| `brands/tiki-pub/logo-horizontal-white.png` | Tiki Pub |
| `brands/cruisin-tikis/email/logo-horizontal-email.png` | Cruisin' Tikis |
