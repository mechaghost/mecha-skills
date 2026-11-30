---
name: game-blender-workflow
description: Plan, build, and verify Blender assets for games with measurable briefs, repeatable Python builds, matched-camera reviews, and in-engine checks. Use for new or materially changed meshes, kits, rigs, and asset pipelines; not for a simple one-off format swap.
---

# Game asset authoring in Blender

Use the project's asset rules first. Prefer Blender as a repeatable asset workbench, not a mandatory replacement for an existing editor, voxel pipeline, or hand-authored source. Use the installed Blender inspection/export skill for routine file operations when available.

1. **Specify before modeling.** Record target use and gameplay camera, units and axes, intended size, pivot and attachments, plus target-specific triangle, material, and texture budgets. Use aligned front/side/top references or a dimensioned sketch when shapes must fit. Mark dimensions inferred from perspective or generated references as estimates; resolve important unknowns at the blockout stage.
2. **Choose the right source.** Script modular props, mechanical assemblies, and repeated variations with named dimensions and small functions. For organic forms use project-approved sculpted, licensed, or generated source only when allowed; establish provenance, then clean and retopologize before rigging. Do not change a project's source-of-truth format just to use Blender.
3. **Block out, compare, then detail.** Build in a disposable copy, with a checked-in script and parameters for workflows that need to regenerate. Render matched views to judge silhouette and fit, and use a gameplay-distance view to judge readability. Compare against measurements and review the actual pictures. Correct functional problems before surface polish. Stop after a few unsuccessful passes and report the remaining mismatch rather than remeshing blindly.
4. **Verify the exported asset.** Use the project's chosen exporter and import path. Check dimensions, orientation, pivot, contact or intentional clearances, normals, required UVs, and actual exported budgets. If animated, also check deformation, root motion, contacts, and loop seams. Open the export in the actual game/prefab at its normal camera before calling it ready. If you cannot run that last check, label the asset export-verified only.
5. **Protect existing work.** Use reviewed local scripts and the existing designated scratch/output locations. Keep source files and necessary evidence, not extra generated builds. Don't install an add-on, start a live Blender bridge, enable online access, upload assets, or replace a project's authoring pipeline as part of ordinary asset work. The Blender Lab bridge can run arbitrary Python; headless execution also needs normal filesystem and process safeguards.

See [game asset brief and checks](references/asset-brief.md) for suggested review evidence and Unity, web, sprite, and StarGazer applications.
