---
name: remotion-hyperframes-prompt-architect
description: Create, critique, refine, or convert structured video prompts/creative briefs for Remotion or HyperFrames videos, especially SaaS/product ads, kinetic typography, product launch films, UI motion, scene-by-scene scripts, and render-ready motion design specs. Use when the user asks for a prompt, video concept, Remotion/HyperFrames brief, storyboard, scene plan, or reusable prompt structure for video generation.
---

# Remotion / HyperFrames Prompt Architect

Use this skill to produce structured, implementation-aware video prompts for Remotion or HyperFrames.

## Core job

Turn a rough idea into a clear creative + technical prompt that another agent can use to build a video.

The output should usually be a JSON-style brief with:

1. `project` — name, format, goal, duration, fps, aspect ratio, resolution.
2. `brand_style` or `style_direction` — visual language, colors, typography, UI motifs, avoid-list.
3. `motion_language` — pacing, transitions, easing, camera/depth behavior, kinetic type rules.
4. `script` or `text_sequence` — voiceover and/or on-screen text.
5. `scenes` — timestamped scene-by-scene visual + animation instructions.
6. `component_library` — reusable UI/video elements.
7. `implementation_notes` — Remotion/HyperFrames-specific guidance.
8. `final_output_requirements` — non-negotiable acceptance criteria.

## Workflow

### 1. Identify the creative mode

Choose one primary mode:

- **Website-matched SaaS ad** — calm premium UI, brand-faithful cards, navs, CTAs.
- **Agency kinetic typography** — oversized cropped text, fast cuts, palette inversions, outline text layers.
- **Cinematic product launch** — depth, glass UI, slow dolly/parallax, elegant reveals.
- **Startup keynote reveal** — energetic UI choreography, snap zooms, component bursts, dashboard showcases.
- **Custom mode** — define a distinct visual metaphor instead of copying prior patterns.

If the user did not specify a style, recommend one based on audience and goal.

### 2. Preserve brand constraints

For brand videos, include:

- Exact or approximate brand colors.
- Typography direction.
- UI element language.
- Things to avoid.
- Site/product references if available.

Never default to generic neon/cyberpunk tech visuals unless explicitly requested.

### 3. Design for implementation

Make prompts executable, not just poetic.

For **Remotion**, include notes like:

- Use `AbsoluteFill`, `Sequence`, `spring`, `interpolate`, `useCurrentFrame`.
- Use timed sequences for word/card/chip reveals.
- Simulate depth with scale, translate, opacity, blur, and shadows.
- Use CSS masks/clipping for text reveals.
- Keep final holds readable.

For **HyperFrames**, include notes like:

- Use HTML/CSS scene layers with timeline-driven GSAP animation.
- Use `data-start`, `data-duration`, and scene containers.
- Register a paused GSAP timeline for seekable rendering.
- Prefer deterministic, timeline-based animation over runtime state.
- Use reusable DOM components for cards, chips, dashboards, captions, and status widgets.

Read `references/remotion-hyperframes-notes.md` when the prompt must include framework-specific implementation detail.

### 4. Make each video distinct

Avoid reusing the same structure repeatedly. Vary at least three of:

- Visual concept/metaphor.
- Scene layout system.
- Motion language.
- Typography behavior.
- Color rhythm.
- UI component choreography.
- Audio/SFX direction.
- Opening and ending composition.

If asked for multiple concepts, make each direction clearly different.

### 5. Use the prompt schema

For full JSON templates and field definitions, read `references/prompt-schema.md`.
For style patterns and examples, read `references/style-directions.md`.
For typographic animation, transitions, kinetic motion, or premium motion-vocabulary requests, read `references/motion.md` and use its terms explicitly.

## Output rules

- Prefer valid JSON when the user asks for a prompt to paste into another agent.
- Keep scene timing totals aligned with `duration_seconds`.
- Include specific colors, typography, and motion verbs.
- For motion-heavy prompts, name the exact motion vocabulary: e.g. horizontal slam, scale punch, blur snap, duplicate outline lag, mask wipe, grid reveal, card morph, chip cascade.
- Translate cinematic ideas into code-renderable primitives: CSS transforms, masks, SVG paths, repeated text layers, cards, chips, grids, and deterministic particles.
- Include an avoid-list to prevent generic outputs.
- Include final acceptance criteria.
- Do not over-specify implementation if the user only wants a creative concept.
- Do not claim actual render success unless you rendered or inspected output.
