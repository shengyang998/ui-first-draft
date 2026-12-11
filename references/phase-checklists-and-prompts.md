# Phase Checklists, Operator Prompts & Worked Example

## 1. Phase Exit Checklists

| Phase | Exit Criteria (Must All Pass) | If Failed -> Rollback Target |
| --- | --- | --- |
| **1. Mechanism & Scene** | Reference clicked/inspected thoroughly; core mechanics + 2–3 flaws listed; Style vs. Quality references separated; abstract mood words translated via Feeling -> Mental Image -> Visual Mechanics; light/dark polarity justified; one-sentence Usage Moment written. | Stay in Phase 1 before writing any UI layout code. |
| **2. Three Divergent Drafts** | Single HTML sandbox shows A, B, C side by side using identical realistic data; passes Blind-Label Test with distinct layout architectures, heroes, and controls; zero reference-site showcase props leaked. | **Full Rebuild** in Phase 2 (discard entire round; do not tweak CSS). |
| **3. Unboxed Product World** | Redundant outer card boxes removed; palette, hero, and controls grounded in the product world; at most **one** realistic/3D hero per screen; hero composition leaves calm space for overlaid controls; bottom void anchored; corner micro-junk deleted. | Fix structural layout or re-compose hero visual in Phase 3 before material polish. |
| **4. 200% Polish & Gate 2** | Real rendered full + 200% zoom screenshots inspected (or explicit Rule 0 unverified notice emitted); high-expression materials restricted to interactive controls while passive cards stay matte; vector icons optically centered; Benchmark-First applied (A finished -> B/C leveled up); Freeze-Lock preserved approved zones. | Return to Phase 4 scoped red-box loop—unless a hidden structural clash surfaces, in which case step back to Phase 3. |
| **5. Cohesion & Lock** | All three variants aligned on a shared canvas at thumbnail zoom; canvas color temperature unified; luminous rim prevents melted bright edges; balanced visual weight across variants; copy/numbers verified; winner picked for multi-screen scalability; **Foundation Lock** documented. | Fix canvas packaging or cross-variant imbalance in Phase 5 before expanding to extra screens. |

---

## 2. Rebuild vs. Refine Decision Matrix

Use this table at **Hard Gate 1** (Phase 2) and in **Rescue Mode**:

| Signal Observed | Call | Action |
| --- | --- | --- |
| Two or more variants share the same lower-half layout with only a swapped top image. | **REBUILD** | Discard the round; enforce three independent architectures from top to bottom. |
| Reference showcase decorations (demo color stripes, specimen banners) are pasted behind product UI. | **REBUILD** | Strip showcase clutter completely and regenerate clean product screens. |
| Two heavy realistic subjects fight in perspective or visual weight (even if textures look glossy). | **STRUCTURAL REWORK (Phase 3)** | Remove the secondary 3D/photo object and replace it with a lightweight native control. |
| Overall layout reads flat, unconvincing, or template-bound after one glance. | **REBUILD** | Reset instead of trying to save the round through 10 rounds of micro-tweaks. |
| Architecture and hero are strong, but buttons show fake borders, misaligned glyphs, or wrong idle state. | **SCOPED FIX (Phase 4)** | Freeze approved layout; issue numbered red-box repairs and verify at 200% zoom. |
| Individual screens look sharp, yet side-by-side canvas colors clash or bright corners melt. | **COHESION PASS (Phase 5)** | Adjust shared canvas warmth, rim light, and bottom CTA weight; keep screen internals intact. |

---

## 3. Domain-Agnostic Operator Prompts

### Phase 1 — Reference Mechanism Extraction (Style-First)
```text
Do not write UI code yet. Open [REFERENCE URL / SCREENSHOTS] in [light/dark] mode and examine every interactive element.
1. Break down the exact material, lighting, and interaction mechanisms that make this reference work.
2. Identify 2–3 weaknesses or showcase-only props that should NOT carry over into a real product UI.
3. Separate what belongs to Style Reference vs. what Quality Reference bar we still need.
4. Propose 2–3 product usage moments where these mechanics solve a real user interaction cleanly.
```

### Phase 1 — Reference Mechanism Extraction (Existing Product)
```text
Do not write UI code yet. Inspect [REFERENCE URL / SCREENSHOTS] in [light/dark] mode, then evaluate it against our product: [PRODUCT + USAGE MOMENT].
1. List the underlying visual and interaction mechanics worth adopting.
2. Flag showcase gimmicks or conflicting patterns we must explicitly avoid forcing onto our product.
3. Translate our desired mood ([2-3 ADJECTIVES]) into Feeling -> Mental Image -> Concrete Visual Mechanics before proposing any layout.
```

### Phase 2a — Three Divergent First Drafts
```text
Build a single self-contained HTML file displaying Variants A, B, and C side by side in [light/dark] mode for [PRODUCT / USAGE MOMENT].
- Use the exact same realistic dataset across all three variants.
- Leave fine token values flexible, but execute to polished high-fidelity product standards—not wireframes.
- Enforce the Blind-Label Test: if I hide the A/B/C titles, each variant must differ cleanly in layout architecture, focal hero, and primary control geometry. No shared lower halves with swapped hero banners.
- Translate [REFERENCE MECHANICS] faithfully without copying showcase decorations or browser-default controls.
```

