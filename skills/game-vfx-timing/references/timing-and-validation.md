# Timing and validation for real-time game effects

## What the reference actually demonstrates

[VFX Apprentice's David Jak assignment on X](https://x.com/VFXApprentice/status/2126014782830412001) is about studying a reference, making its timing visible, and reusing the lesson in original work. The public clip shows three views of the same short effect, not three mandatory deliverables:

- **About 0:00-0:09:** A playhead moves through separate source/cast and target/impact tracks. Regular and changing rhythms, brief holds, sharp onsets and lower-energy tails overlap instead of forming one undifferentiated burst.
- **About 0:09-0:16:** An intensity envelope shows the same timing as relative peaks, valleys and a longer final crest. The axis is relative, not measured brightness.
- **About 0:16 onward:** Green outlines and arrow/swirl sketches show how shapes and directions carry the viewer's eye. This spatial pass explains a different part of the read than the timing curve.

These are observations of the visuals and post, not quotations or a transcript. The exact timing and hit rules of the original effect are not prescriptions for another game. See the instructor's [exercise and course](https://www.vfxapprentice.com/courses/intensity-timing-games-vfx) and [timing article](https://www.vfxapprentice.com/blog/the-soul-of-effects-what-is-timing-in-vfx) for related instruction.

## A worksheet worth keeping

Effect and player decision: __. Normal camera / zoom / display: __. Game clock and event owner: __. Expected max overlap: __. Target hardware and existing frame budget: __.

| Event-relative beat | Primary cue | Secondary layer | What to verify |
| --- | --- | --- | --- |
| Warning begins (if needed) | Direction or footprint at game-authoritative onset | Low-energy buildup | A player can see the warning with the HUD and nearby effects |
| Active or contact | Local directional impact or unchanged active footprint | Audio transient, small accents | Align contact/hitbox/event and cue; distinguish active from residue |
| Follow-through | Clean dropout of dangerous shape when authority ends | Fading chips, smoke, streaks | Tail does not imply more damage or hide the next decision |
| Interrupt/reuse | Clear or reset obsolete cues | Reset emission, local timers, trails | No stale frames, pooled residue or double fire on replay/resume |

Use seconds plus captured frames at the target capture rate if useful. Label relative intensity or motion, not fake lux numbers. A very short impact flash is not universally better: a warning may need a readable duration, a sustained beam needs coherent start/hold/end, and ambient VFX may have no hard peak. A caption or muted playback can test whether the effect relies on audio alone.

## Implementation routes

- **Unity:** Read the project's version, pipeline and target platforms. In an existing Particle System, use curves over lifetime and keep the gameplay event outside visual modules. Existing sprite/mesh/shader passes are valid alternatives. Use VFX Graph only when the current renderer, platform and build support it and the measured case warrants it. Reuse existing pools; clear emitter age/trail state on recycle. [Unity particle module curves](https://docs.unity.com/en-us/engine/6000.6/manual/visual-effects/particle-systems/varying-particle-system-properties-over-time).
- **Unreal:** Reuse project Niagara modules and scalability categories. Start with existing emitters, bounds, per-platform effect settings and narrow profiling. Cull decorative work before cues that communicate danger. [Epic Niagara scalability](https://dev.epicgames.com/documentation/unreal-engine/scalability-and-best-practices-for-niagara).
- **Godot:** Select local or world coordinates intentionally for moving emitters and trails. Preserve intended visibility bounds; benchmark the renderer and target before selecting GPU particles or long trails. [Godot GPUParticles2D](https://docs.godotengine.org/en/stable/classes/class_gpuparticles2d.html).
- **Phaser or custom browser/Rust renderer:** Use the renderer's established timeline/clock, lifetime/easing, and recycling mechanism; never spawn from a render callback each frame. Exercise real browser/mobile quality settings and worst-case device pixel ratio. [Phaser particles](https://docs.phaser.io/phaser/concepts/gameobjects/particles).

## Review gates

1. **Gameplay read:** Show a normal-speed before/after at regular viewpoint plus a crowded replay. A/B one variable (onset, peak contrast, footprint or tail). Align to actual contact, play state or event overlay. Validate low effects and muted sound for essential cues. Inspect from each supported view if the game changes camera.
2. **Comfort/accessibility:** Don't rely on color, sound, shake or flashing alone. Preserve shape/position and timing when secondary motion and post effects are reduced. Default away from full-screen flashes and assess cumulative bright areas and overlapping/repeated effects. If the design needs a flash, use the project safety test and the relevant published platform guidance, not a particle-count rule. [Xbox: additional cue channels](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/103), [motion](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/117), [photosensitivity](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/118).
3. **Cost:** Measure before/after in the same build, device, camera, scene and representative event count. Record CPU/GPU frame time (including a tail percentile or worst burst), plus draw/particle count or overdraw where the profiler can measure it. Cut distortion, screen coverage and decorative layers before gameplay information. Verify no stale trails, unbounded emissions, or duplicate event subscriptions when paused, replayed or reused. One desktop capture is not mobile evidence.

[Riot's production clarity guidance](https://www.leagueoflegends.com/en-us/news/dev/clarity-in-league/) corroborates accurate hit areas, hierarchy and minimizing visual noise. The [GDC practitioner slides](https://media.gdcvault.com/gdc2017/Presentations/Chamberlin_Keyser_ArtisticPrinciplesVFX.pdf) illustrate intensity over time for different threat levels; this is practitioner guidance, not a controlled comparison or independent confirmation of the classroom method. Engine documentation proves relevant controls exist, not that a particular technique will look or run better. Test within each game.

## Examples for the studio, not requests to modify these projects

- **Mecha Drive:** Trigger the dominant impact at first contact. Keep sparks and debris below the read of the remaining driveable lane; collision feedback is the goal, not a new dodge prompt.
- **Mecha Soldat:** Keep a proposed Cable Widow warning readable through the existing avoidance window. Remove damage-like light when the actual window ends; trim residue at low settings, not the tell.
- **Paradox Exit:** Pulse directional chips on the existing mining hit/break events; let softer dust follow without burying ledges. Tie jetpack emission to the active thrust state rather than a screen flash.
- **Mile Marker / Rain Check / Seedlight:** Use softer, staggered ambient rhythms and keep the scene's focal point. More contrast and faster timing do not automatically improve an ambient or narrative beat.
