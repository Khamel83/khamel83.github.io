# LLM-OVERVIEW — khamel83.github.io
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`khamel83.github.io` is a static web hosting repository deployed via GitHub Pages and cataloged as a service within the homelab ecosystem (`homelab.yaml`). It delivers public static web content mapped to a custom domain via `CNAME`. Classified under owner `homelab` with kind `service` and lifecycle `development`, the repository has no active server-side runtime, dynamic computational application, or backend services. An earlier retirement Monte Carlo web application (commit `a97e4fc`) was reverted (commit `3354851`) and represents retired history.

## Machine & Host Ownership
There is no multi-host information available (`homelab.yaml` sets production host and manager to `unknown`, and the live status probe is disabled).

## What is actually built
- **Static Web Frontend**:
  - `index.html`: Client-facing root HTML document served directly by GitHub Pages.
  - `CNAME`: Custom domain declaration configuring DNS routing for GitHub Pages.
  - `info2`: Root-level static text/data artifact.
- **Homelab Project Contract (`homelab.yaml`)**:
  - **Metadata & Classification**: Implements schema `homelab.project/v1` for project ID `khamel83-github-io` (name `Khamel83 Github Io`, repository `https://github.com/Khamel83/khamel83.github.io`, kind `service`, lifecycle `development`, owner `homelab`).
  - **Runtime & Deployment**: Configured unit `khamel83-github-io` in environment `production` with `host: unknown` and `managed_by: unknown`.
  - **Health & Monitoring**: Monitoring state is `standby`. Health system points to source `homelab-api` with no defined checks (`checks: []`).
  - **Observability**: Event telemetry directed to sink `homelab-api:/observations` under a `sanitized` evidence policy.
  - **Dependencies & Secrets**: No runtime dependencies declared (`required: []`, `optional: []`). Secret broker consumer defined as `khamel83-github-io` with zero active references (`references: []`).
  - **Operations & References**: Repair catalog contains no active procedures (`repair_ids: []`). Documentation points to index `README.md` and operations path `docs/OPERATIONS.md` (uninstantiated in tree).
- **Documentation & Context Artifacts**:
  - `README.md`: Minimal project documentation (`# khamel83.github.io`).
  - `CONTEXT.md`: Contextual metadata artifact located at repository root.
- **Backend, Persistence, & APIs**:
  - No database schemas, data storage layers, or persistent data models.
  - No active backend services, computational pipelines, or API routes (reverted in commit `3354851`).

## Canonical entry points
- `index.html`: Primary HTTP entry point for web clients visiting the GitHub Pages site.
- `CNAME`: Network/DNS routing entry point establishing the canonical custom domain.
- `homelab.yaml`: Management and governance entry point defining project contract, monitoring, runtime configuration, and observability hooks.
- `README.md`: Human documentation entry point.
- `CONTEXT.md`: Contextual documentation entry point.
- `info2`: Root static data entry point.
