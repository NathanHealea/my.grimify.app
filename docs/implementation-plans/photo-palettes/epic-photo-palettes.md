---
type: epic
slug: photo-palettes
status: planned      # planned | in-progress | released
branch: epic/photo-palettes
worktree_path: /Users/nhealea/Personal/Development/grimify/my-grimify-app-worktrees/epic-photo-palettes
created: 2026-12-19
approved: 2026-12-19
---

# Photo palettes

## Summary

A painter takes a photo, or picks one from their device: a reference painting, a box-art scan, a miniature they like. Grimify picks out the photo's main colors automatically and marks them on the photo. The painter can keep, drop or add colors by picking any point on the photo. Each color is matched to a catalog paint. Grimify also offers extra palettes built from color harmonies, such as complementary or triadic, around a chosen color. The painter can add any of these palettes to an existing palette or save it as a new one. Today painters eyeball a photo and search hex codes one at a time. This turns that into one step. It also pulls the ROADMAP LATER item "Pick a color from a photo (client-side only)" forward and builds on the palettes epic.

## Context

- ROADMAP lists "Pick a color from a photo (client-side only)" under LATER, and PRD §8 has it under Future. Pulling it forward needs a DECISIONS entry, the next one being 061, the way DECISIONS 047 pulled palettes forward.
- SECURITY §8, File Uploads: "If photo color-picking ships later: process the image **client-side only** (canvas); don't upload it." Here "upload" means choosing a file on the device. The photo never goes to Convex, Cloudflare or anywhere else.
- `public/_headers` (pinned by `scripts/static-files.test.ts`):
  - `Permissions-Policy: camera=()`.
  - `img-src 'self' data: https://img.clerk.com`. There's no `blob:`, so an object-URL preview of the photo would be blocked.
- Color math already exists and must stay pure and client-side (AGENTS §3; `src/features/matching`):
  - `hexToLab` and `deltaE` (CIEDE2000, `lab65`).
  - `matchLabel`: Very close < 2, Close < 5, Similar < 10.
  - `typeFamily`.
  - `findEquivalents`, which shows the nearest paint unlabeled with `noCloseMatch` when nothing is below 10.
  - Catalog paints carry precomputed `lab`. `culori` 4.0.2 is installed.
- Palettes (`docs/features/palettes.md`, DECISIONS 047–053):
  - Online only. A palette stores paint IDs only.
  - Caps: 200 paints per palette, 50 palettes per user.
  - `addPaints` dedupes and appends in the order given.
  - `<AddToPaletteSheet paintIds>` already lets the user pick a palette or create a new one, with all the toasts, error mapping, offline note and focus return. This epic reuses it rather than building a second save path.
- Collection (owned and wishlist) is available for an "only paints I own" filter.
- Hue families use the 12-hue artist's color wheel names (DECISIONS 009), but they are computed as OKLCh hue-angle segments of unequal width (`HUE_SEGMENTS` in `classify-hue.ts`). The app has no color-harmony code today.

Assumption from the request: "pants" means **paints**. The suggestions are catalog paints, not arbitrary hex colors (the palettes epic keeps arbitrary hex out of scope).

## Scope

**In scope**

- Take a photo with the camera or choose one from the device. This uses a file input (`accept="image/*"`, `capture` on the camera button), not a live viewfinder.
- Downscaling and decoding the photo on a canvas, on the device only. A preview, and the photo is thrown away when the user leaves the screen.
- Pulling the photo's main colors out with a pure function, with no new dependency (proposed: k-means in OKLab using culori).
- Showing the extracted colors as markers on the photo, already selected, so the user starts from them.
- Picking a color from any point on the photo, an eyedropper, by touch, mouse and keyboard.
- Matching each color to catalog paints by ΔE00, with match labels, and a few alternatives per color.
- Color harmonies: choosing a base color and a scheme (complementary, analogous, triadic and others) to get an extra palette of matching paints alongside the photo palette.
- Filters on the suggestions: brand, only paints I own, and paint type family.
- Choosing which suggestions to keep, then adding them to an existing palette or creating a new one through `<AddToPaletteSheet>`.
- Entry points: a "From photo" button on the Palettes list, and "Add from photo" in a palette's actions, which goes straight back to that palette.
- Headers: `img-src blob:` for the preview, and `Permissions-Policy` only if a child proves it necessary.
- Docs: PRD, ROADMAP, UX_FLOWS, DECISIONS, SECURITY §6 and §8, ARCHITECTURE (if a new feature folder), `docs/features/` (new doc + palettes.md), DESIGN_SYSTEM if new components.

