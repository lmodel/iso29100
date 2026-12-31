---
type: Service
id: https://w3id.org/lmodel/iso29100/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge librarian (knowledge-librarian.yaml)
description: The sidecar's scheduled agent run that keeps the bundle in step with the repository and opens a pull request for a person to review. It is inert until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.
resource: .github/workflows/knowledge-librarian.yaml
references:
  - https://w3id.org/lmodel/iso29100/knowledge/playbooks/knowledge-sources
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:28:36Z"
status: draft
---

# Knowledge librarian (knowledge-librarian.yaml)

The workflow's cron fires every day, but a scheduled run goes ahead only on this repository's own weekday: `KNOWLEDGE_LIBRARIAN_DAY` when the repository sets it, else the weekday its numeric ID picks. Repositories that share one agent account so get their runs on different days. A run never pushes to the default branch and never merges on its own, and the workflow stays inert until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.[^knowledge-librarian.yaml]

Its `refresh` job runs the agent with a read-only token and no git credentials, and hands on the patch file the agent wrote. Only `publish` and `keep`, which run no agent code, hold a token that can write: `publish` pushes the branch and opens the pull request, and `keep` commits the run record to the branch `knowledge-run-records`, under `.lokf/runs/`, with no pull request.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment
