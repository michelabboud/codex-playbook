# Shared dashboard archive

The shared dashboard is archived for all projects and sessions. Startup messages,
automatic opening and task publishing are disabled. Progress stays in the
conversation and project records. Existing history is preserved.

The installer preserves the helper and isolated tests for compatibility.
The default directory is `${XDG_STATE_HOME:-$HOME/.local/state}/build-task-dashboard`.
Only the helper's read command remains available there. No daemon needs to stop.
Preserve the entire directory including hidden files in a private archive.
Compare the copy while holding the board lock. Keep the registry available to
independent readers. Never commit real task data.

After upgrading, restart sessions that still have earlier instructions loaded.
Check local overrides of the mandatory router and collaboration rule 7.2.
Preserve the previous text before retiring redundant overrides. Version 0.1.24
retains the historical operating instructions.
