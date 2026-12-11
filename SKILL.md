---
name: ui-first-draft
description: Craft a strong 0-to-1 UI first draft before scaling to multiple screens or production code. Enforces reference mechanism deconstruction, three genuinely divergent side-by-side variants, hard kill-or-rebuild gates, template-card removal with a single realistic hero, honest 200%-zoom visual verification, freeze-locked local polish, and zoomed-out canvas cohesion. Use when designing a new screen from scratch, translating a visual reference into a real product UI, or rescuing a generic or plastic AI-generated UI draft.
---

# UI First Draft (0-to-1)

A weak first draft cannot be rescued by 20 rounds of tweaking shadows and colors. The first draft locks the tone, layout grammar, and craft bar for every screen that follows.

Do not dump a reference link or screenshot into code generation and accept the first clean-looking output. Run five disciplined phases, enforce hard rebuild gates when the structure misses, and verify real rendered pixels before locking the foundation.

## Rule 0 — Honesty & Authority Boundaries

1. **Never fake visual inspection.** Check available browser or screenshot tools first (Aside browser, Playwright, headless Chrome). Claim visual verification *only* after rendering the UI and inspecting actual full-frame and 200%-zoom screenshots. When no rendering tool is available, declare `UNVERIFIED VISUALLY — manual browser check required`, return the exact preview path and an inspection checklist, and never infer alignment, border quality, or optical balance from HTML/CSS source code alone.
2. **Never patch a broken foundation.** When layout divergence, spatial hierarchy, or hero clarity fails, discard the round and rebuild from scratch instead of micro-tweaking colors or shadows.
3. **Respect human taste gates.** Stop at **Hard Gate 1** (Rebuild vs. Keep) and **Hard Gate 2** (Red-Box Review + Freeze Lock) unless the user explicitly asks for an autonomous first pass—in which case run the [Optional Isolated Visual Critic](#optional-isolated-visual-critic) before proceeding.

## Entry Modes

Pick the mode matching what the user supplies:

1. **From Reference** — The user provides a style URL, design spec site, or screenshots. Start at Phase 1 by opening/studying the live reference and separating transferable mechanics from showcase props.
2. **From Product Brief** — The user has only a product concept and target surface. Map the product's physical or domain world to concrete visual mechanics (canvas tone, light, surface contrast, signature control) and propose explicit style and quality criteria before writing layout code. Guard against AI defaults (unprompted dark backgrounds paired with glowing neon gradients).
3. **Rescue / Critique Draft** — The user brings an existing flat, plastic, or generic draft. Evaluate it top-down against the **Judgment Hierarchy** below first, then issue a clear **Rebuild** vs. **Scoped Fix** verdict before editing anything.

## Information Separation & Judgment Hierarchy

Keep four input categories strictly separate so neither you nor the layout conflates them:

- **Style Reference**: Material physics, light behavior, and interaction mechanics (e.g., how refraction or depth behaves).
- **Quality Reference**: Overall craft precision, typography discipline, and finish level. One reference link rarely supplies both style and quality; ask for or state a separate quality anchor when needed.
- **Product Reality**: One concrete usage moment plus one shared dataset (real copy and plausible metrics, identical across variants).
- **Frozen Regions**: Specific components, proportions, or pages the user approved—locked against unrequested edits.

Evaluate every round strictly in this priority order. Lower-level polish never saves a failed higher level:

1. **Mechanism & Scene Fit** (Phase 1)
2. **Structural Divergence & Zero Demo Clutter** (Phase 2)
3. **Hero Clarity & Unboxed Framing** (Phase 3)
4. **Material Restraint & Optical Precision at 200%** (Phase 4)
5. **Zoomed-Out Canvas Cohesion & Multi-Screen Scalability** (Phase 5)

---

## Five-Phase Workflow

### Phase 1 — Deconstruct Reference & Anchor the Scene (No UI Code Yet)

1. **Inspect the reference thoroughly.** Click through a live URL in the target light/dark mode or inspect every provided frame. List (a) the exact material, lighting, and interaction mechanisms that make it work, and (b) 2–3 weaknesses or showcase-only gimmicks to discard.
2. **Separate Style from Quality.** Note what you are borrowing from the style reference vs. what quality bar anchors typography, spacing, and crispness.
3. **Translate mood words into mechanics.** Never feed raw adjectives (*clean, premium, airy, relaxed*) straight into generation—models collapse those into dark-mode neon gradients. Translate every mood keyword down three rungs:
   - **Feeling** -> *Sunday morning standing in a quiet sunlit living room*
   - **Mental Image** -> *sheer white curtains, warm plaster wall, one bevelled glass dial resting over fine hairline ticks*
   - **Visual Mechanics** -> *warm off-white gallery canvas, restrained low-contrast grays, matte background cards, refractive edges reserved strictly for draggable controls*
4. **Commit to light or dark.** Tie polarity to the real usage environment rather than AI habit.
5. **Write one Usage Moment sentence.** Specify who opens the screen, where they are, what they scan in the first second, and the primary gesture they make.

### Phase 2 — Three Divergent First Drafts + Hard Gate 1 (Kill or Keep)

1. **Keep micro-tokens loose in Round 1.** Do not over-constrain border radii, exact font steps, or pixel spacing yet; tight token specs freeze weak compositions early.
2. **Explore in a zero-sunk-cost single HTML sandbox.** Render **Variants A, B, and C side by side** in one self-contained HTML file using the **exact same realistic dataset**. Build to finished product fidelity—never rough grey wireframes. *(For native mobile/desktop apps or component libraries, keep exploration in this single HTML sandbox until the foundation passes Phase 5, then port cleanly to the target stack.)*
3. **Enforce the Blind-Label Test.** Cover the variant headers (`A`, `B`, `C`). Each variant must be unmistakable from layout architecture, focal hero, and primary control geometry alone. Swapping only the top illustration while keeping identical sliders and default-blue toggles below fails immediately.
4. **Strip reference demo clutter.** Never copy showcase backgrounds, specimen color bars, or presentation badges behind live UI copy.

> **HARD GATE 1 — Kill or Keep**
> Inspect rendered full views (or follow Rule 0 if headless inspection is unavailable) and evaluate with the **Rebuild vs. Refine Matrix** in [references/phase-checklists-and-prompts.md](references/phase-checklists-and-prompts.md). If the foundation lacks conviction, two or more variants converge below the fold, or showcase props leak in, **discard the entire round** and rebuild from scratch with explicit rejection notes.

### Phase 3 — Break Template Cards & Grow Controls From the Product World

1. **Unbox cramped template stacks.** Remove redundant rounded outer frames, half-cropped hero boxes, and stacked mini-cards that make the layout read like a generic starter template.
2. **Derive every element from the product world.** Palette, hero subject, and signature controls must belong to the scene (e.g., daylight walls for neutral tones, real physical color-temperature spectrums for warmth/cool accents, controls shaped around the physical thing being adjusted).
3. **Enforce the Single Realistic Hero Rule.** Allow **at most one** photorealistic or heavy 3D hero object per screen. Two realistic objects with competing camera angles or visual weight always fight; fix the layout structure (replace one with a lightweight custom control) rather than endlessly tuning surface shaders.
4. **Compose imagery for controls.** When generating or cropping hero visuals, deliberately reserve clean negative space and matching perspective for overlaid controls so sliders or pills never collide with busy curtains, walls, or edges.
5. **Fix density and dead voids.** Delete unreadable decorative micro-copy tucked into corners, and ground empty bottom voids with genuine interactive controls.
6. *Unblock tactic:* If stuck in card grids, inspect 2–3 mature adjacent-category apps (e.g., via Mobbin or a personal swipe file) strictly for layout hierarchy and whitespace rhythm—never copy their branding or content.

### Phase 4 — 200% Visual Self-Audit & Hard Gate 2 (Scoped Red-Box Polish)

1. **Step 4a — Honest 200% Self-Audit.** Render in a real browser and inspect full frames plus **200%-zoom crops** of controls, corners, icons, and headers (or emit the Rule 0 unverified notice). Whenever an online spec or documentation site exists for the target material or system, cross-check live implementation against those real specs before editing.
2. **Material Restraint Ratio.** Reserve high-expression effects (refraction, layered depth, specular highlights, blur) strictly for **interactive controls** (sliders, toggles, action pills). Keep passive containers clean and matte so contrast pops. Also bind active states properly—controls that look transparent or lit only while dragged must stay solid and legible at rest.
3. **Optical Alignment Over Math.** Mathematical CSS centering often leaves icons and curved slider handles looking low to the human eye. Replace plain text symbols (`+`, `-`, `x`) with crisp vector icons and apply subtle optical offsets where gravity pulls visually.
4. **Benchmark-First Sequencing.** Never polish all three variants simultaneously. Bring **one variant** to full production craft first, lock it as the benchmark, and then level up the other two to match its finish.

> **HARD GATE 2 — Red-Box Review + Freeze Lock**
> Present full views and 200% detail crops so the user can circle exact defects. Use [references/visual-critique-lexicon.md](references/visual-critique-lexicon.md) to translate vague reactions (*plastic, cramped, floaty, off-center*) into surgical fixes. During every local polish pass, enforce **Freeze-Everything-Else**:
> - Edit *only* the flagged defects and regions.
> - Never silently delete or downgrade a hard-to-render control just to make a defect disappear.
> - Re-verify every changed crop at 200% zoom afterward.

### Phase 5 — Zoom-Out Side-by-Side Cohesion & Lock the Foundation

1. **Inspect on one shared canvas.** Place all three variants side by side inside a unified presentation frame (e.g., 4:3) and view them zoomed out at thumbnail scale.
2. **Fix macro cohesion issues invisible up close:**
   - Harmonize canvas warmth/coolness across screen backgrounds and the outer presentation backdrop.
   - If bright corners disappear into a light backdrop, add an ultra-thin luminous hairline rim rather than reverting to muddy gray fills or heavy dark borders.
   - Balance visual anchors across siblings (for example, keep a consistent single dark primary action at the bottom instead of two competing dark pills).
3. **Run a full copy and data audit.** Check every heading, unit, label, and number across variants for clarity, domain realism, and internal consistency.
4. **Select the winner by scalability.** Pick the direction with the cleanest structural bones for multi-screen expansion—not just the flashiest first-second hook.
5. **Output the Foundation Lock.** Summarize in 5 tight bullets: (a) canvas polarity & temperature rule, (b) material budget (interactive vs. passive surfaces), (c) hero framing & control-space rule, (d) icon & optical alignment standard, and (e) chosen variant + rationale. Only after locking this foundation should you expand to secondary screens or add restrained micro-motion (see [references/phase-checklists-and-prompts.md](references/phase-checklists-and-prompts.md)).

---

## Optional Isolated Visual Critic

Use this protocol *only* when the user explicitly requests an autonomous pass without stopping at human gates, or wants an objective pre-filter before reviewing:

- Invoke a **fresh-context subagent** (never self-critique in the same drafting context, where prior reasoning defends weak choices).
- **Allowed inputs:** Rendered full-frame screenshots, 200% zoom crops, reference images/specs, and the five-level Judgment Hierarchy.
- **Forbidden inputs:** Generation prompts, author explanations, design rationale, or HTML/CSS source justifications.
- **Required output:** `VERDICT: PASS | REBUILD | SCOPED_FIX` plus a terse list of element + location defects mapped to [references/visual-critique-lexicon.md](references/visual-critique-lexicon.md).
