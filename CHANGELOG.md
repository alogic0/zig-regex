# Changelog

## Unreleased

## 0.2.4 — 2026-12-03

- Build the library, Wasm target, package caller and version helper with Zig 0.17.1.

## 0.2.3 — 2026-11-16

- Read bounded local UTF-8 context for word and start-half-boundary assertions,
  avoiding repeated prefix scans during unanchored matching. Preserve Unicode
  and ASCII-only classification, malformed-byte handling, captures and byte
  offsets, including the existing classification inside multi-byte sequences.
- Compare predecessor lookup with forward decoding across every two-byte
  input and mixed valid/malformed sequences. Exercise growing misses and late
  captures, the independent package caller and freestanding Wasm execution.

## 0.2.2 — 2026-11-12

- Accept unescaped literal punctuation such as `.`, `+`, `?`, `*`, `$`, `|`,
  parentheses, braces and commas in character classes, including ranges and
  negated classes. Make a leading `]` usable as a literal class member while
  preserving class-set subtraction/intersection and the empty-class diagnostic.

- Require Zig 0.17.0 for the library, package caller, tooling and CI. Remove
  the older-compiler enum-conversion compatibility layer and use the pinned
  compiler's builtins directly.
- Add a pinned `zig-package-version` development dependency, a standalone
  wrapper and `versions.zon` for the manifest and current README markers.
- Reject inconsistent versions during release preparation and check version
  updates in disposable directories. The regex module retains its existing
  runtime dependency boundary.

## 0.2.1 — 2026-11-11

- Prepare the GitHub README, bug and feature forms, pull request template and
  first-upload instructions.
- Verify release archives as dependencies with empty caches on both supported
  compilers, in addition to testing the extracted source and package fixture.
- Keep repository metadata out of source archives and preserve LF line endings.
- Preserve the 0.2.0 tag and artifacts; matching behavior and the public API are
  unchanged.

## 0.2.0 — 2026-11-03

- Qualify the pure regex core on Zig 0.15.2 alongside the default Zig 0.17.0,
  using portable enum-conversion aliases and retaining consumer-owned CLI/IO.
- Exercise native, Wasm and independent package callers on both compilers.
- Expose the inherited SIMD literal prefilter as a per-compilation opt-in,
  retaining the disabled default and keeping application build options outside
  the library.
- Use filesystem paths in the archive-fetch instructions; retain relative
  `file:` URLs in dependency manifests and verify consumer builds from an empty
  global cache.

## 0.1.0 — 2026-11-03

- Extract the allocator-owned parser/HIR/NFA/VM/DFA and Unicode tables into an
  independent Zig 0.17.0 package with the public `regex` module.
- Preserve captures, byte offsets, raw-byte matching, instruction admission and
  scoped case modes; keep search/replacement and IO policy with consumers.
- Repair inherited partial-construction and allocation-failure cleanup, including
  named captures, scoped folding, NFA/VM state and literal prefilters.
- Honor inline `(?i)` with the global case-folding default off while preserving
  nested disabling scopes and ordinary literal-prefilter behavior.
- Include native and freestanding Wasm callers, an independent package fixture,
  Debug/ReleaseSafe CI and reproducible source-distribution tooling.
- Retain the original MIT and Unicode notices and extraction provenance.
