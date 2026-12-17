# Changelog

Every published version, newest first. This file is on the publish
allow-list, so it travels with the package: it is the only thing a
consumer deciding whether to upgrade can read.

## 0.2.0 — 2026-12-05

The manifest says `host_only = true`: the package allocates lists and strings on every call, so a project at the embedded tier that holds it is refused with one error (E4011) in place of the findings of the tier check on each function.  Nothing in the code changes.

Reading, expanding and converting take time in proportion to the
document, and each is bounded.  The minor version is for the new
fault kinds, which an exhaustive `match` on `IniFaultKind` has to name,
and for documents past a bound, which are now refused.  A document
within the defaults reads, expands and converts to the same answer as
in 0.1.0.

- **The reader.**  `IniOptions` has four members with defaults:
  `max_key_bytes` (4096) for a key or a section name, `max_str_bytes`
  (16 MiB) for a value with its continuation lines, `max_items`
  (1048576) for the keys of a section and the sections of a document,
  and `max_total_bytes` (64 MiB) for the document.  A section and a key
  are found in one step, a value's continuation lines are joined once,
  and a section opened again under first-wins or last-wins takes its
  new keys without being copied.
- **The expansion.**  `IniLimits` bounds one call: `max_depth` (10, the
  value of `INTERPOLATION_DEPTH_LIMIT`), `max_str_bytes` (16 MiB) for one
  expanded value, and `max_total_bytes` (256 MiB) for the bytes the call
  reads and writes.  `value_with`, `expand_with`, `expand_document_with`
  and `check_with` take one, and the calls without `_with` use the
  defaults.  A reference is looked up in one step, and a value is
  expanded once per call and reused where the chain leaves room for its
  depth.  `prepare` and `expand_prepared` let a caller expand many
  values of one document at that cost.
- **The conversion.**  `inicfg.to_config_with` and
  `to_config_typed_with` take an `IniLimits`, whose `max_items`
  (1048576) bounds the entries `IniDefaultsFlattened` copies from the
  fallback section.  A repeated key is grouped in one pass.
- **The document.**  `inidoc.keys`, `local_keys` and `overlay` take one
  pass.
- Five fault kinds name the bounds: `IniDocumentTooLarge`,
  `IniKeyTooLong`, `IniValueTooLong`, `IniTooManyItems` and
  `IniExpansionTooLarge`.
- A section header's trailing comment is no longer held in memory when
  the header continues a section already open.
- `docs/security.md` lists each entry that reads text, its checks, and
  the assessment of this release.

## 0.1.0 — 2026-10-11

The first implementation of the interface published as 0.0.1.  Every
body is written, `novo test tests` runs thirty-three cases across the
three suites, and every example in the public documentation compiles.

The claims the implementation is built around are the ones 0.0.1's
entry named, and the test suite is written against them rather than
against the code: `iniread.parse` then `iniwrite.round_trip` is the
identity on a file nobody changed, byte for byte, and a malformed file
is refused with the line it failed on.  The identity is what makes a
tool that changes one value hand a person a one-line diff; it holds
only because the document keeps each entry's own delimiter, each
comment's own prefix and the blank lines the file had, and because a
value keeps its trailing whitespace when the dialect says
`trim_values = false`.

### Added

- `iniread` — the dialect as a value (`defaults()`, `configparser()`,
  `rust_ini()`), the parser that applies it, and `classify`, which
  answers what one line is without needing the line above it, for a
  caller writing a reader this package does not have.
- `inidoc` — the document, the lookup that falls back through
  `default_section` the way configparser does, and the edits: `set`,
  `remove`, `add_section`, `rename_section`, `overlay`, `get_all`.
- `iniinterp` — `%(name)s` and `${section:name}` as a step of their
  own, `references` and `has_references` for a caller asking what a
  file depends on, `escape` for text that must survive expansion,
  `expand_document` for a program that will never write the file back,
  and `check` for every dangling reference in one pass.  A cycle is
  `IniInterpolationCycle` at the line of the value that closed the
  loop, which is where the person who typed it will look.
- `iniwrite` — `round_trip` (exact), `render` with an `IniStyle`
  (imposing), `render_into` into a caller's buffer, `render_section`,
  `rendered_len` and `check`.  `check` is separate from `render`
  because the answer is almost always `None` and a `Result` on the
  ordinary path would put a match in front of every write.
