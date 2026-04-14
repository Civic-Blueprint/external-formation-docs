---
description: Curated public corpus of constitutions, charters, declarations, and organizational founding texts used by Civic Blueprint for comparative analysis.
---

# External Formation Documents

This repository houses Civic Blueprint's retained source corpus for comparative formation-document analysis.

It exists to store canonical or analysis-ready copies of public constitutions, charters, declarations, cooperative identity statements, and similar founding texts that are referenced by the analysis work in [`project-2028`](https://github.com/Civic-Blueprint/project-2028).

The separation is intentional:

- this repository stores retained source material, source metadata, sourcing rules, and translation workflow guidance
- [`project-2028`](https://github.com/Civic-Blueprint/project-2028) stores interpretation, principle-mapping memos, synthesis artifacts, exchanges, and protocol decisions

---

## Repository boundary

The documents in this repository are retained reference material.

They must not be substantively editorially revised to "improve" their meaning, modernize their commitments, or align them with Civic Blueprint's voice. Allowed changes are limited to:

- sourcing corrections
- metadata improvements
- formatting normalization that does not change meaning
- replacement with a better canonical or more accurate retained version
- translation-status updates and expert-review notes

Interpretation belongs in `project-2028`, not here.

---

## What lives here

This repository contains:

- `documents/` for retained texts and per-source metadata
- `SOURCING_POLICY.md` for hosting, excerpting, linking, and copyright/translation guidance
- `TRANSLATION_WORKFLOW.md` for handling original texts, official translations, AI working translations, and native-language review
- `_source-meta-template.yaml` for onboarding new sources consistently

Examples of retained sources include:

- nation-state constitutions
- U.S. state constitutions
- intergovernmental charters and declarations
- organizational identity and governance texts

---

## Relationship to Civic Blueprint

The broader Civic Blueprint organization uses this repository as the source-text side of a two-repository workflow:

1. add or update a source here
2. analyze that source against Civic Blueprint's principles in `project-2028`
3. feed findings into exchanges, synthesis artifacts, and possible principle revisions

Primary companion repository:

- [`project-2028`](https://github.com/Civic-Blueprint/project-2028)

Organization:

- [Civic Blueprint on GitHub](https://github.com/Civic-Blueprint)

---

## Metadata schema

Each source folder should include `_source-meta.yaml` using the shared template in [`_source-meta-template.yaml`](./_source-meta-template.yaml).

The metadata records:

- source identity and jurisdiction
- language and translation-verification status
- canonical and alternate source URLs
- copyright and retention notes
- links to the corresponding analysis artifacts in `project-2028`

---

## Sourcing and translation rules

Before adding or changing any retained source, review:

- [`SOURCING_POLICY.md`](./SOURCING_POLICY.md)
- [`TRANSLATION_WORKFLOW.md`](./TRANSLATION_WORKFLOW.md)

These rules exist to keep the corpus legally cautious, analytically honest, and explicit about translation confidence.

---

## Adding a new source

1. Create a folder under the appropriate `documents/` subtree.
2. Add the retained text or excerpt file when retention is appropriate.
3. Add `_source-meta.yaml` using the shared template.
4. Record the strongest available canonical source URL and any useful alternates.
5. Record translation status and whether native-language review is needed.
6. Link the corresponding alignment memo or exchange in `project-2028` once analysis exists.

If retention rights are unclear, prefer metadata plus canonical links over storing the full text.

---

## Directory map

```text
external-formation-docs/
  README.md
  LICENSE
  SOURCING_POLICY.md
  TRANSLATION_WORKFLOW.md
  _source-meta-template.yaml
  documents/
    nation-states/
    us-states/
    international-bodies/
    organizations/
```
