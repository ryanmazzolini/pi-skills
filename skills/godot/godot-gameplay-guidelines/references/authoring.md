# Authoring in Godot

Start with one edit the author wants to make. For example, moving a window should move the opening the game uses. Check what the author can select and move in the viewport. Moving only the sprite leaves the opening behind.

Use the simplest tool that supports the edit.

- Prefer native scene instances, Inspector properties, Resources and TileMapLayer painting.
- If the result only appears at runtime, consider a live preview with an `@tool` script. Use a gizmo or Inspector extension when the native controls make the edit awkward.
- Propose a dedicated editor when a repeated task is still difficult. Show which steps it would replace before building it.

For procedural content, agree on what the author controls, what the generator owns and what survives regeneration. Keep previews separate from saved content. Ask before replacing hand edits.

Verify the edit in the editor. For persistent changes, save and reopen a sample, then run it and compare the result with the preview. Check undo for custom editing actions and preservation of hand edits on regeneration where applicable.
