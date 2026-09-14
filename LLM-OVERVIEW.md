# LLM-OVERVIEW — khamel83.github.io
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`khamel83.github.io` is a personal GitHub Pages web repository and Homelab-managed service endpoint (`khamel83-github-io`). It serves static web assets (HTML/CNAME) while tracking service metadata via a standardized Homelab project contract (`homelab.yaml`).

## Machine & Host Ownership
No multi-host or production hosting machine details are available in repository evidence (`runtime.production.host: unknown`, `managed_by: unknown`).

## What is actually built
- **Static Web Serving**:
  - `index.html`: Web document entry point.
  - `CNAME`: Domain configuration file for GitHub Pages custom domain routing.
  - `info2`: Plaintext/unstructured informational asset.
- **Homelab Contract & Infrastructure Metadata**:
  - `homelab.yaml`: Conforms to `homelab.project/v1` schema. Identifies the project as `khamel83-github-io` (kind: `service`, lifecycle: `development`, owner: `homelab`), with monitoring set to `standby` and observability sinking to `homelab-api:/observations`.

## Canonical entry points
- **Web User Interface**: `index.html` (served via GitHub Pages).
- **Project Contract / Service Spec**: `homelab.yaml`.
- **Repository Documentation**: `README.md`, `CONTEXT.md`, and `LLM-OVERVIEW.md`.
