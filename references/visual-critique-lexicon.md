# Visual Critique Lexicon

Use this field guide during Phase 3 and Phase 4 to turn vague visual discomfort into concrete structural or craft repairs.

## Structural vs. Polish Triage

Before adjusting shadows, blurs, radii, or colors, answer two questions:

1. **Do two heavy visuals compete, or does the lower half collapse into generic cards?** -> **Structural problem.** Stop tuning CSS shaders or shadows and fix layout hierarchy or hero count first (Phase 2/3).
2. **Are hierarchy, hero focus, and whitespace rhythm solid, with only edges, alignment, or materials reading rough at 200%?** -> **Polish problem.** Apply Freeze-Locked local fixes (Phase 4).

---

## Symptom-to-Fix Translation Table

| Vague Reaction | Likely Root Cause | Concrete Fix Instruction | Trap to Avoid |
| --- | --- | --- | --- |
| **Cramped / Template-y / Boxy** | Half-cropped top media stuck inside a rounded box; nested card stacks with repetitive paddings and borders. | Remove outer rounded container boxes around the hero; let the primary scene or diagram sit directly on the canvas and rebuild subordinate controls cleanly below. | Adding softer shadows or changing corner radius from `16px` to `24px` while leaving the card boxes intact. |
| **Plastic / Fake Glass / Cheap Sheen** | Solid white opaque borders mimicking highlights; uniform backdrop blur plastered over passive cards; interactive translucency stuck on while idle. | Strip fake white outline strokes; build glass depth from directional specular rims and true contrast over underlying light/ticks; restrict refractive materials to interactive controls and keep passive cards matte; keep idle sliders solid and transition to translucent only while dragged. | Cranking `backdrop-filter: blur(...)` higher or stacking white box-shadows on every panel. |
| **Floaty / Ungrounded / Sparse Bottom** | Large empty bottom region paired with tiny, low-contrast decorative micro-labels stuffed in corners. | Delete unreadable decorative micro-copy in corners and anchor the bottom with real, useful primary actions or scene switches sized for thumb reach. | Filling empty space with meaningless status badges or fake metadata just to reduce whitespace. |
| **Muddy / Dirty / Over-worked** | Stacked gray drop shadows, gray-tinted background fills, or cool UI pages sitting on a warm presentation backdrop. | Lift backgrounds cleanly to intentional warm or cool whites; unify canvas color temperature; use hairline brightness contrast and clean spacing instead of smudgy multi-layer gray shadows. | Darkening the whole canvas to "muddy gray" so edges stay visible. |
| **Competing Heroes** | Two photorealistic or high-detail 3D subjects sharing the same viewport with clashing perspectives (e.g., side-angle pendant lamp above a front-facing 3D rotary dial). | Keep at most **one** realistic hero object per screen; demote or remove the competing 3D prop and replace its function with a lightweight native control shaped to match the primary hero. | Tuning materials (brushed aluminum vs. ceramic) on the second 3D object instead of removing the clash. |
| **Controls Colliding With Imagery** | Overlaid sliders or pills crossing busy photo details, edges, or tilted perspective lines. | Re-generate or re-crop the hero visual from a flatter, calmer perspective with intentional clean wall/canvas margin reserved specifically for control placement. | Slapping a dark scrim or heavy blur pill behind controls to rescue a badly composed hero image. |
| **Looks Slightly Off-Center / Sinking** | Mathematical vertical/horizontal CSS centering on asymmetric icons, play/plus glyphs, or curved handles; raw text `+`, `-`, `x` characters instead of icons. | Replace text characters with true vector SVG glyphs matching stroke weight; nudge icons and curved slider thumbs optically upward/inward by `0.5px–2px` until visually balanced. | Relying on `align-items: center` proof in DevTools while ignoring how the eye perceives weight. |
| **Bright Edges Melting Into Canvas** | Light-mode screen edges blending into a light presentation canvas when viewed zoomed out at thumbnail size. | Add a subtle `1px` crisp luminous highlight rim (or delicate tonal step) along the screen perimeter so silhouettes stay legible at thumbnail scale without looking boxed. | Adding heavy dark-gray frames or dropping the page background back into dull gray. |
| **Bottom-Heavy / Unbalanced Weight** | One sibling variant stacks two high-contrast dark controls at the bottom while siblings have one. | Standardize bottom visual anchors across variants—keep one dark primary CTA per screen and convert redundant bottom toggles into lighter secondary controls or remove duplicates. | Making all controls mid-gray to hide weight imbalance, killing primary CTA hierarchy. |
| **AI-Default Aesthetic** | Unprompted dark-mode slate + glowing purple/cyan gradients; browser-default blue switches; copied showcase color strips behind readable UI text. | Reset to product-authentic polarity; strip all showcase demo props; style every toggle, track, and pill intentionally within the product's physical palette. | Prompting "make it look more futuristic or sleek," which reinforces the exact same AI clichés. |

---

## Red-Box Feedback Template (Phase 4)

Copy and adapt this template when issuing scoped visual edits so the agent fixes exact defects without altering approved regions:

```text
Cross-check against [style reference / spec URL] in [light/dark] mode before editing.
Fix ONLY these numbered issues; freeze every other region, layout, and approved component as-is—do not delete or simplify any existing control to work around a defect:

1. [Exact element & location, e.g., Top-right pill button]: [Symptom -> fix, e.g., Strip the opaque white plastic border; align vertically with the right slider track.]
2. [Exact element & location, e.g., Vertical brightness slider]: [Symptom -> fix, e.g., Keep track solid off-white at rest and switch to translucent refraction only during active drag.]
3. [Exact element & location, e.g., Top-left header]: [Symptom -> fix, e.g., Remove leftover decorative micro-label; replace text +/- with crisp SVG icons and nudge optically center.]

After editing, re-render and verify each changed area at 200% zoom (or report clearly if visual capture is unavailable).
```
