---
description: Workflow for handling original-language formation documents, official translations, AI working translations, and native-language review.
---

# Translation Workflow

This corpus treats translation as an analytical dependency, not an invisible convenience layer.

The goal is to let multilingual source work proceed without pretending that every English rendering is authoritative.

---

## Status labels

Every multilingual source should carry one of these statuses in `_source-meta.yaml`:

- `original-language-only`
- `official-translation`
- `expert-reviewed`
- `ai-translated`
- `unverified`

If the analysis relies on English but the original source is not English, the memo should also state whether the retained English text is official, provisional, or expert-checked.

---

## Workflow steps

### 1. Register the original-language source

Record:

- canonical original-language URL
- official publisher
- available official translations, if any
- whether the repo retains original text, excerpt, or link only

### 2. Record the working translation basis

Choose one:

- official translation
- public unofficial translation
- AI working translation

If the source is being analyzed through AI translation, say so plainly.

### 3. Flag expert-review need

Set:

- `native_expert_needed: true`
- `native_expert_language: "<language>"`

unless the source is already in a language the project can analyze directly with high confidence or an official translation is being used.

### 4. Constrain claims by translation confidence

- high-confidence textual claims require original-language competence or an official/expert-reviewed translation
- medium-confidence claims can rely on a stable official translation with some interpretive caution
- low-confidence claims should be treated as provisional if they depend on AI or unofficial translation nuance

### 5. Update the memo after review

When a native-language expert or trusted reviewer verifies the text:

- update `translation_verification_status`
- revise any low-confidence mappings that depended on wording nuance
- note the revision in the memo or exchange if it changes synthesis conclusions

---

## When AI translation is acceptable

AI translation is acceptable for:

- initial corpus expansion
- identifying likely relevant provisions
- drafting provisional alignment notes

AI translation is not enough for:

- strong synthesis claims resting on one phrase or clause
- declaring a source fully aligned or fully contrary where wording nuance matters
- final claims that a source introduces a new principle-level gap

---

## Review request format

When the project needs native-language help, record the request in the source metadata and optionally raise it in an exchange or issue using this structure:

- source name
- original language
- canonical source URL
- specific clauses needing review
- current working translation basis
- what decision depends on the review

---

## Current multilingual priority queue

- German Basic Law
- French Declaration of the Rights of Man and of the Citizen
- Constitution of Japan
- Constitution of the Federative Republic of Brazil
- African Union Constitutive Act

These sources are already important enough to include now, but some later synthesis claims should remain provisional until native-language review deepens the corpus.
