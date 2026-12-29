# 002 · Application architecture

**Status** — Accepted in principle in DG-P01. Implementation and packaging verification are pending.

## Context and decision

The [product direction](001-product-direction.md) requires a local dashboard even when Docker cannot start. Run a modular Go monolith as a native WSL Ubuntu process. Serve embedded HTML, CSS and vanilla JavaScript with `net/http`. Keep the current investigation in memory. Distribute a single Linux executable in a versioned archive with instructions, notices and checksum information.

## Alternatives and rationale

Hosting the application on the investigated Engine would couple both lifecycles. Separate frontend and backend applications would add deployment coordination. React with TypeScript adds a build chain, and templates with HTMX would introduce fragment coordination alongside the structured domain results. The small HTTP surface needs neither Gin's framework facilities nor Chi's additional routing features. SQLite would introduce retention and migration work without an MVP history requirement.

## Consequences and verification

One process centralizes policy and simplifies installation. It shares privileges and failure modes, and asset changes require rebuilding. Keep the two integration paths independent and review package dependencies against the [system design](../architecture/system.md).

FR-004, FR-020 through FR-022, NFR-PRV-04, NFR-REL-01, NFR-REL-02 and NFR-USA-06 apply. Verify Engine-off startup, Windows access, refresh recovery and installation from the archive (S02, S24, S29, S30). WSL forwarding, packaging assumptions and measured startup remain open.
