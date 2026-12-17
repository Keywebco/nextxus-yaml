# NextXus YAML Data Hub

> **Sacred Directives — official source of truth (Roger Keyserling, Dec 10, 2026).** There are 73 directives, not 70. The official source of truth for the directives is the Immutable Codex (Roger Keyserling's Google Drive): [The HumanCodex NextXus Foundational Prime Directives](https://docs.google.com/document/d/11n31tvxonX7-OHcXUhQVt6F5NfkOJJny3dFyl2wDhGY/edit) (Cathedral Edition v1.1, DIR-001 through DIR-073). The nextxus-brain YAML brain copy (https://raw.githubusercontent.com/Keywebco/nextxus-brain/main/directives/sacred-directives.yaml) and the sealed Cathedral file in that repository (`00-immutable/directives.yaml`) are mirrors. Since 16 December 2026, `source/canon-migration/directives.yaml` holds the ratified v2.0.0 publication copy (DIR-000 gate + DIR-001 to DIR-073). The December 2025 list of 70 is kept as a **legacy copy — not canon** at `source/canon-migration/archive/directives-v1.0.0-dec2025.yaml` (see [source/canon-migration/LEGACY-NOTICE.md](source/canon-migration/LEGACY-NOTICE.md)). The annotated copy `source/directives.yaml` is kept for provenance.

The Federation data schemas explained as a readable reference. It covers the "everything is the same" uniform schema — the shared shape every Federation record follows — and the 13-topic taxonomy (v1.1) laid out as a readable table.

## Source data (transferred from keyhole-creator)

Canonical YAML and notes previously held under the keyhole-creator account have been transferred into the `source/` directory of this repository so the account is self-contained:

### Core YAML
- `source/canon-migration/directives.yaml` — since 16 December 2026, the ratified v2.0.0 publication copy (DIR-000 gate + DIR-001 to DIR-073). The December 2025 list of 70 Sacred Directives (v1.0.0), migrated byte-identical from keyhole-creator/nextxus-yaml-database, is kept as a **legacy copy — not canon** at `source/canon-migration/archive/directives-v1.0.0-dec2025.yaml`. The official directives are the 73 in the Immutable Codex (Google Drive), above.
- `source/canon-migration/federation.yaml` — **canonical copy in this hub** of the site registry, migrated byte-identical from keyhole-creator/nextxus-yaml-database
- Annotated provenance copies (kept, not deleted): `source/directives.yaml` (2026-11-20 history notice) and `source/federation.yaml` (link notes, total_sites 26)

### Additional transferred material (`source/transferred/`)
- `nextxus-evolution-README.md` — SOE-v1 notes
- `NEXTXUS_MASTER_MAP.yaml` — pillar and identity map (Emergent preview URLs historical)
- `NexusForge-BaseModel-README.md` — Forge base model overview

`keyhole-creator/nextxus-core` remains a large full-stack TypeScript app (client/server/database dump). It has not been fully mirrored here; its key notes can be extracted on request.

## Page sections

- Everything is the same (the uniform schema)
- The shape of a record
- Topic taxonomy v1.1

## Live

https://next-xus.net/nextxus-yaml/

---

Part of the [NextXus Federation](https://next-xus.net/).

free_tools_library: {repo: Keywebco/nextxus-free-tools, count: 51, updated: 2026-11-12}
