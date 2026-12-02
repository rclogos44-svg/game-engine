# Design: a game engine that helps Claude make better models and animations

Status: approved by the owner on 2026-12-01.

## Intent and why
Art and animation are the biggest problems in the owner's games made with Claude.
The engine should help Claude build better ones while asking very little of the owner.
It is meant to serve current and future games, starting with a biking game built in Godot with Claude Code.
Browser games would need their own layer later.

## Goals
- Claude builds models and animations from reusable parts.
- Claude looks at its own results and fixes problems before showing them.
- The owner only describes what they want, then approves or rejects.
- Claude can study other games and apply what works in an original way.

## Non-goals
- A Unity-style visual editor.
- Highly detailed or realistic art.
- Fixing terrain generation in the first version.

## Anti-goals
- The owner having to draw, model, or hunt down asset files.
- Copying another game's code, assets, characters, names, logos, or level layouts.

## Constraints
- The biking game is 3D, runs on Godot 4.4.1 and is exported to the web, so models must stay light.
- Blender has made some of its 3D models.
- The owner cannot install Blender. Nothing may require the owner to install it; any Blender use
  happens inside Claude's own working environment.
- So the engine is a Godot toolkit (an addon with GDScript tools), not a separate engine.
- Rendering checks run inside Claude's environment where Godot is available. Headless mode does not render images.
- Browser games are out of scope for this first version.

## Approaches considered
- A. Model builder with self-review. Least owner effort; limited to stylized shapes. **Chosen by the owner.**
- B. Free art packs. Better looks sooner; owner downloads and uploads files; limited selection.
- C. AI art generator service. More detail; account, key and possible cost; harder to animate.

## Parts
1. **Model builder:** reusable scripts for shapes, materials, symmetry and named attachment points.
   Use Blender (exporting glTF) when Claude's environment has it; otherwise build meshes with
   GDScript in Godot (Claude's proposal).
2. **Skeletons and motions:** joints, keyframes, easing, blending, loops.
3. **Photo booth:** a script that renders a model from several angles and an animation as a frame sheet.
4. **Check-and-fix loop:** automated checks (floating parts, feet or hands leaving contact points,
   jumps at loop ends) plus a written visual checklist Claude applies to the images.
5. **Game study notes:** one file per studied game recording sources, what makes it feel good
   (pacing, camera, controls, feedback, style principles), and how our version differs.
6. **Guide file:** CLAUDE.md explaining how to use the engine from any game.

## First proof
A bike and rider: wheels spin with speed, pedals turn, feet stay on pedals,
the rider leans into turns. Done when the owner approves it in the biking game.

## Assumptions (Claude's calls, correct if wrong)
- Check how the bike and rider are currently built and animated before planning.
- The game appears to include slopestyle riding, so trick animations are a likely next step.
- Birds and 2D fighters come after the bike.

## Left to the builder
File layout, model description format, how the addon is installed into a game, test tooling.
