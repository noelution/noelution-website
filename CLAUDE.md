# noel:ution website: pre-publish design & quality rules

Static site (`index.html` + `videos/`, `audio/`, `images/`), deployed by Cloudflare from `main`. No build step: keep it that way.

Before finishing any UI task or preparing a deploy, check all 17 rules.

1. **Calm alignment:** Keep the layout calm and editorial. Avoid gratuitous grid lines and stacked vertical dividers. This rule is about lines, not shape or atmosphere: it never means removing rounded corners, flattening cards/containers to bare outlines, or replacing the particle background with flat black.
2. **Meta tags + preview image:** Complete `<title>`, `<meta name="description">`, Open Graph (`og:title`, `og:description`, `og:image`, `og:type`) and Twitter Card tags, so WhatsApp/Instagram/X previews render.
3. **24 fps or more:** Video loops and UI animations run at 24 fps or higher (prefer 60 fps GPU-composited transforms/opacity).
4. **All shades the same hue:** Neutrals are tinted toward the brand hue, never flat `#808080` greys.
5. **Buttons on one line:** Button and nav labels never wrap (`white-space: nowrap`).
6. **Eased gradients:** Overlays and fades use multi-stop eased gradients, not harsh 2-stop linear ones.
7. **Slashed zeros:** Code, technical IDs and data numbers use `font-variant-numeric: slashed-zero`.
8. **Fade overlaps as a group:** Fade the parent wrapper (or a stacking context) so overlapping children don't bleed through.
9. **Highlights stick out:** Highlighted text gets a little horizontal padding with `box-decoration-break: clone`.
10. **Use the design system:** Stick to the existing tokens and avoid generic SaaS template patterns. The design system includes:
    - **Rounded radius scale:** pills (`9999px`) for buttons/tags, about `1.5rem` to `1.75rem` for panels and media frames, about `1rem` for thumbnails. No 0px "brutalist" corners.
    - **Particle background:** the WebGL particle field stays on. Where it hurts readability, fade it softly (depth fade), never switch to dead flat black.
    - **Colours:** void `#09090b`, smoke `#101114`, mist `#eceae6`, ember `#f0742c`, peach `#ffb27a`, rose `#e8508a`, iris `#4d7cff`. Nothing outside this palette.
    - **Type:** Syne (display), Plus Jakarta Sans (body), system monospace only for small data labels.
11. **Keep the focus ring:** Never remove focus indicators without a replacement; style `:focus-visible` in the brand palette.
12. **Nothing scrolls sideways:** No horizontal overflow at 390px or 1440px (`overflow-x: clip`).
13. **No thin small text:** No weights below 400 for text at 14px or smaller.
14. **Urgency in words:** Clear, confident copy; no countdown timers or fake badges.
15. **Full screens in svh:** Full-height sections use `svh`, not `vh`.
16. **Tint shadows on colour:** Shadows on coloured surfaces take that surface's hue, not pure black.
17. **Hang the quote marks:** Blockquotes and testimonials use hanging punctuation.

