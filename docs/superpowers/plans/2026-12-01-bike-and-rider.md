# Bike and Rider Engine Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A Godot addon that lets Claude build, animate and visually check a bike and rider.

**Architecture:** Pure math functions drive the animation and are tested headless. Builder scripts make light meshes. A photo booth scene renders PNGs that Claude inspects.

**Tech Stack:** Godot 4.4.1, GDScript, optional Blender (Python, glTF).

**Spec:** `docs/superpowers/specs/2026-12-01-model-animation-engine-design.md`

## Global Constraints
- Godot 4.4.1, 3D, must work in the game's web export.
- The owner installs nothing for Blender; use it only if Claude's environment has it.
- No code, assets, characters, names, logos or level layouts copied from other games.
- Addon lives in `addons/claude_engine/`; tests in `tests/`.
- Headless Godot runs tests but does not render images.

## Review Focus
- Zero or negative speed: wheels stop or spin backward, no errors (Task 1).
- Pedal out of leg reach: leg straightens toward it, no NaN (Task 1).
- Very sharp turn: lean is capped at 45 degrees (Task 1).
- Large frame time (browser tab resumes): wheel angle stays within 0..TAU (Task 1).
- Rendering unavailable: photo booth exits non-zero with a message, never saves blank success (Task 3).

---

### Task 0: Inspect the game
- [ ] Find `project.godot` in the biking game; confirm Godot 4.4.1.
- [ ] Write `docs/game-notes.md`: bike and rider scenes, scripts, skeleton, how animated, renderer, forward axis.
- [ ] Check `godot --version` and `blender --version` in this environment. If Godot is missing and cannot be installed, stop and tell the owner.
- [ ] If the game contradicts this plan, tell the owner before continuing. Commit.

### Task 1: Motion math
**Files:** Create `addons/claude_engine/motion.gd`, `tests/run.gd`, `tests/test_motion.gd`
**Produces:** `class_name BikeMotion`, all static:
- `wheel_angle(prev: float, speed: float, radius: float, delta: float) -> float`
- `pedal_position(center: Vector3, crank: float, angle: float, side: float) -> Vector3` (side +1 or -1; pedals half a turn apart; forward -Z, up +Y; side offsets X by 0.12 * side; angle 0 puts side +1 straight up)
- `solve_knee(hip: Vector3, foot: Vector3, upper: float, lower: float, bend: Vector3) -> Vector3`
- `lean_angle(speed: float, yaw_rate: float) -> float` = `atan(speed * yaw_rate / 9.81)` clamped to ±PI/4

- [ ] Write tests (`tests/run.gd` runs every `test_` method and exits 1 on any failure):
```gdscript
func test_wheel():
    check(is_equal_approx(BikeMotion.wheel_angle(0.0, 0.0, 0.34, 0.1), 0.0))
    var a := BikeMotion.wheel_angle(0.0, -5.0, 0.34, 10.0)
    check(a >= 0.0 and a < TAU)

func test_pedals():
    var r := BikeMotion.pedal_position(Vector3.ZERO, 0.17, 0.0, 1.0)
    var l := BikeMotion.pedal_position(Vector3.ZERO, 0.17, 0.0, -1.0)
    check(is_equal_approx(r.y, 0.17) and is_equal_approx(l.y, -0.17))

func test_knee():
    var k := BikeMotion.solve_knee(Vector3.ZERO, Vector3(0, -0.7, 0), 0.45, 0.45, Vector3.FORWARD)
    check(absf(k.length() - 0.45) < 0.001 and k.z < 0.0)
    var far := BikeMotion.solve_knee(Vector3.ZERO, Vector3(0, -5, 0), 0.45, 0.45, Vector3.FORWARD)
    check(far.is_finite() and far.is_equal_approx(Vector3(0, -0.45, 0)))

func test_lean():
    check(is_equal_approx(BikeMotion.lean_angle(30.0, 10.0), PI / 4))
    check(is_equal_approx(BikeMotion.lean_angle(0.0, 2.0), 0.0))
```
- [ ] Run `godot --headless --path . -s tests/run.gd`; expect failure.
- [ ] Implement `motion.gd`; rerun until exit 0. Commit.

### Task 2: Model builder and rig
**Files:** Create `addons/claude_engine/builder.gd`, `addons/claude_engine/bike_rider.gd`, `tests/test_rig.gd`
**Consumes:** `BikeMotion`
**Produces:** `ModelBuilder.tube(from: Vector3, to: Vector3, radius: float, color: Color) -> MeshInstance3D`; `ModelBuilder.wheel(radius: float, color: Color) -> Node3D`; `class_name BikeRider extends Node3D` with `speed: float`, `yaw_rate: float`, `step(delta: float) -> void`, `foot_error() -> float` (largest foot-to-pedal distance in metres)

- [ ] Test: over 120 calls of `step(1.0 / 60.0)` at `speed = 6.0`, `foot_error() < 0.01` every call; triangle count under 15000 (Claude's web budget).
- [ ] Run tests; expect failure. Implement. Pedal angle advances with wheel angle at gear ratio 0.4.
- [ ] If Blender is available, add `tools/build_bike.py` exporting glTF with the same part names; otherwise skip and record that.
- [ ] Tests pass. Commit.

### Task 3: Photo booth and checklist
**Files:** Create `addons/claude_engine/photo_booth.gd`, `photo_booth.tscn`, `docs/visual-checklist.md`
**Produces:** command `godot --path . res://addons/claude_engine/photo_booth.tscn -- --out shots` writing `front.png`, `side.png`, `three_quarter.png`, `pedal_sheet.png` (8 frames over one crank turn)

- [ ] Verify: with `--headless` the command exits non-zero with "rendering unavailable".
- [ ] Implement; run with rendering (virtual display if needed); all four files exist and are not a single color.
- [ ] Checklist: floating parts, parts passing through each other, feet on pedals, hands on bars, readable silhouette, loop has no jump.
- [ ] Open each image, fix every checklist failure, rerender. Commit.

### Task 4: Guide and game study notes
**Files:** Create `CLAUDE.md`, `studies/TEMPLATE.md`
- [ ] `CLAUDE.md`: install (copy the addon folder), build, test, photo booth, review loop.
- [ ] Template headings: Sources, What feels good, Principles, How ours differs, Not copied. Commit.

### Task 5: Put it in the biking game
- [ ] Work on a new branch of the game. Copy the addon in and wire `speed` and `yaw_rate` to the real bike, keeping existing controls and physics.
- [ ] Run the game's web export and confirm it loads and the bike animates.
- [ ] Show the owner before and after images; merge only when they approve.