**Out of scope**

- Sending the photo anywhere, or storing it in Convex, the device or the PWA cache.
- A live camera viewfinder (`getUserMedia`). That would need `camera=(self)`, and barcode scanning will decide that.
- ~~Tapping a point on the photo to sample one color, an eyedropper. This could be a follow-up story.~~ Moved into scope on 2026-12-19 at the user's request (R11, R12).
- Harmonies built from anything other than a photo color, such as a paint chosen from the catalog. That could be a follow-up on paint detail.
- Custom harmony angles or user-defined schemes.
- Cropping or masking the photo before extraction (see Risks).
- Arbitrary hex colors in palettes. Palettes stay catalog paints only (DECISIONS 048).
- Recipes or layer order (base → shade → highlight) inferred from the photo.
- Server-side or AI image analysis.

## Requirements

- **R1** — A user can take a photo with their phone's camera, or choose an image file from their device, and see it previewed on the screen.
- **R2** — The photo never leaves the device. No network request carries its pixels or metadata. It is not written to Convex, localStorage, IndexedDB or the service-worker cache. It is released when the user leaves the screen or picks another photo.
- **R3** — From the photo, the app suggests up to N main colors, most dominant first (proposed N = 8). Each is shown as the sampled color next to its closest catalog paint: swatch, name, brand, and match label. When no paint is within ΔE 10, the nearest paint is shown unlabeled with "No close match", the same rule as `findEquivalents`.
- **R4** — For each suggested color, the user can swap the paint for one of its next-closest alternatives (proposed: up to 3).
- **R5** — The user can narrow the suggestions by brand, to paints they own, and by paint type family. The default is the opaque family only, with a "Show all types" option, matching `findEquivalents`. The suggestions recompute without picking the photo again.
- **R6** — The user can include or exclude each suggestion. All are included by default.
- **R7** — A signed-in, online user can add the included paints, in suggestion order, to an existing palette, or create a new palette from them. Existing rules hold: dedupe, the 200-paint cap, the 50-palette cap, and the existing toasts and errors. Started from "Add from photo" on a palette, the add goes to that palette, and the user returns to it.
- **R8** — Signed out, suggestions still work, and saving opens the app-wide sign-in sheet, as paint detail does. Offline, suggestions still work once the catalog is cached, and saving is disabled with `OFFLINE_EDIT_NOTE`.
- **R9** — A file the browser can't decode, or one that isn't an image, shows a clear error, and the screen stays usable. Very large photos are downscaled before analysis, so the screen doesn't freeze or crash on a phone.
- **R10** — WCAG 2.1 AA:
  - Every control is reachable and operable by keyboard and screen reader.
  - Suggestions never rely on color alone: each has a paint name, brand and match label as text.
  - The preview has a text alternative.
  - "Analyzing" and "n colors suggested" are announced in a status region.
  - Text and controls meet contrast in light and dark mode.
  - Inputs are 16px or larger (iOS).
  - Color markers on the photo meet 3:1 non-text contrast over any photo (1.4.11).
  - Picking from the photo has a keyboard path (2.1.1).
