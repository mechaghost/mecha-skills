# Asset brief and review

Start with a small spec: intended use; references and provenance; dimensions and which are provisional; origin/up/forward; component names, anchors, intentional gaps and tolerances; export format and destination; target budgets; gameplay camera and acceptance conditions. Agree with the project's existing conventions; there is no universal triangle count, origin, weight rule, or contact tolerance.

## Review evidence

- For modules, test adjacency and attachment coordinates numerically. Allow designed gaps and verify fitting or moving parts in extreme poses; do not force everything to touch.
- For mechanical parts, compare orthographic views at the same scale; for rigs, include representative extremes and motion; for all assets, check silhouettes at gameplay size. Use wireframe or neutral lighting for diagnosis, not as a substitute for the final in-engine check.
- Export into staging, then re-import or inspect the exported format. Record dimensions, triangle/material counts, and what passed. Pixel comparisons are useful with identical framing and settings, but do not certify an asset or compare unrelated views. A second review is useful for high-impact assets; a short measured review is enough for routine props.
- When headless, put options in the correct order and surface script failures: `blender --background --factory-startup --disable-autoexec --python-exit-code 1 --python reviewed-script.py -- ...`. Disabling automatic script execution does not sandbox the explicit script. Blender's current target format conventions matter more than assumptions about its viewport axes.

## Apply to the project, not the export format

- **Unity projects (e.g. Mecha Drive, Paradox Exit):** follow the repo's format and importer. Validate a prop in the intended prefab with its collision and materials, then look at it on the normal camera and target platform. An asset that reads in Blender's studio lighting may disappear on a phone screen.
- **Web:** if the project uses GLB, verify its actual web viewer, download size, material features and texture behavior. Blender procedural shader nodes may need baking or a simpler material.
- **Sprite-based projects (e.g. Mile Marker):** use Blender only where useful for source geometry or sprite rendering. Lock framing and lighting across frames and confirm in the project's actual 2D pipeline. Preserve local reference and asset restrictions.
- **StarGazer:** Blender can help with proportions, silhouettes or reference renders. Keep the Rust voxel/ship-pack authoring and validation path authoritative; do not assume a mesh export is a runtime ship.

## Why this workflow

Inspiration: [Semichenko's Blender workflow](https://x.com/semichenkko/status/2125607927939551327). Adopt the separation between measurement, build and review. Treat showcase results, model preferences and vendor cost claims as anecdotes rather than acceptance evidence. First-party references: [Blender command line](https://docs.blender.org/manual/en/5.1/advanced/command_line/arguments.html), [glTF export](https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html), [Blender Lab bridge warning](https://www.blender.org/lab/mcp-server/).
