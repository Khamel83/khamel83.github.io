# LLM-OVERVIEW — khamel83.github.io
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`khamel83.github.io` is a static web repository deployed to GitHub Pages and registered as a development-lifecycle service under Homelab governance (`homelab.yaml`). It hosts static content on a custom domain specified via `CNAME`. An earlier retirement Monte Carlo web application (`a97e4fc`) was explicitly reverted (`3354851`) and is not part of the active codebase.

## Machine & Host Ownership
No multi-host information available; `homelab.yaml` records `runtime.production.host: unknown` and `managed_by: unknown`.

## What is actually built
- **Static Frontend Assets**:
  - `index.html`: Static web root and primary interface document.
  - `CNAME`: Domain routing configuration for GitHub Pages deployment.
  - `info2`: Auxiliary static text asset.
- **Homelab Contract Configuration (`homelab.yaml`)**:
  - Schema: `homelab.project/v1`
  - Metadata: Project ID `khamel83-github-io`, service kind, development lifecycle, owner `homelab`.
  - Runtime: Unit `khamel83-github-io`, production host and manager designated as `unknown`.
  - Monitoring & Health: Monitoring state set to `standby`; health source `homelab-api` with zero configured health checks.
  - Observability: Event sink routed to `homelab-api:/observations` under a `sanitized` evidence policy.
  - Dependencies & Secrets: No required or optional dependencies; broker consumer identity `khamel83-github-io` with empty secret references.
  - Operations: Empty repair ID list (`repair_ids: []`).
- **Backend & Database Infrastructure**: None. There are no backend runtimes, API routes, database models, build pipelines, or package manager manifests present in the repository tree.

## Canonical entry points
- **Web Application Entry**: `index.html` (served via GitHub Pages according to routing in `CNAME`).
- **Service Configuration**: `homelab.yaml` (canonical Homelab project definition).
- **Documentation**: `README.md` (designated project index in `homelab.yaml`), alongside `CONTEXT.md`.