- `inicfg` — the conversion in both directions.  `to_config` and
  `section_to_config` take a duplicate policy and a defaults policy as
  arguments; `from_config` refuses a tree with no INI spelling by
  name; `defaults_name` and `is_writable` answer the two questions a
  caller asks before it calls either.
- `tests/ini_edge_tests.nv` — seventeen cases the API suites do not
  reach: the line number and fault of a malformed file, the byte
  identity of a value with a trailing space, every refusal of
  `iniwrite.check`, the rendering styles, both conversion directions'
  fault names, the edges of interpolation, and the parser and document
  edges the dialect knobs open — a header that re-opens a section
  already handed to the document, CRLF, a `trim_values = false`
  continuation.  The API-level suites are `tests/iniread_tests.nv` and
  `tests/inicfg_tests.nv`.
- Three assertions inside `ini_edge_tests.nv` that a mutation battery
  measured as missing, each one a claim every other fixture in the
  package happened to satisfy for the wrong reason:
  - `IniDupFirstWins` read back through `get_all` and `round_trip`,
    because `get` answers the first value whether or not the later one
    was dropped, so the dropping had no oracle.
  - The line a cycle is reported at, because the depth limit answers
    the same KIND for a loop the chain check never sees, so a fault
    that had lost "at the value that closed the loop" passed every
    assertion that checked the kind alone.
  - A document holding TWO dangling references, because every other
    document in the three suites holds at most one, so a `check` that
    stopped at the first answered the same length everywhere else.

### Changed

- `IniFaultKind` has five more variants, because the interface
  declared five refusals and had no fault to answer them with.  A
  match over the enum needs the new arms.
  - `IniTreeTooDeep` — a tree nested deeper than `inicfg.CONFIG_DEPTH`
    handed back to `from_config`.  INI has no nesting.
  - `IniListHoldsCompound` — a list holding a table or a list, in the
    same call.  A repeated key in an INI file holds scalars.
  - `IniScalarAtRoot` — a scalar where a table of sections belongs.
    Every value in an INI file is inside a section.
  - `IniKeyNotWritable` and `IniValueNotWritable` — a key or a value
    `iniwrite.check` cannot spell under the dialect, each carrying the
    entry's line so a caller can point at it.
- With `trim_values = false`, a value's surrounding whitespace is now
  part of the value.  The parser trimmed the whole line before
  splitting it, so a value's trailing space was lost and `parse` then
  `round_trip` was not the identity on a file that had one — the
  claim the writing half is built on.  Found by the edge suite's
  trailing-space case and fixed in `iniread.parse`.
- Nine `x == false` assertions in the two API suites were written as
  `not x`, which is what `novo.lint`'s `redundant-bool` rule asks for
  and what cannot change a predicate.  They predate this release; the
  rewrite is this release's, and the edge suite's own comparisons were
  written the same way from the start.  No assertion changed its
  subject.

### Known

Measured while landing, and each one is a thing the format or the
dialect cannot express rather than a defect left in:

- `rust_ini()` names no fallback section, because rust-ini has none: a
  file with a `[DEFAULT]` section is read as a file that has a section
  called `DEFAULT`, and its keys are reached only under that name.
  `defaults()` and `configparser()` name one, because configparser's
  `DEFAULT` is a fallback every section inherits.
- Rendering normalizes spelling: the whitespace around a delimiter a
  caller built, the line ending, and the prefix of a comment that did
  not arrive with one.  `round_trip` reproduces all three for a file
  that was read.
- Under `trim_values` a value's edge whitespace is dropped, so a value
  with a significant trailing space has no spelling in that dialect —
  `iniwrite.check` refuses to write one rather than writing a value
  that reads back different.
- A value holding a newline is written as a four-space continuation
  and reads back with the indentation the reader strips only when
  `trim_values` is on.
- A document whose text did not end in a newline gains one, and a line
  holding nothing but whitespace becomes an empty line: a line's
  whitespace is not recorded.
- Text after a section header that is neither whitespace nor a comment
  is dropped: `[web] junk` parses, with the section's `comment_after`
  empty, and `round_trip` writes the header back without it.  INI has
  no place to keep it, and refusing the file would reject headers
  configparser accepts — it reads `[a] junk` and discards the tail the
  same way, measured against its own parser while landing this.
- `inicfg.to_config` checks interpolation over the whole document,
  including sections a `Dropped` or `Flattened` defaults policy
  excludes, so a dangling reference in a section the caller asked not
  to convert is still a fault.  The alternative — a policy that hides
  a fault the file has — is worse.
