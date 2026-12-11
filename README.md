# ui-first-draft

An agent skill for crafting a strong **0-to-1 UI first draft** before scaling to multiple screens or production engineering.

Dumping a viral style link or screenshot into an AI model usually produces copied showcase decorations, cramped card templates, plastic materials, and endless shadow-tweaking on top of a weak layout. `ui-first-draft` replaces one-shot prompt guessing with a five-phase workflow, hard kill-or-rebuild gates, honest visual verification rules, and freeze-locked local polish.

## Overview

| Phase | Core Focus | Gate / Guardrail |
| --- | --- | --- |
| **1. Mechanism & Scene** | Deconstruct reference light, material, and interaction mechanics plus 2–3 flaws; separate Style vs. Quality references; translate mood adjectives into concrete mechanics. | No UI code before anchoring polarity and one Usage Moment. |
| **2. Three Divergent Drafts** | Render Variants A, B, and C side by side in a single self-contained HTML sandbox using identical realistic data. | **Hard Gate 1 (Kill or Keep):** Fail the Blind-Label Test or leak demo clutter -> discard and rebuild from scratch. |
| **3. Unboxed Product World** | Strip redundant card borders, derive controls from the product environment, reserve clean hero space for overlaid controls, and anchor bottom voids. | Max **one** realistic/3D hero object per screen. |
| **4. 200% Visual Polish** | Inspect full and 200%-zoom rendered crops; keep expressive materials on interactive controls only; polish Variant A first as the benchmark, then level up B and C. | **Hard Gate 2 (Red-Box Review + Freeze Lock):** Edit only flagged items; never silently delete hard controls. |
| **5. Cohesion & Lock** | View all three side by side at thumbnail scale; unify canvas temperature, luminous perimeter rims, bottom weight, and copy; pick the winner for scalability. | Output a **Foundation Lock** before multi-screen expansion or micro-motion. |

## What This Skill Refuses to Do

- **Fake visual checks from source code:** If no browser or screenshot tool is available, the agent must emit `UNVERIFIED VISUALLY — manual browser check required` instead of guessing alignment or border craft from HTML/CSS.
- **Patch broken foundations:** Weak layouts get rebuilt cleanly in Phase 2 instead of accumulating 15 rounds of conflicting CSS patches.
- **Silently downgrade difficult controls:** Local Phase 4 fixes respect Freeze-Lock rules and preserve every approved zone intact.
- **Self-excuse in autonomous mode:** When the user asks for an unattended first pass, visual triage uses an isolated fresh-context critic that sees only rendered screenshots and never reads generation rationales.

## Install

Works across **Claude Code**, **Codex**, **Kiro CLI**, **Antigravity / Gemini**, **OpenCode / omp**, and any harness reading `~/.agents/skills`.

```bash
git clone https://github.com/shengyang998/ui-first-draft
cd ui-first-draft
./install.sh
```

Target specific harnesses if needed:

```bash
./install.sh --claude --codex
./install.sh --all
```

## Usage

Invoke `/ui-first-draft` (or `$ui-first-draft` in Codex) across three entry modes:

- **From Reference:** `"/ui-first-draft study this light-mode spec site and craft three divergent first-draft concepts for a desktop audio mixer"`
- **From Product Brief:** `"$ui-first-draft design a 0-to-1 first draft for a personal finance check-in app—help me set style/quality criteria first"`
- **Rescue / Critique Draft:** `"/ui-first-draft audit my current landing screen HTML and tell me whether to rebuild or apply scoped red-box fixes"`

## Files

```text
ui-first-draft/
├── SKILL.md                                  # Core workflow, Rule 0, 3 modes, 2 hard gates, isolated critic
├── references/
│   ├── visual-critique-lexicon.md            # Symptom-to-fix diagnostic table + red-box feedback template
│   └── phase-checklists-and-prompts.md       # Exit criteria, rebuild matrix, prompts, worked example, micro-motion
├── install.sh                                # Multi-harness installer
├── README.md
└── LICENSE                                   # MIT
```

## Credits

Workflow principles and worked case study adapted and generalized from Ian (`@ianneo_ai`):

- Core article: [Don't throw reference images straight to AI — how to craft a high-quality 0-to-1 first draft](https://x.com/ianneo_ai/status/2131337752050639230)
- Companion posts:
  - [Light-mode Liquid Glass smart home (3 first-draft layouts)](https://x.com/ianneo_ai/status/2129499012562919492)
  - [Expanding the locked direction to 3 screens](https://x.com/ianneo_ai/status/2129810458098254072)
  - [Restrained micro-motion pass](https://x.com/ianneo_ai/status/2129927864095248680)

This repository distills those practical lessons into a model-agnostic, style-agnostic, stage-gated agent workflow.

## License

MIT
