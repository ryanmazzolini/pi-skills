---
name: "godot-gameplay-guidelines"
description: "Build and review Godot 4.7 gameplay and editor tools. Use for gameplay changes, content authoring, playable test scenes, prototypes, scene ownership, game feel or runtime performance."
---

# Godot Gameplay Guidelines

## Leave creative decisions to the author

Help the author create, inspect and playtest content in Godot without editing code. Suggest options, teach techniques and build the tools they choose. Ask before deciding an open creative question, including what the player sees, hears or feels. Use placeholders only as agreed.

Work in the project the author has open, one change at a time. Use the existing checkout unless asked to create a worktree. Check for overlapping edits before touching a scene the author is editing.

## Choose how to playtest

- **Repeated iteration.** Give each major system a scene the author can run on its own with F6. Use the real scene directly if it already starts in the right state. Otherwise propose a maintained test scene beside it. Read [Test scenes](references/test-scenes.md) when adding, changing or running one.
- **Unsettled design.** If input, feel, pacing, camera, feedback or interaction still needs an experiment, pause production. Agree on one question, scope and what to discard. Follow [Prototyping](references/prototyping.md). Resume production only after the verdict settles the behavior and identifies a scenario that can prove it.

## Workflow

1. **Define the change.** Inspect the relevant scenes, scripts, Resources, autoloads and project commands. Identify who owns the behavior, what the player or author will do and how to verify the result. For creative work, name what the author edits and where they see the result. Read [Authoring](references/authoring.md) when designing or changing that interaction.

   Before building, agree on any new or changed entities, boundaries, data and authoring controls. Reuse decisions already made. In review, question whether the current architecture needs to exist before recommending how to harden it.

2. **Implement or review one small change.** Apply the relevant defaults below. Explain exceptions and any new global state, mutable Resource, custom framework or performance system.

3. **Validate in Godot.** Check changed scripts, exercise the agreed scenario and run the affected system’s test scene if it has one. Inspect editor and game errors even on a successful exit. Use runtime state for behavior and screenshots for appearance. Run the project’s full validation. Have a human playtest changes to game feel. Profile performance changes under representative load.

   Tell the author which scene to open, what to try and what you verified. Identify any checks still pending.

## Defaults

- Use a fitting Godot feature before building custom infrastructure: scenes, nodes, Resources, signals, TileMapLayer, navigation, AnimationPlayer, or tweens.
- Prefer self-contained scenes and composition over deep inheritance. Parent-child structure should express lifetime ownership; a common ancestor should connect siblings and provide external dependencies.
- Call typed methods to start behavior. Emit typed, past-tense signals to report events.
- Let one cohesive node or child scene own each gameplay capability and its lifecycle. Split it when responsibilities, lifetimes, update rates, or reuse needs diverge.
- Treat exported Resources as shared configuration. Keep per-instance mutable state with its owning node unless the Resource is deliberately local or duplicated.
- Follow the project's typing style. When no policy exists, add types at public boundaries: exported values, parameters, returns, signals, and collections.
- Perform physics body movement and direct physics queries during the physics update.
- Use an autoload when a responsibility must survive scene changes, has broad scope, and owns isolated state. Prefer scene-owned behavior for local responsibilities.
- Let repeated gameplay needs earn an abstraction. Keep tunable gameplay values visible to designers and future maintainers.
- Introduce data-oriented storage or performance systems only when measured scale or access patterns justify them.

## Player interface

- Reuse the same controls and visual hierarchy across related screens. Give actions a visible button surface over decorative backgrounds. Pair consistent outline icons with short labels where space allows. Keep accessible names for icon-only controls.
- Distinguish primary, secondary and destructive actions through fill, border and wording. Follow the project's palette. In Postcard TCG, use navy for primary actions, white with a thin border for secondary actions and pale red with dark red text for destructive actions.
- Keep navigation and existing content visible while refreshing. Switch tabs from memory, scope cached player data to the session and clear it on sign-out.
- On a slow first load, delay placeholders briefly to avoid a flash and match their size to the incoming content. Show progress on the action the player tapped, prevent duplicate submissions and preserve usable content on failure with a way to retry.
- Check narrow screens, slow responses, failures and account changes. Verify icon and label alignment in the rendered UI.

## Progressive References

- Before changing physics bodies, node lifecycle, mutable Resources, TileMapLayer, navigation, performance-sensitive code, or a project migrating from Godot 4.6, read [Godot 4.7 correctness](references/godot-4-7-correctness.md).
- When Godot MCP tools are available, or the task needs editor or runtime evidence, read [MCP feedback loop](references/mcp-feedback-loop.md).