### Phase 2b — Hard Rebuild Rejection
```text
This round fails the foundation check—do not patch it incrementally. Discard this file and rebuild all three variants from scratch.
Specifically fix these structural failures:
- [e.g., Variant B pasted showcase color stripes behind text.]
- [e.g., All three lower halves collapse into the same generic slider stack and default blue switches.]
- [e.g., Imagery looks muddy and controls feel placeholder-grade.]
Deliver three genuinely independent, production-grade layout directions built around our single Usage Moment.
```

### Phase 3 — Unbox Cards & Single Realistic Hero
```text
The hierarchy is cleaner, but the layout still feels template-bound inside rounded cards with dead space at the bottom.
- Strip redundant rounded outer boxes and nested card frames; let the hero visual sit directly in the page.
- Commit to ONE realistic hero per screen; ensure controls grow out of that scene instead of competing with a second realistic 3D prop.
- Reserve calm negative space in the hero composition for overlaid controls.
- Anchor the bottom void with real primary controls and delete tiny decorative corner text.
```

### Phase 4 — Spec Cross-Check & Freeze-Locked Polish
```text
Before editing, cross-check [STYLE SPEC / DOCS URL] in [light/dark] mode, then inspect full views plus 200% zoomed crops of every interactive control.
Apply material contrast cleanly: keep refractive/high-depth craft strictly on interactive controls while leaving passive content cards matte.
Fix ONLY these numbered defects and freeze everything else—do not delete or simplify any control:
1. [Variant / Element]: [Concrete repair]
2. [Variant / Element]: [Concrete repair]
Re-verify changed areas at 200% zoom afterward (or clearly mark UNVERIFIED VISUALLY if no browser capture tool is available).
```

### Phase 5 — Zoomed-Out Cohesion & Copy Audit
```text
Place Variants A, B, and C together inside a shared 4:3 presentation canvas and inspect at thumbnail scale.
- Harmonize canvas warmth/coolness between page backgrounds and the outer backdrop.
- Add an ultra-thin luminous rim on bright edges so corners stay crisp against a light canvas without heavy dark frames.
- Balance visual anchor weight across variants (consistent bottom primary action count).
- Audit every word, unit, and metric across all screens for realism and internal consistency, then output the Foundation Lock summary.
```

---

## 4. Worked Example (Condensed from `@ianneo_ai`)

*Case: Light-mode Liquid Glass smart-home control home screen (mobile portrait, 3 side-by-side variants).*

1. **Phase 1 (Mechanism + Translation):** Auditing the Liquid Glass spec site in light mode revealed two real requirements: refraction needs meaningful light/color or fine ticks underneath to bend, and the screen needs tactile drag targets. Rather than chasing dark neon "sleekness," the mood translated to *quiet Sunday morning living room -> warm plaster walls, sheer sunlight, clear glass resting on hairline ticks -> warm gallery white canvas, matte passive surfaces, refractive draggable dimmers*.
2. **Phase 2 (Diverge + Rebuild Gate):** Round 1 produced three screens, but Variant B copied orange-blue showcase stripes directly behind text and all three lower halves collapsed into identical sliders and default-blue switches. The entire round was killed and rebuilt cleanly from scratch.
3. **Phase 3 (Unbox + Single Hero):**
   - Variant B's top-down floor plan sat inside a cramped rounded box with dead whitespace underneath -> **unboxed** the floor plan directly onto the canvas with room anchors and full bottom scene/climate controls.
   - Variant A's angled living-room photo pushed the vertical dimmer over busy curtains -> **re-generated** a straight-on white-wall room view leaving clean margin for the slider.
   - Variant C placed a front-facing 3D rotary dial beneath a side-angle pendant lamp -> **removed** the competing 3D dial and replaced it with a lightweight curved dimmer arc under the sole pendant hero.
4. **Phase 4 (200% Audit + Freeze Lock):** 200% zoom caught plastic white outline rings around buttons, sliders stuck translucent while idle instead of solid until dragged, text `+`/`-` characters sitting slightly low, and leftover micro-copy in top corners. Variant A was polished first as the craft benchmark, then B and C matched it using scoped Freeze-Locked edits.
5. **Phase 5 (Canvas Cohesion):** Viewing all three in a 4:3 frame exposed a cool/warm canvas mismatch and two dark switches weighing down the bottom of Variant B. Unifying warm-white tone, adding a crisp luminous perimeter hairline, removing the duplicate bottom toggle, and checking all temperatures/labels locked the foundation—making expansion to three full screens and micro-motion straightforward afterward.

---

## 5. Optional Extension: Restrained Micro-Motion (Post-Foundation Only)

Add micro-motion *only* after the Phase 5 Foundation Lock passes. Use these constraints:

```text
Add a restrained micro-motion pass on top of the locked design:
- Zero idle bounce, jitter, or decorative wiggle.
- Trigger subtle, smooth transitions strictly on real user taps, drags, and state switches.
- Keep drag controls tracking 1:1 with the pointer throughout the gesture.
- Transition positions and states continuously with no sudden layout jumps.
```
