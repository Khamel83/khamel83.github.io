# LLM-OVERVIEW — khamel83.github.io
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Personal GitHub Pages site for user Khamel83. Static site served via GitHub Pages with a custom domain (CNAME file present). The repo also carries a Homelab project contract (`homelab.yaml`) that registers it as a managed service in a homelab fleet, though the homelab runtime is not yet provisioned (host and managed_by are both `unknown`). Lifecycle is `development`; monitoring is `standby`. No backend, database, or server-side runtime exists in the repo — this is purely static content.

## Machine & Host Ownership

No multi-host information is available. The homelab contract lists a single production runtime unit (`khamel83-github-io`) with `host: unknown` and `managed_by: unknown`, meaning no actual machine is assigned yet. The site itself is served by GitHub Pages infrastructure, not a self-hosted machine.

## What is actually built

**Static site (GitHub Pages):**
- `index.html` — main page; repeatedly updated across commit history, indicating active content iteration.
- `CNAME` — custom domain mapping for GitHub Pages.
- `info2` — additional content file or directory; created and updated in commit history. Likely a secondary page or info section.

**Homelab contract:**
- `homelab.yaml` — schema `homelab.project/v1`. Registers the project with the homelab fleet. Key fields:
  - `project.kind: service`, `lifecycle: development`, `owner: homelab`
  - `monitoring.state: standby` — no active monitoring
  - `runtime.production` — unit `khamel83-github-io`, host and manager both unknown
  - `health.source: homelab-api`, `checks: []` — no health checks defined
  - `observability.event_sink: homelab-api:/observations`, `evidence_policy: sanitized`
  - `dependencies.required: []`, `dependencies.optional: []` — no declared dependencies
  - `secrets.broker_consumer: khamel83-github-io`, `references: []` — no secret references
  - `operations.repair_ids: []` — no repair procedures
  - `docs.index: README.md`, `docs.operations: docs/OPERATIONS.md` — operations doc referenced but not present in repo tree

**Documentation:**
- `README.md` — minimal; contains only the repo title heading.
- `CONTEXT.md` — present in tree; content not sampled but likely project context.
- `LLM-OVERVIEW.md` — this file.

**Retired / reverted work:**
- A retirement Monte Carlo web app was added (`a97e4fc`) then reverted (`3354851`). Do not treat this as active.

**No build system, no package manifest, no CI config, no server code, no database, no API routes.** The site is plain static HTML.

## Canonical entry points

- **Web:** `index.html` at repo root — the site's landing page, served at the custom domain defined in `CNAME`.
- **Homelab management:** `homelab.yaml` — the single source of truth for fleet registration, runtime intent, and operational metadata.
- **Docs:** `README.md` (index), `CONTEXT.md` (context), `docs/OPERATIONS.md` (referenced in homelab.yaml but not present in repo — gap to note).

<!-- janitor:brief-provenance
{"body_sha256": "3b61f4e7a5d9e0c948410249a31036fc7ff5894574d14e30349784fcf5abb362", "default_branch": "master", "generated_at": "2026-10-04T12:47:05+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "8832c9bc86f1476ee220aace0705bae0924e49a82fd9ab672a5b972ffc0f5213", "README.md": "1f88feab5752edd74e18bf97b662237c10843c4eb013d73107fdfde79474a726", "homelab.yaml": "d8546260165e7c00fbca2486831790a8f8b15dfc9610dc82004b85051e85d397"}, "lifecycle": "archived", "observed_default_branch_sha": "78590d46c7cc90fbfd9a544c3383b2b3819b1dfb", "origin_repository": "Khamel83/khamel83.github.io", "prompt_sha256": "452763a2cecbdbcea359b437ae24a7cb2395608ee5fe97274a18b32d49c758fb", "repository": "Khamel83/khamel83.github.io", "repository_id": "MDEwOlJlcG9zaXRvcnk0NjI4ODQ2OQ==", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:46:32+00:00", "source_sha": "e6ef0001c47087450dc6d630c9af6ad58d329703", "source_status": "local_commit", "visibility": "public"}
-->
