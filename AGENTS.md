# AGENTS.md

Guidance for coding agents working in this repository.

## What this is

Language-neutral markdown descriptions of real-world concepts. Code models in any language are built from these documents. The repository currently has only documents: there is no code, build, lint, or test step.

Older commits contain a different layout (`domain-model/`, `lang/go/`, `idiomatic/`). It was removed and is not current. Don't treat it as a source for new documents.

## Layout

- `GLOSSARY.md`: the shared vocabulary. Every Canonical Entity and Canonical Value has an entry with its definition and the words to avoid. Use the glossary's terms in documents and conversation, and add an entry whenever you add an entity or value. Keep entries free of implementation details.
- `docs/<concept>/<name>.md`: one Canonical Entity or Canonical Value per file. Entities and values share the concept folders; the document's sections show which one it is.
    - A **Canonical Entity** is a concept made of several named fields, like a record, struct, or class.
    - A **Canonical Value** has no identity of its own, never changes, and equals any other value with the same contents. It is a scalar, a composite with a string form, or an enumeration.

Concept folders and file names are lower snake_case (`label/label_group.md`). Document titles are singular Title Case ("Label Group").

## Document conventions

Use the existing documents as templates: `docs/label/label.md` for an entity, `docs/id/id.md` for a value.

- **Entity sections:** `# Name`, a one-paragraph description, `## Identity` (a link to the Canonical Value that identifies it), `## Fields`, `## Validation` (cross-field rules only), and an optional `## Notes`.
- **Fields:** each `### Field Name` lists **Type**, **Required** (always stated as yes or no), **Description**, and **Validation**. A type is a primitive (`string`, `integer`, `float`, `bool`), `List <type>`, or a link to another entity or value. Fields with a `List` type have plural names.
- **Value sections:** `## Shape`, `## Representation` (type, format, validation regex), `## Examples` (valid and invalid, each with the reason), plus `## Generation`, `## Operations`, and `## Notes` where they apply.
- **Notes:** split into `### References` (standards, with links) and `### Implementation hints`. Each hint starts with the language name ("Go: ...", "All languages: ...").
- **Links:** write them from the repository root (`/docs/id/id.md`), except for documents in the same folder (`label.md`).
- **`(review: non-standard rule)`:** marks a validation rule that isn't one of the standard phrasings, so it can be reviewed. Keep the marker until the user resolves it.
- Rules that belong to an identity or value go in that value's document, not in every entity that uses it.

## Formatting

`.editorconfig`: 4-space indentation, LF line endings, and a final newline. Nested markdown list items are indented by 4 spaces.

## Git

- Commit messages are short and lowercase, listing what was added by folder, e.g. `add measurement/angle, measurement/area`.
- Don't include any LLM or AI information in commit messages: no `Co-Authored-By` trailers, model names, or "generated with" lines.