- **R11** — When analysis finishes, each extracted color is marked on the photo where it was sampled. All extracted colors start selected in the suggestion list. The user can deselect any of them there or from its marker (this refines R6).
- **R12** — The user can pick a color from any point on the photo by tapping or clicking it, or by moving a crosshair with the arrow keys and pressing Enter. The picked color shows its sampled swatch before it is added, then joins the suggestion list as a selected color matched to a paint, with a marker on the photo. The marker can be removed. Sampling averages a small area rather than one pixel, so noise and JPEG artifacts don't decide the color.
- **R13** — The user can choose a base color from the photo colors (extracted or picked) and a harmony scheme. The app shows that scheme's colors as an extra palette, each matched to the closest paint under the same filters as R5, with the same match labels and "No close match" rule as R3. Proposed schemes: complementary, split-complementary, analogous, triadic, tetradic (square) and monochromatic.
- **R14** — Each harmony palette offers the same include/exclude, alternatives and save actions as the photo palette (R4, R6, R7, R8). Changing the base color or the scheme recomputes it without picking the photo again.

## Acceptance criteria

- **AC1** (R1) — Given an iPhone, when the user taps "Take photo", then the system camera opens; after they take a photo, it is previewed on the screen.
- **AC2** (R1) — Given a desktop browser, when the user chooses a JPEG or PNG with "Choose photo", then it is previewed.
- **AC3** (R2) — Given the network panel is recording, when the user picks a photo and saves its suggestions to a palette, then the only requests are Convex palette calls, and none carries image data. Afterwards, localStorage, IndexedDB and Cache Storage hold no image.
- **AC4** (R3) — Given a photo of mostly red and blue, when analysis finishes, then the first suggestions are red and blue paints, each with a name, brand and match label, and "n colors suggested" is announced.
- **AC5** (R3) — Given a sampled color with no catalog paint within ΔE 10, then its nearest paint is shown with "No close match" and no label.
- **AC6** (R4) — Given a suggestion, when the user opens its alternatives and picks another paint, then that paint replaces it in the list and in what gets saved.
- **AC7** (R5) — Given suggestions on the screen, when the user turns on "Only paints I own", then every suggested paint is one marked owned, without picking the photo again.
- **AC8** (R6, R7) — Given 8 suggestions with 2 excluded, when the user picks "Add to palette" → "Ultramarines", then 6 paints are appended to Ultramarines in suggestion order, minus any already there, with the usual "Added n paints to Ultramarines" toast.
- **AC9** (R7) — Given the user picks New palette and names it "Sunset", then a palette "Sunset" exists, holding the included paints.
- **AC10** (R7) — Given a user who opened "Add from photo" from palette "Nurgle Rot", when they save, then the paints go to "Nurgle Rot" without a picker, and the user lands back on that palette.
- **AC11** (R8) — Given a signed-out user with suggestions on the screen, when they tap save, then the sign-in sheet opens and nothing is added.
- **AC12** (R8) — Given the device is offline and the catalog is cached, when the user picks a photo, then suggestions appear, and save is disabled with "Connect to the internet to edit palettes."
- **AC13** (R9) — Given a `.txt` file renamed `.jpg`, when it is chosen, then an error says the image couldn't be read, and the user can choose another.
- **AC14** (R9) — Given a 48-megapixel photo on a mid-range phone, then suggestions appear without the tab crashing. Child 2 sets the time budget.
- **AC15** (R10) — Given a keyboard-only user or VoiceOver, then they can choose a photo, review, swap and exclude suggestions, and save, with every state change announced.
- **AC16** (R11) — Given analysis has finished, then each extracted color has a marker on the photo at a point of that color, and every suggestion starts selected. When the user deselects one from its marker, then it is deselected in the list too, and the reverse.
- **AC17** (R12) — Given a photo on the screen, when the user taps a point, then a swatch of that point's color appears, and confirming adds it to the list, selected, with its nearest paint and a marker at that point.
- **AC18** (R12, R10) — Given a keyboard-only user, when they focus the photo, move the crosshair with the arrow keys and press Enter, then the color under the crosshair is added, and its paint name is announced.
- **AC19** (R13) — Given the base color is a red and the scheme is Complementary, then the harmony palette holds that red's paint and a green paint (the opposite family on the 12-hue artist's wheel), each with a match label or "No close match".
- **AC20** (R13) — Given a harmony palette is showing, when the user changes the scheme to Triadic, then the palette recomputes to three colors from the same base, without picking the photo again, and the change is announced.
- **AC21** (R14) — Given a harmony palette with one color excluded, when the user saves it as the new palette "Ork Clash", then "Ork Clash" holds only the included paints.