- `inicfg.section_to_config` reads its faults from `iniinterp.expand`,
  which by its own contract reports text that is not in the document
  and so carries no line.  A fault from that call has line `0`.

This release requires novo 0.23.0 or later.

## 0.0.5 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.4 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- config-core-nv: `^0.0.1` to `^0.1.0`.

## 0.0.3 — 2026-09-25

Every field of `IniOptions` is now declared `var`.  Under novo 0.10.0 a
field is assigned only when it is declared that way, and the way to
choose a dialect is to take `iniread.defaults()` and set the fields that
differ.  This is a change to a public declaration, but no program that
built against 0.0.2 stops building.  Every body is still `todo()`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md).

`IniFault` now declares the `impl Error` its own `Result` positions
require.  `Result<T, E>` has carried the bound `E: Error` since SPEC
§ 3.4, and the compiler enforced it only when `E` was declared in the
module that named it — so `Result<_, inierror.IniFault>` was accepted
across modules with no impl anywhere.  The impl is the signature this
package always meant; nothing else about the interface changed.

## 0.0.1 — 2026-09-11

The **interface**, before anyone implements it.  Every signature, every
type and every effect row is published; every body is `todo()`, and the
release is stamped `NOT IMPLEMENTED — interface only`.  Adding this
package works and calling it panics.

- Six modules.  `iniread` is the dialect and the read, `inidoc` the
  document and the edits on it, `iniinterp` the two interpolation
  spellings, `iniwrite` the writer, `inicfg` the conversion to a
  `config-core-nv` tree, and `inierror` the one fault type.
- **The dialect is a value the caller picks**, because INI has no
  specification and two real implementations disagree on almost every
  line.  `defaults()`, `configparser()` and `rust_ini()` are three
  named answers, and every field of `IniOptions` is a place two
  libraries differ — most visibly the inline comment, which
  configparser does not strip and rust-ini does, so `a = b ;c` is two
  different values depending on who wrote the file.
- **The document keeps the trivia**, which is what makes
  `iniread.parse` then `iniwrite.round_trip` the identity on a file
  nobody changed: every comment, every blank-line grouping, each
  entry's own delimiter and each comment's own prefix.  A tool that
  changes one value hands a person a one-line diff.
- Editing is on the document rather than in the writer for the same
  reason: `set` leaves the comment that explains the value, and
  `remove` takes it, because a file holding an explanation of a setting
  nobody has is worse than one that lost both.
- **Interpolation is a step of its own**, not something a read does.
  configparser expands on the way out of `get`, so a program that reads
  a value and writes the file back destroys the references it never
  touched.  Here `get` answers raw text always and `iniinterp.value`
  expands.  Both spellings — `%(name)s` and `${section:name}` — with
  chains resolved, `%%` and `$$` as literals, and a cycle named as a
  cycle rather than as a depth limit, because to the person who typed it
  those are one problem.  `iniinterp.check` finds every dangling
  reference in one pass, for a start-up path that would rather not
  discover one on Tuesday.
- **Four duplicate policies**, because all four are somebody's default:
  refuse (configparser strict), first wins, last wins with sections
  merging, and keep-all — which is rust-ini's multi-value property and a
  systemd unit's repeated `After=`, and the only list INI has.
- `inicfg.to_config` is **the one call `config-nv`'s ini adapter
  makes**, and its three decisions are arguments rather than
  assumptions: the fallback section is NOT flattened by default,
  because copying a file's own defaults into every section would make
  them outrank a later layer's explicit setting; a section name is one
  key, dots included, because INI has no nesting and splitting would
  merge sections a reader can see are distinct; and every value is a
  string unless the caller asks for `config-core-nv`'s own
  `infer_scalar`, so that an INI value and an environment variable reach
  `get_int` the same way.
- **One dependency, and the direction is the affordable one.**
  `config-core-nv` is `core` and has none of its own, so a consumer who
  only wanted to read a file pays for one package of pure arithmetic.
  The reverse — the adapter living in `config-core-nv` — is what that
  package's manifest refuses, because it would put a parser in the
  closure of a package whose subject is precedence.
- **No device claim.**  There is no `tests/embedded_probe.nv`: the
  document is a list of lists of strings.

The test vectors are configparser's own documented examples — the
`ssh_config`-shaped file its page opens with, and the two interpolation
examples — so a reviewer can check the port against that page rather
than against this package.
