# AGENTS.md – rules for the content repository

Applies to every AI tool and to humans. The rules of `energytool-lab/energieberatungstool` (`AGENTS.md`) apply here
too; this file only adds what is specific to this repository. If they differ, the tool's `AGENTS.md` wins.

## What this repository is
- The single source of the product catalog (`catalog/`) and the ratgeber articles (`ratgeber/`) of the energy
  consulting tool (tool issue #1201). No code of the tool lives here, and no second copy of this data lives anywhere
  else (not in the tool repo, not in Notion, not in the staffportal database except unpublished drafts).
- Every green commit on `main` becomes a release bundle (`.github/workflows/release.yml`); the tool loads the latest one
  at runtime. A merge here is a change of the live tool, so treat it like a deploy.

## Rules
- Catalog rules: `catalog/auswahlkriterien.md`. Article rules: `ratgeber/README.md`. Validation comes only from the
  tool's own command (`python -m src.content.validate`), run by `.github/workflows/validate.yml`; never add a second
  validator here.
- Every price, capacity or other value needs its source and date in the row, as the catalog columns require
  (tool `AGENTS.md` §5). Values you cannot find stay empty or "not found"; never invent them.
- Branches `<name>/<topic>` from `origin/main`, one pull request per change. AI agents never push to `main`, never
  merge, never force-push and never delete branches; the core team (Paul, Tobi, Michi, Felix) merges after green CI.
- No secrets, tokens or personal data in this repository.
- Docs and data stay German; this file is English like every AI-instruction file.
