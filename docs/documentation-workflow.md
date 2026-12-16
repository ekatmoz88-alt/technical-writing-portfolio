# Documentation Workflow (Docs-as-Code)

## 1. Source
- OpenAPI spec + Markdown files in Git repo.

## 2. Authoring
- Branch per change (`docs/add-webhooks`).
- Markdown for narrative, YAML for API spec.

## 3. Review
- PR with diff preview.
- Checklist: accuracy (spec match), clarity, links, examples.

## 4. Validation checklist (proposed process)
- OpenAPI lint (for example, Stoplight/Spectral rules).
- Link checker.
- Spell-check (EN/RU).

## Current automation status

The validation items above are a recommended process checklist; they are not configured as automated checks in this repository. The current `.github/workflows/pages.yml` workflow copies the site and documentation files, uploads a GitHub Pages artifact, and deploys it. It does not run OpenAPI linting, link checking, or spell-checking.

## 5. Publish
- Merge to `main` → deploy to GitHub Pages / static site.
- Changelog updated automatically or manually.

## 6. Feedback loop
- Issues/Discussions for devs; iterate on docs based on support tickets.

