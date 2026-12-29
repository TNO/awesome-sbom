---
title: "ehbom"
date: '2026-12-29T12:00:00Z'
draft: false
developer: "EmbedHarbor"
link: "https://github.com/EmbedHarbor/ehbom"
first_release: "2026-12-27"
latest_release: "2026-12-27"
latest_version: "v0.1.1"
functional_goals:
  ingestion:
    level: "full"
    description: "Reads CycloneDX 1.4–1.7 JSON, SPDX 2.3 JSON and SPDX 3.0.1 JSON-LD files locally"
  quality_assessment_validation:
    level: "full"
    description: "Checks file structure and offers CISA, BSI and CRA profiles for reviewing SBOM content"
  enrichment:
    level: "partial"
    description: "Adds missing metadata supplied by a reviewer after preview and approval"
---

ehbom is an offline command-line tool for checking and repairing SBOMs. A reviewer can preview supported changes, save a revised file with a receipt, run the checks again and undo the batch. Signed or protected inputs are read-only.

See the [worked example](https://github.com/EmbedHarbor/ehbom/blob/main/docs/walkthrough.md) and [scope of the checks](https://github.com/EmbedHarbor/ehbom/blob/main/docs/scope.md).
