# Changelog

## 1.1.2 (2026-11-28)
- Matokipedo branding footer ("Live infrastructure monitoring by Matokipedo" with the avatar) under the version footer on every screen, from the shared `mk-brand.js` snippet; it takes the footer's own colour in every theme.
- Public site (`site/`) 1.0.1: the same branding footer.

## 1.1.1 (2026-11-28)
- Same look and structure as the house back office (triberabo / mdfbo): sticky header with icon, name and version tag, Auto / Light / Dark + Warm pills applied before first paint, underlined tabs, key-number tiles, panel cards, one version footer. Everything sizes fluidly (clamp() type, auto-fit grids, the ticket chart redraws to its container on resize); no sideways scroll from 375 px phones to desktop.

## 1.1.0 (2026-11-28)
- The home page is now the funder page for contributors (from the private funder dashboard, back-office look): Overview, Capital stack, Funders (ticket-size chart and the full list), Regions. Internal notes (Straight talk, readiness, flags, list provenance) are hidden while `<html data-public>` is set.
- The public village site moved to `site/` unchanged, ready to come back later.
- d3 7.9.0 is served from `vendor/` (no outside script).

## 1.0.0 (2026-11-28)
- First public site for Let Them Cultural Village, Domboshava: the village (55 huts, amphitheatre, restaurant, music studio, rock art, schools), plan a visit, schools, support the build (heritage trust and hospitality enterprise), one contact form, FAQ.
- Contact form sends through the `ltv_enquire` RPC (no links, 5 per device per hour); page sections are counted through `ltv_track` (once per device and area per hour, country from the time zone only, nothing when Do Not Track or Global Privacy Control is on).
- Auto / Light / Dark and Warm, applied before first paint; version in the footer; preview mode while `config.js` is empty.
