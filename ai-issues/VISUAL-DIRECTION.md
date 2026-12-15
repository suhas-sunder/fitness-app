# Sushi Clicker — owner-approved visual direction

Status: approved design direction, 2026-12-15. Apply during future Sushi Clicker buildout. This is a planning instruction, not authorization to implement, publish or change a release schedule now.

## Creative direction

Build an original, energetic retro-arcade sushi kitchen identity: deep charcoal, a warm spectrum from magenta through crimson and burnt orange to amber/gold, and restrained brushed-metal accents. The owner liked this colour composition in a supplied BioShock logo reference and approved it specifically for Sushi Clicker. The approved direction is the palette and mood, not the logo, lettering, fractured background, artwork, characters, franchise name or other identifiable trade dress. Do not include the reference image in the repo or site, use franchise names in public copy or metadata, or imitate its branding. Create original sushi-themed assets. Make it feel appetizing, playful and polished rather than dystopian, grim or generic pastel.

## Starting design tokens

These approximate reference-inspired colours are approved starting values; tune functional shades for accessibility rather than forcing exact values into every component.

| Token | Hex | Role |
| --- | --- | --- |
| Ink | #171419 | Default dark game canvas |
| Surface | #242027 | Panels and upgrade cards |
| Raised surface | #302A30 | Elevated controls |
| Magenta | #AD0646 | Main action, selected accents |
| Crimson | #D32624 | Energetic active accents |
| Burnt orange | #EA6A17 | Upgrade category and progression |
| Amber | #EBA52A | Counters, unlocks and progress |
| Gold | #D9C443 | Rewards, achievements and premium-looking highlights (not paid currency) |
| Warm cream | #F2D8A2 | Headings and warm foreground accents |
| Off-white | #F7F1E8 | Primary readable text |
| Silver | #BFC3C7 | Restrained metallic dividers and decorative details |

Signature gradient: #AD0646 → #D32624 → #EA6A17 → #EBA52A → #D9C443. Use it selectively on progress fills, hero accents, milestone celebrations and brand details, not on every card, text block or button. Keep neutral surfaces dominant; preserve the distinction between primary actions, ordinary controls and rewards. For amber/orange/gold-filled controls use appropriately dark foregrounds; verify actual contrast of every functional colour pairing. Use a distinct accessible error treatment with icon/text, not colour alone.

## Gameplay UI

- Make a large, original, instantly recognizable sushi illustration the main click/tap target, with a visible keyboard-accessible Make Sushi action. Salmon nigiri is a good starting motif: orange salmon, cream rice and dark nori where appropriate. Other recipe illustrations should remain recognizable and consistent in perspective and style.
- Give the sushi count and production per click/second prominent readable positions. Use tabular numerals, gold highlights, responsive layout and clear feedback. Counters, costs and inventory must remain legible at large values.
- Use charcoal upgrade cards, orange category accents, clear pricing and ownership counts, descriptive icons and visibly differentiated affordable/unaffordable/locked states. Staff, tools, recipes and specialty stations should have a coherent visual hierarchy.
- Use the signature gradient on level/goal progress; gold for earned achievements. Avoid confusing decorative shine with a purchase or actionable state. Keep particles and celebrations short and restrained; respect reduced motion. No flashing or mandatory animations.
- Use a bold condensed, properly licensed display face for the title and short headings, with an accessible neutral sans-serif for body copy and game statistics. Do not imitate the reference lettering. Use subtle grain or brushed-metal detailing only on small decorative elements; avoid heavy textures, gratuitous glows, illegible gradient text and excessive shadows.
- Default to a polished dark arcade theme. Provide a coordinated warm ivory light theme and a clear theme toggle; maintain equivalent game usability and semantic colour roles in both. Respect user preference and persist explicit theme selection where appropriate.
- Keep the gameplay area immediately usable on mobile, with comfortable tap targets, a stable layout and clear access to upgrades without obscuring the main action. Use accessible focus states, keyboard controls, appropriate labels, contrast (WCAG AA target), and non-colour status cues. Test zoom, narrow screens, overlays and reduced motion. Avoid intrusive permission prompts and unnecessary pop-ups.
- Apply the identity to the landing page, game, recipe/food-fact content, navigation, social preview and original favicon consistently, but keep longer educational content calm and readable.

## Implementation and validation handoff

The inspected main-branch home route currently describes clicker mechanics, upgrades, staff, achievements and food facts; the route itself does not implement a playable clicker. Inspect the actual repo state before planning and distinguish functioning mechanics from planned content. Build the game experience rather than just restyling descriptive marketing text. Preserve useful existing content, canonical URLs and relevant SEO signals; align copy and structured data with actual shipped functionality. Do not invent features, player counts or claims.

During development, create responsive rendered screenshots of the actual game and main content in both themes. Check contrast, hierarchy, usability, focus, motion, performance and layout shift; test core game actions and save/progression behavior if implemented. Use original lightweight SVG/CSS or appropriately licensed assets; avoid unnecessary dependencies and copyrighted franchise assets. Follow the master portfolio build guidelines and the existing [AdSense production-only rule](ADSENSE-PRODUCTION-ONLY.md), including inert ad placeholders in non-production QA and no real ad traffic from tests. Plan stable ad slots away from repeated click/tap targets if monetization is in scope; do not introduce ad code simply because this brief exists. Complete verification during development, not as a new release-time gate.

This brief records a visual preference only; balance, feature scope, release dates and monetization remain subject to the separate build plan. Any material departure from the approved palette/mood should be explained in the build handoff.
