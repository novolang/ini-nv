# Security

ini-nv reads configuration files that may come from outside a program:
a file in `/etc` another package installed, a user's own file, a
fragment a tool writes.  This page says where that text enters the
package, what the package checks, and what the caller gets when a check
fails.

## Untrusted input

| Entry | Sender | Limits | At the limit | Reach |
|---|---|---|---|---|
| `iniread.parse`, `iniread.read`: INI text under a dialect | whoever wrote the file | `IniOptions`, checked as the reader goes: the text at most `max_total_bytes` (64 MiB), refused before it is read; a key or a section name at most `max_key_bytes` (4096); a value, its continuation lines joined, at most `max_str_bytes` (16 MiB); one section at most `max_items` (1048576) keys, and the document at most `max_items` sections | `Err(IniFault)` with the line and the kind: `IniDocumentTooLarge`, `IniKeyTooLong`, `IniValueTooLong`, `IniTooManyItems` | none: no effect, no FFI, no raw pointer |
| `iniinterp.value`, `expand`, `expand_document`, `check`, and the `_with` forms: `%(name)s` and `${section:name}` | whoever wrote the values | `IniLimits`, for one call: a chain of references at most `max_depth` (10) long; one expanded value at most `max_str_bytes` (16 MiB); the bytes the call reads and writes at most `max_total_bytes` (256 MiB) | `Err(IniFault)` with `IniInterpolationCycle` or `IniExpansionTooLarge` and the line of the value; `check` lists the faults and stops at the call's byte limit | none |
| `inicfg.to_config`, `to_config_typed` and the `_with` forms: the document as a config-core-nv tree | as above | the expansion's limits, and under `IniDefaultsFlattened` at most `max_items` (1048576) entries copied from the fallback section in all | `Err(IniFault)`, `IniTooManyItems` for the copies | config-core-nv's value constructors |
| `inidoc` reads and edits, `iniwrite` | the caller's own document | none needed: each call is one pass over the document | — | none |

The package sits in the `core` layer.  It declares no effect, calls no
FFI function and holds no raw pointer.

### What a call costs

| Call | Time | Memory beyond the text and the document |
|---|---|---|
| `iniread.parse` | one pass over the text; a section and a key are found in one step | two maps, from section name and from key to the first occurrence |
| `iniinterp` | one index of the document's keys, then each value expanded once per call and reused by every later reference that leaves room for its depth; a later value of a repeated key is expanded afresh | the index and the expanded values, within the call's byte limit |
| `inicfg` | one expansion per value, and one step per entry to group a repeated key | the tree |
| `inidoc.keys`, `local_keys`, `overlay` | one pass over the sections involved | one map |

## Assessment

| | |
|---|---|
| Date | 2026-12-05 |
| Commit read | `e80e85d`, ini-nv 0.1.0 |
| Read | every file under `src/`, whole |

What was tried: documents of n, 2n, 4n and 8n sections, keys, repeated
keys, continuation lines, sections opened again, references and
fallback keys, each read, expanded, converted, listed and overlaid
under a timer; every `IniOptions` and `IniLimits` bound at its value and
one past it; values whose references multiply at every level, in both
spellings; chains at and past the depth bound, with values reused at
different depths; 4000 random documents under three dialects, read and
expanded by this release and by 0.1.0, with the answers compared; and
3000 documents changed at random from a fixed seed, read under three
dialects, written back, expanded, checked and converted with a time
check and an address-space limit.  The cases are in
`tests/limits_tests.nv`, `tests/growth_tests.nv`,
`tests/hostile_tests.nv` and `tests/mutation_tests.nv`.

Corrected in 0.2.0:

- The reader finds a section and a key in one step, joins a value's
  continuation lines once, and adds to a section opened again without
  copying it.
- The expansion looks a reference up in one step and expands each value
  once per call; the result of a reference is bounded in length, and
  the work of a call is bounded in bytes.
- The conversion groups a repeated key in one pass, and under
  `IniDefaultsFlattened` bounds the entries it copies.
- `inidoc.keys`, `local_keys` and `overlay` take one pass.
- A section header's trailing comment is no longer held when the header
  continues a section already open.

Nothing found is open.
