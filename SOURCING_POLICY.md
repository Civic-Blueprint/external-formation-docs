---
description: Rules for hosting, excerpting, linking, and translating formation documents used in comparative principles analysis.
---

# Sourcing Policy

This corpus exists to support principled comparison, not casual document accumulation. Every retained source should answer three questions clearly:

1. What is the canonical source?
2. Why is the text retained here in this form?
3. What confidence do we have in the language version being analyzed?

---

## Default rule

Prefer the narrowest retention mode that supports analysis:

- host full text when the document is clearly public-domain, a government edict, or otherwise safe to reproduce
- host curated excerpts when the full text is long but the relevant provisions are concentrated
- store metadata plus canonical links when reproduction rights are unclear or translation risk is high

---

## Copyright and public-domain guidance

### U.S. federal documents

The U.S. Constitution, the Bill of Rights, and the Declaration of Independence are safe to retain as full text in this repository.

Reasoning:

- the Constitution and constitutional amendments are governmental legal texts
- the Declaration of Independence is a historical public document
- reproducing them serves a core analytical purpose

### U.S. state constitutions

State constitutions are generally treated as public legal texts or government edicts. This repository may retain full text or curated excerpts from current state constitutions, but should still cite the canonical state legislative or judicial source in metadata.

### Foreign constitutions

Original-language constitutional texts are generally safe to retain when published by the relevant government or constitutional court. Even where local copyright doctrine is more complex, legal-text status strongly favors open access. Metadata should still record the canonical government source and any uncertainty.

### International charters and declarations

Texts published by the United Nations, the European Union, and similar intergovernmental bodies are usually appropriate to retain for educational and research analysis, especially when the organization itself publishes the text openly. Cite the official repository and record any reproduction notes when available.

### Organizational founding documents

These are not automatically public-domain. Retain only what is clearly published for public reuse or what is short enough and central enough to quote as a curated excerpt with attribution. If an organizational source is better treated as link-only, do that.

---

## Translation policy

Translation is the highest-risk part of this corpus.

### Allowed

- original-language text from the official source
- official translations published by the issuing institution
- short analytical quotations from third-party translations where legally and analytically appropriate
- AI working translations clearly labeled as provisional

### Not allowed

- reproducing large blocks of third-party commercial translations
- treating AI translations as authoritative
- making strong comparative claims from a translation without recording the verification status

### Required metadata fields for translated sources

- `language.original`
- `language.official_languages`
- `language.available_translations`
- `language.native_expert_needed`
- `language.native_expert_language`
- `language.translation_verification_status`

Allowed values for `translation_verification_status`:

- `original-language-only`
- `official-translation`
- `expert-reviewed`
- `ai-translated`
- `unverified`

---

## Canonical-source preference order

Use the strongest available source in this order:

1. official government, legislature, court, treaty, or intergovernmental website
2. official PDF or legal repository maintained by the issuing body
3. high-quality secondary public repository only when the primary source is unavailable or unusable
4. comparative aggregator, such as the Constitute Project, as a convenience link rather than the primary canonical source

The metadata should still record useful secondary links, especially when they help contributors compare versions or access topics.

---

## Retention guidance by source type

### Nation-state constitutions

Default to `full-text` for concise or foundational documents and `curated-excerpt` for long constitutions when the analysis focuses on specific rights, duties, or structural principles.

### U.S. state constitutions

Default to `curated-excerpt` unless the whole text is unusually short or the analysis needs the broader structure. Prioritize preambles, declarations of rights, education clauses, environmental clauses, accountability clauses, and amendment or participation mechanisms.

### International documents

Prefer `full-text` for concise charters and declarations such as the UDHR. Use `curated-excerpt` for longer treaties when only selected articles are needed for analysis.

### Organizational documents

Prefer `curated-excerpt` or `link-only`. These are often published openly but still carry ordinary copyright.

---

## Source hygiene requirements

Every source folder should include `_source-meta.yaml` with:

- canonical URL
- alternate URLs if useful
- copyright status
- retention mode
- translation status
- analysis status
- any open expert-review need

Each retained markdown document should also include:

- what version or edition is being used
- whether the text is full, excerpted, or summarized
- a short sourcing note at the top when the status is not obvious

---

## Analysis boundary

This corpus analyzes text, not implementation.

A source may encode a value strongly in law but weakly in practice. Alignment memos should distinguish:

- textual alignment
- institutional interpretation
- social practice

The text gets first priority here. Practice and interpretation belong in notes, not as silent substitutions for what the document actually says.