## Child work items

Each child gets its own planning pass when it is picked up. `wi` updates the
Status column by matching the Slug column, so keep slugs exact.

| # | Type | Slug | Title | Covers | Depends on | Status |
|---|------|------|-------|--------|-----------|--------|
| 1 | story | photo-capture | Take or choose a photo and preview it on the device | R1, R2, R9, R10 | — | proposed |
| 2 | story | photo-color-suggestions | Suggest catalog paints from a photo's main colors, marked on the photo | R3, R4, R5, R9, R10, R11 | 1 | proposed |
| 3 | story | photo-palette-save | Save photo suggestions to a new or existing palette | R6, R7, R8, R10 | 2 | proposed |
| 4 | story | photo-color-picker | Pick colors from any point on the photo | R10, R12 | 2 | proposed |
| 5 | story | photo-color-harmonies | Color harmony palettes from a photo color | R10, R13, R14 | 3 | proposed |

**Independently shippable:**

- Child 1 ships alone only behind an unlinked route, because a photo preview with nothing after it isn't useful to a painter. It goes first because it holds the riskiest unknowns:
  - the iOS camera input under the current `Permissions-Policy`;
  - HEIC decoding;
  - the CSP change;
  - canvas memory on large photos.
- Child 2 is the first user-visible release. Suggestions alone are useful: painters can open each paint's detail page.
- Child 3 needs 2. It is mostly wiring into `<AddToPaletteSheet>` plus the "Add from photo" entry.
- Child 4 needs 2, which supplies the markers and the suggestion list. It ships alone after 2, in any order with 3.
- Child 5 needs 3, because a harmony palette reuses the save path. It doesn't need 4, but it uses picked colors as base colors once 4 has shipped.
- The DECISIONS entry that pulls this forward from LATER lands with child 1.

## Risks and open questions

- **Open: entry points and route (proposed).** Proposed: a route `/palettes/photo` with an optional `paletteId` search param, validated with Zod. "From photo" goes on the Palettes list and "Add from photo" in Palette actions. Because the Palettes tab shows sign-in when signed out, a signed-out user only reaches the route by link. Is that acceptable, or should suggestions be reachable signed out from somewhere else, such as the Paints screen?
- **Open: how many colors and which filters (proposed).**
  - N = 8 suggestions and 3 alternatives each.
  - Filters: brand, owned, type family. The default is opaque only, because a contrast or wash paint's catalog hex doesn't reflect how it looks on a model.
  - Confirm or change any of these.
- **Extraction algorithm (proposed; DECISIONS entry in child 2).**
  - Proposed: k-means in OKLab on a downscaled image (about 256 px on the long edge), seeded deterministically so the same photo always gives the same suggestions, with near-duplicate clusters merged.
  - Alternative: median cut, which is simpler but weaker on photos with subtle hues.
  - Either is about 100 lines of pure code over culori, so no new dependency. If quality on real photos is poor, a library such as a quantizer may be proposed then, and it needs your approval.
  - The same function feeds a pure test suite with fixture images.
- **Suggestion quality on real photos.** Backgrounds, table tops and shadows can be the biggest clusters. Mitigations to test in child 2:
  - Drop near-black and near-white clusters below a size threshold.
  - Weight by chroma.
  - Cap the number of neutral suggestions.

  Cropping is out of scope. If quality is poor without it, that becomes a follow-up story rather than growing child 2.
