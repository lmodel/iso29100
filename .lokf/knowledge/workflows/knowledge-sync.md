---
type: Service
id: https://w3id.org/lmodel/iso29100/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: The workflow that keeps the sidecar's copies and the skills pin at the newest release of Knowledge Trust Ladder, each day, by one pull request that a person merges.
resource: .github/workflows/knowledge-sync.yaml
references:
  - https://w3id.org/lmodel/iso29100/knowledge/workflows/knowledge-librarian
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:28:36Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

Each day the workflow compares the skills pin with the newest release of Knowledge Trust Ladder. When the pin is behind, it runs `.lokf/scripts/knowledge-sync.sh` and opens one pull request. It runs no agent and no code from the release, never pushes to the default branch and never merges.[^knowledge-sync.yaml]

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment
