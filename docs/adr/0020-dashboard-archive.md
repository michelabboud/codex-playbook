# ADR0020 · Archive the shared board

Accepted 2026-12-20. Supersedes automatic use in ADR0012 and ADR0017–0019.

The shared dashboard is archived for all projects and sessions. Startup messages,
automatic opening and task publishing are disabled. Progress stays in the
conversation and project records. Existing history is preserved.

A disabled publisher alone left a separate startup announcement. Disable both
routes and implicit invocation. Reject shared helper operations except reads
before taking a lock or launching a browser, including explicit default paths.
Keep isolated fixture directories available for compatibility tests. Retaining
the managed packages keeps installer and rollback inventories stable. Earlier
binaries and already loaded prompts require separate local retirement.
