# AGENTS.md

Repo context for coding agents working on the Agentic Skill Library. This repo is public.

## What this is

A curated library of executable agent skills and workflows. Runnable skills live in `skills/` (`personal/` for Manny's own skills, `community/` for upstream snapshots). `CATALOG.md` is generated. Provenance and integrity data live in `registry/`, with tooling in `scripts/`.

## Commands

```bash
npm test
npm run validate
npm run catalog    # regenerate CATALOG.md after adding or changing skills
```

## Rules

- Follow `CONTRIBUTING.md` for skill structure and metadata.
- Never hand-edit `CATALOG.md`; regenerate it.
- Community skills keep their upstream source and license in `SOURCES.md` and `registry/`. Do not strip attribution.
- Nothing private goes here: no client names, credentials, internal Workiva material or personal data.
- The `validate` workflow must pass.
- Open a pull request for every change and leave it open; the owner merges.
