---
name: game-vfx-timing
description: Design, implement, and review real-time game VFX timing and readability for hits, abilities, telegraphs, trails, motion, UI feedback, or ambient effects. Use for diagnosing muddy effects, adapting a reference, shaping timing curves, or optimizing effects without losing gameplay cues. Not for cinematic compositing or unrelated graphics work.
---

# Game VFX timing

Make the action legible at the game's normal camera before adding polish. Reference analysis is a way to learn a timing relationship, not a recipe for copying assets or moving gameplay windows.

1. **Name the read and its event.** What does the player need to see: direction, area, contact, danger window, state change, or mood? Locate the existing simulation/animation event and clock. Treat damage, hit area, collision and cancel/recovery windows as gameplay authority. A residual glow never extends damage. For ambient work, identify the scene's focal point instead of inventing a gameplay event.
2. **Diagram one reference when it helps.** Use the smallest useful view: labeled beats, a relative intensity envelope, or directional/shape sketches. Align separate tracks for source, moving effect, target/contact, and sound if needed. Look for absence and contrast as well as the peak. Mark what is observed versus inferred. Transfer a relationship such as a held warning followed by a sharp local strike, not the reference's frames, palette, assets or identity.
3. **Make a readable block-in.** Use a simple shape and value contrast, then stage anticipation, active cue, clean release and optional residue. These beats are choices, not requirements. Fast repeated hits, continuous thrust, and ambient motion need different rhythms. Give only the most important simultaneous cue the strongest contrast. Design lower-effects and reduced-motion variants to preserve the same essential cue, footprint and timing.
4. **Connect to the project's renderer and cadence.** Reuse its existing signals, curves, pool and quality settings. Keep presentation separate from game state. Avoid per-frame spawns and unnecessary screen coverage. Verify pause/resume, reuse, interruption, timescale and replay paths where applicable. Never assume a render feature is available on mobile or web without checking the target.
5. **Prove the result at play speed.** Compare before/after at the normal camera, with HUD and worst plausible clutter. Capture a slowed event-aligned view only for diagnosis. Verify cue onset/offset and footprint against debug events, then check reduced settings and the existing CPU/GPU budget on a representative low-spec target. Measure one change at a time if the cause is unclear. Report missing evidence as unverified.

For an effect brief, timing worksheet, implementation routes, QA and source notes, read [references/timing-and-validation.md](references/timing-and-validation.md). Follow the project's current instructions and tested delivery workflow. This skill does not authorize gameplay, deployment, or unrelated settings changes.
