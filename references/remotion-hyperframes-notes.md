# Remotion / HyperFrames Implementation Notes

## Remotion prompt notes

Include these when the output prompt is meant for Remotion:

- Use `AbsoluteFill` for full-frame layouts.
- Use `Sequence` for scene and word-level timing.
- Use `useCurrentFrame`, `interpolate`, and `spring` for deterministic animation.
- Use CSS transforms for scale, translate, rotate, and pseudo-camera moves.
- Use opacity and `filter: blur()` for depth and motion blur simulation.
- Use SVG or div `scaleX` for line/connectors/underline drawing.
- Use reusable components for cards, chips, widgets, and captions.
- Ensure text settles before scene cuts.

## HyperFrames prompt notes

Include these when the output prompt is meant for HyperFrames:

- Build with HTML/CSS scene containers and a seekable GSAP timeline.
- Use `data-start`, `data-duration`, and `data-track-index` for scene layers.
- Keep CSS initial states explicit.
- Register timeline with `window.__timelines[compositionId] = tl`.
- Prefer deterministic timeline animation over React state or async side effects.
- Use semantic DOM classes for reusable components: `.card`, `.chip`, `.status-dot`, `.dashboard`, `.headline`.
- Animate with GSAP tweens/staggers mapped to scene timestamps.

## Cross-framework motion equivalents

- Remotion `Sequence` → HyperFrames scene div with `data-start` / `data-duration`.
- Remotion `spring` → GSAP back/elastic/custom ease, used carefully.
- Remotion `interpolate` → GSAP timeline tween with exact start/end values.
- Remotion `AbsoluteFill` → full-frame CSS absolute stage layer.
- Remotion word reveal sequences → DOM spans staggered on a GSAP timeline.
