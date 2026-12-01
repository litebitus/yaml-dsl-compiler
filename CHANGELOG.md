# Changelog

## Unreleased

## v0.3.2 — 2026-12-01

- Compiler
  - A reference names a declaration's qualified name, its parent key and its name, with their delimiters mapped by the declaration rule's `qualified_name_delimiter_mapping`; a declaration and a reference carry the key as written and as mapped, and parent keys, or names, mapping to the same text are an error at each.

## v0.3.1 — 2026-11-27

- Compiler
  - A schema provider's warnings are diagnostics, kept with their place, label and help.

## v0.3.0 — 2026-11-26

- Compiler
  - A key resolves as a scalar does, at every position its reference rules list: a reference or a template is a deferred key, which a map entry carries as `deferred_key`, its references resolved and checked.
  - A key reading a builtin is a resolved key: the caller's value spliced, or the placeholder kept as written.
  - A declaration rule reads no name from a deferred key, except a key reading a loop variable, which declares every name it can spell; a name declared explicitly wins over it.
  - In the body of a loop left for the target, a key reading a loop variable is a deferred key.
  - A key of a loop's map body that reads no loop variable is a warning at the key, reported once, and declares no name.
  - `CompiledUnit` lists its unit's warnings; a unit with warnings and no errors writes its files.
  - What finding a schema warns of is a warning.
- HCL writer
  - A parenthesized key or value too wide for its line puts its parentheses on lines of their own.
- Example tool
  - Prints each warning, after `warning:`, and still writes the unit's files.

## v0.2.0 — 2026-11-25

- Compiler
  - Built on the YAML DSL standard's packages 0.4.0, so a `yaml-dsl.yml` declaring `templates` is read.

## v0.1.9 — 2026-11-23

### Fixed

- Compiler
  - A declaration whose merge is left for the target keeps the field a `child_values_from_parent_key` pattern reads from its key, as one of the merge's own fields.
  - A placeholder reading a local inside longer text whose value is known only when the document is used, such as a reference, stays a reference to the local, so that its text is never spliced in.
- HCL writer
  - A map key that is a reference with steps, such as `aws.dns`, is written bare, so that a Terraform `providers` map, which reads its keys as written, accepts it.

## v0.1.8 — 2026-11-19

- Compiler
  - A loop whose collection is known only when the document is used is left for the target as a loop, its loop variables read as themselves.

## v0.1.7 — 2026-11-10

- Compiler
  - An unknown field reads `` `name` is not defined in the schema ``, with no label, as the standard words it.
  - A merge base key's content requires no field.
  - A merge whose content is not known when the document compiles is validated as its known maps, requiring no field.
  - An `anyOf` or `oneOf` beside a value not known yet is reported when each of its forms fails regardless of that value.
  - A dependency message names what the key needs from every `allOf` part and reference of its schema.
  - A schema note is the schema's description verbatim, its requiredness marker included.
  - A schema whose `$ref` names no node, or whose pattern does not compile, is reported in the standard's words.

## v0.1.6 — 2026-11-08

- Compiler
  - Schema errors follow the standard's wording: every key and value a message names is fenced, and a schema's description is the problem's schema note.
  - An unknown field or item beside a reference, a call or a template is reported, unless the schema could read it through a branch that reads that value.

## v0.1.5 — 2026-11-02

- Compiler
  - A sibling overlay directory that cannot be listed is an error naming it; a `FileSource` lists no files for a directory that does not exist.

## v0.1.4 — 2026-11-02

- Compiler
  - An overlay directory holding no documents is an overlay of its stack, folding to its common layer alone; `Unit.holds_no_documents` marks it, and `Compiler::overlays_holding_no_documents_at` finds those at a directory.

## v0.1.3 — 2026-11-02

- Writer
  - HCL is indented as `terraform fmt` indents it, a line closing as many brackets as it opens kept at the inner level.

## v0.1.2 — 2026-11-01

- Compiler
  - Validates a document as yaml-dsl-spec 0.1.4 does: `merge_base_keys`, `allow_quoted_values` and requiredness markers read, and each problem worded as the YAML DSL editor words it.

## v0.1.1 — 2026-11-01

- Compiler
  - Reads `yaml-dsl.yml` up to v1.2, through yaml-dsl-spec 0.1.2.

## v0.1.0 — 2026-11-01

- Compiler
  - Discovers units, folds layers, expands macros, resolves names and validates against the document's schema.
  - Resolves key placeholders before the fold and lists a unit's declarations in document order.
  - Reads a placeholder after `placeholder.escape_prefix` as text.
  - Takes each unit's schema from the caller's schema provider; it finds, fetches and reads none itself.
  - Places a schema error at what is wrong, with the rule it breaks and the closest allowed name.
  - Takes the DSL definition, YAML reading, diagnostics, the function table and schema validation from [yaml-dsl-spec](https://github.com/litebitus/yaml-dsl-spec).
- Writers
  - HCL, JSON and YAML, each in one style.
  - HCL writes conditionals, `for` expressions, operations, splats, expression keys and template directives.
- Example
  - `mock-dsl-compiler` compiles a mock DSL into HCL.
