# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

static HTML/CSS/JS (no framework), deployed to Vercel from `web/` (`cleanUrls: true`). Chosen before this init; recorded as the existing codebase's answer, not an init-time decision.

## Users

New patients researching whether to book, returning patients checking info, and patients referred in by another provider or patient. No single dominant segment — design and copy should work across all three without assuming first-visit unfamiliarity.

## Product Purpose

Rest & Reset is Dr. Jared Wilson's upper cervical chiropractic practice in Oregon City, OR. The site's job is to build enough trust and clarity that a visitor schedules a call or visit.

## Positioning

Family-focused gentle care: a non-invasive, gentle technique explicitly welcoming to pregnant/postpartum patients and children, not just a general claim of being "gentle." This is the differentiator over the upper-cervical-specificity angle, which other practices in the category also claim.

## Operating Context

Single practice location (1107 7th St, Oregon City, OR 97045), appointment-only. Primary workflow on the site is researching the practice and then scheduling a call or visit. The landing pages send that action to the practice's online booking on Jane (`restandresetchiro.janeapp.com`). The homepage mockup at `/site` still has only a call-to-action, with no booking flow.

## Capabilities and Constraints

- Site is a static mockup/prototype handed off from a Claude Design session (see `README.md` and `chats/chat1.md`); `project/` holds the original design-tool HTML, `web/` is the implementation.
- Views in `web/`:
  - `web/index.html`: the brand kit. It opens on the **Latest** tab (`/#latest`), which shows the current mark, its lockups, small sizes, avatar, favicon, colors and downloads. Earlier rounds stay available as V1, V2 and V3 tabs, plus a Mix & Match builder.
  - `web/site/index.html`: the homepage mockup applying the brand. It opens on the latest mark and can switch to any earlier direction (`/site#concept=v2-3`).
  - `web/landing/index.html` (`/landing`, version A, teal) and `web/landing-alt/index.html` (`/landing-alt`, version B, light): two one-page landing drafts using the latest mark, for Dr. Wilson to choose between.
- Logo system: the current mark is **Held Vertebra**, Jared's pick from the V3 round, redrawn from his December 2026 mark-up. It has a fermata crescent with tapered, rounded tips, a domed dot, and a vertebra rising toward the dome, with no lines below. Source paths are in `jared-redraw/` (cropped to 130 by 129). Kit-ready files, padded to 200 by 200, are in `web/assets/icons-latest/` with a zip. Use the path data exactly as it is: don't redraw or "clean up" shapes. Earlier rounds: V1 (four concept directions), V2 (eight marks) and V3 (a 14-mark spectrum from most musical to most spine).
- The design canvas "Rest & Reset Logo V3" (a Claude Design artifact) holds the V3 spectrum, Jared's input, the small-size board, lockups and the "Jared's redraw" board where the latest mark was iterated.
- Single-color version of the mark is a hard requirement (must work in solid teal or black).

## Brand Commitments

- Name: "Rest & Reset". The lockup is "REST & RESET" in Lora 600, uppercase, over the subline "UPPER CERVICAL CHIROPRACTIC CARE" in Archivo. Dr. Jared Wilson is named in page content, not in the lockup. This replaced the earlier rule of putting his name in the subline, and the kit, the mockup and the landing pages all follow it.
- Colors: deep teal `#1F4A48` (primary), cream `#E8DCC8`, ink `#152E2D`, teal tint `#C9DEDC`. The mark's dot is mustard `#CF9B22` on light backgrounds and gold `#E6B34A` on teal; in one-color use it takes the main color. Clay `#B5764A` belongs to the earlier directions.
- Fonts: Lora for headings and the wordmark, Archivo for body and UI. Piazzolla appears only in earlier directions. See `chats/chat1.md` for the full decision history.
- Mark must work as a standalone icon (no text) and in lockups with text; must hold up at small sizes (favicon/social avatar).

## Evidence on Hand

- Landing pages (`/landing`, `/landing-alt`): the phone, email, $30 virtual consultation, direct pay with superbills on request, Dr. Wilson's D.C. and his perinatal and pediatric training, and two patient testimonials (Britney and Katie) were carried over from restandresetchiro.com. Treat them as real, but confirm with Dr. Wilson before launch. Items still unknown are shown as bracketed placeholders, such as `[HOURS]`, `[FIRST VISIT LENGTH]`, `[WHAT TO BRING OR WEAR]`, `[PARKING AND ENTRANCE NOTES]` and `[YELP PAGE LINK]`. Don't fill them in by guessing.
- Homepage mockup (`web/site/index.html`): its testimonial, phone number, email, and specific service descriptions are still **placeholder/illustrative**, not confirmed facts. Future work must not treat them as real patient quotes or final copy, and should flag them for Dr. Wilson's input rather than inventing replacements.
- Real asset: `web/assets/dr-wilson.webp` (a real photo of Dr. Wilson).
- Real contact anchor: practice address (1107 7th St, Oregon City, OR 97045), also used on the live site and in the landing pages' map links.

## Product Principles

1. Gentle and family-inclusive, not generic-wellness: every surface should read as welcoming to children and pregnant/postpartum patients specifically, not just "calm."
2. Precision over volume: copy and structure should reflect "fewer, more intentional visits" rather than a high-throughput clinic feel.
3. Single clear action: every page should make scheduling a call or visit the obvious next step, without competing CTAs.
4. The mark carries the brand: typography and color choices support the fermata/spine mark rather than competing with it.

## Accessibility & Inclusion

No product-specific accessibility requirement has been established beyond general best practice (not yet confirmed with the client).
