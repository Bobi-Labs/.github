# Brand assets

Source HTML plus exported PNGs for the Bobi Labs banner set. Everything is
built around the house glowing-orb mark (`orb.png`) on the near-black field
used across the suite.

| File | Size | Where it goes |
|---|---|---|
| `../banner.png` | 1600x450 | GitHub org profile header |
| `x-header-1500x500.png` | 1500x500 | X profile header |
| `facebook-cover-1640x624.png` | 1640x624 | Facebook cover (2x of the 820x312 desktop box) |

## Why three layouts instead of one image resized

Each platform crops and overlays differently, so a single rescaled file loses
something on two of the three.

**X** puts the avatar, a circle of roughly 133px, at the bottom left, sitting
on top of the header, and it re-crops vertically on narrow viewports. The
layout keeps all type above that footprint and inside a central band.

**Facebook** crops covers hard on mobile, cutting the left and right edges and
showing a narrower centre slice. The left-aligned masthead that is correct on
GitHub would lose the orb entirely on a phone, so this variant is a centred
vertical lockup: everything survives because everything is in the middle.

**GitHub** has no overlay and no crop, so it can use the full asymmetric
editorial layout with the mark anchored right.

## Regenerating

The HTML files are the source. Render at the exact pixel size with
`deviceScaleFactor: 2`, then downscale to the target size. `shoot-social.mjs`
in the session scratchpad also renders a `-guides` copy of each with the crop
and overlay zones drawn on top, which is the only reliable way to check the
safe areas rather than assuming them.

Copy edits are a re-render, not a redesign. House rule applies to anything
written here: no em dashes, no en dashes.