- **Catalog hex is approximate** (DECISIONS 015, 022), and so is phone-camera color: white balance and lighting. Match labels stay coarse, and the screen should say the suggestions are approximate. Copy goes in child 2.
- **`Permissions-Policy: camera=()` vs `<input capture>` (to verify in child 1).** My understanding, not yet verified: the policy governs `getUserMedia`, while the file input hands off to the system camera, so the header shouldn't block it. Child 1 tests this on a real iPhone and Android device before building anything else, and changes the header only if needed, with SECURITY.md updated.
- **CSP.** Showing the preview through `URL.createObjectURL` needs `blob:` in `img-src`. `blob:` URLs are same-origin and created by our own script, so the risk is low. The alternative is drawing the preview to a `<canvas>` only, with no CSP change, but a canvas needs extra work to get a text alternative and to size responsively. Child 1 decides. Either way, `scripts/static-files.test.ts` and SECURITY §6 are updated.
- **HEIC and memory.** iOS normally converts HEIC to JPEG for `<input type="file">`, but I haven't verified that. Desktop Chrome can't decode HEIC. Huge photos can exhaust canvas memory on older iPhones. Child 1 uses `createImageBitmap` with a resize, and falls back to an error message (R9).
- **Main-thread cost.** k-means on about 65k pixels should take well under 100 ms. If it doesn't on a mid-range phone, child 2 moves it to a Web Worker; `worker-src 'self' blob:` already allows that.
- **Accessibility.** Swatches are color by definition, so the text (paint name, brand, label) carries the meaning (WCAG 1.4.1). The photo preview's alt text can't describe the photo's content; proposed: "Your photo", with the suggestions list as the real output. The swap-alternatives sheet follows the existing sheet focus rules. Light- and dark-mode contrast is checked in each child.
- **Privacy.**
  - No student or personnel records, so there is no FERPA surface.
  - The photo may contain people or location EXIF data, but it is never stored or sent (R2), and canvas re-encoding isn't used to export anything.
  - Saved palettes hold paint IDs only, as today.
- **Decided (2026-12-19): harmonies step around the app's 12 named hue families** (DECISIONS 009) as an RYB-style artist's wheel, so red's complement is green, as painters expect. The rejected option was rotating the OKLCh hue by fixed angles: simpler, but red's complement comes out blue-green. Child 5 still has to:
  - define a target OKLCh hue for each family (the families are unequal angle segments);
  - decide where in a family the base color sits, so the harmony colors keep its offset within the family rather than snapping to the family's center;
  - handle `neutral` bases, which have no hue to step from (proposed: only Monochromatic is offered);
  - record it all in a DECISIONS entry.
- **Open: which harmony schemes, and how they show (proposed).** Six schemes (R13), one harmony palette shown at a time under a scheme picker, below the photo palette. Monochromatic keeps the hue and varies lightness, which the catalog's `value` bands (dark, mid, light) support.
- **Harmony colors often have no close paint.** A rotated hue at the base color's chroma may sit where no catalog paint does, especially for very saturated or very dark bases. The "No close match" rule covers this, but a palette of mostly "No close match" rows is poor. Child 5 should test real bases, and may clamp chroma to the catalog's range before matching.
- **Eyedropper accessibility.** Tap-to-pick is pointer-only by nature, so R12 adds an arrow-key crosshair. Markers and the crosshair sit over arbitrary photos, so they need a two-tone ring (light and dark) to keep 3:1 contrast (1.4.11), and an accessible name such as "Color 3: Macragge Blue". A marker can't describe what part of the photo it sits on, so the list stays the primary interface and the markers are a mirror of it.
- **Eyedropper sampling and touch.** A fingertip covers the point being picked. Proposed: a magnified loupe while the finger is down, picking on release. Coordinates must be mapped from the displayed image to the downscaled analysis bitmap, which matters with the preview scaled to the screen and with the device pixel ratio.
- **Docs conflict to resolve with the DECISIONS entry.** ROADMAP LATER and PRD §8 Future both need updating, so this feature isn't listed as both future and shipped.

## Progress log

- 2026-12-19 — Planned.
- 2026-12-19 — Added eyedropper (R12), auto-selected markers (R11) and color-harmony palettes (R13-R14); children 4 and 5
- 2026-12-19 — Harmony wheel decided: step around the 12 named hue families (RYB-style); AC19 complement of red is now green
- 2026-12-19 — Epic approved.
