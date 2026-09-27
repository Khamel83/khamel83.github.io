<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=b315d7a8a586daa95e55cb4b0d80d0a4b0abfbd6607db01cbe17759e8bc343a5 managed=6908b9343d2c129e63ace05b744017ed2425f472fb6d47047d6d2c9dbb26c7b4 -->
# LLM-OVERVIEW — khamel83.github.io
> Current compressed briefing. Updated 2026-09-24. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`khamel83.github.io` is a static web repository and homelab-registered service (`homelab.yaml` project ID: `khamel83-github-io`, lifecycle: `development`, owner: `homelab`). It contains static web content intended for GitHub Pages and integrates into the homelab catalog with standby monitoring.

## Machine & Host Ownership
No multi-host information available; `homelab.yaml` specifies production host as `unknown` (managed_by: `unknown`, unit: `khamel83-github-io`) with monitoring state in `standby` and no active health checks.

## What is actually built
The repository consists of static web assets, homelab service metadata, and documentation:
- **Static Web Tier**: Root `index.html` serves as a static landing page linking to wedding photos and documents, incorporating embedded Google Analytics tracking (`UA-81292786-1`).
- **Homelab Service Contract (`homelab.yaml`)**:
  - Schema: `homelab.project/v1`
  - Identification: project ID `khamel83-github-io`, name `Khamel83 Github Io`, repository `https://github.com/Khamel83/khamel83.github.io`, kind `service`, lifecycle `development`, owner `homelab`.
  - Monitoring & Health: Monitoring state is `standby`; health source is configured as `homelab-api` with zero active health checks (`checks: []`).
  - Observability: Event sink configured to `homelab-api:/observations` under a `sanitized` evidence policy.
  - Dependencies & Secrets: No runtime package dependencies (`required: []`, `optional: []`). Secrets broker consumer identity is `khamel83-github-io` with no secret references (`references: []`). Operations repairs list is empty (`repair_ids: []`).
  - Documentation links: Declares index as `README.md` and operations as `docs/OPERATIONS.md`.
- **Data Models, Routes, and Services**: No backend services, application servers, API endpoints, or database tables are implemented.

## Canonical entry points
- **Web Root**: `index.html` (static web entry point).
- **Platform Contract**: `homelab.yaml` (homelab project configuration and metadata specification).
- **Documentation**: `README.md` (project documentation index) and `CONTEXT.md` (branch and repository context).
<!-- janitor:end:overview -->
