# Changelog

All notable changes to `jsonschema` (Blood) are documented in this file.

## [0.2.0] - 2026-12-30

### Performance
- **Zero-allocation pure boolean fast-path (`Validator.is_valid`):**
  - Added static subgraph reachability analysis (`ObjectNode.needs_annotations` and `Validator.needs_annotations`) and `uses_dynamic_scope` tracking at compile time.
  - When `needs_annotations == false`, `is_valid()` dispatches directly to `eval_node_fast`, completely eliminating `ValidationError` vectors, `EvalAnnotations` maps, RFC 6901 `instance_path` / `schema_path` string allocations, error message formatting, and `dynamic_scope` cloning on `anyOf`/`oneOf`/`not`/`if`/`contains`.
  - Added precomputed `kw_flags` bitmask, tail-loop pure `$ref` traversal, boolean `additionalProperties` fast flags, and immediate short-circuiting on first keyword violation.
  - Added zero-allocation small-object evaluation (`n <= 32` keys) avoiding per-object `std.SecureMap` allocation and key cloning while keeping `std.SecureMap` HashDoS resistance for larger objects (`n > 32`) and schemas (`properties.len() > 12`).
- **Zero-allocation hot format validators (`format.blood`):**
  - Added compile-time `FormatKind` enum dispatch (eliminating per-instance string chains).
  - Added branchless 256-byte ASCII character-class lookup table (`FMT_CC`).
  - Rewrote `email`, `idn-email`, `hostname`, `ipv4`, `ipv6`, `date`, `time`, `date-time`, and `uri`/`iri` to scan raw `[u8]` slices in a single pass with zero heap allocations and zero UTF-8 `str` slicing.
- **Zero-allocation numeric validation & equality (`decimal.blood`):**
  - Added `parse_fast_i64` + precompiled `i64` schema bounds (`minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`) for exact integer comparisons in a single pass.
  - Added zero-allocation `is_json_number_integer`, `ParsedNumView`, `cmp_num_view_decimal`, `num_views_equal`, and pure-`u64` modular exponentiation fast-path for `multipleOf` (falling back to `std.bigint.BigInt` for arbitrary-precision mantissas).
  - Added zero-allocation small-object comparison in `json_objects_equal` and eliminated tuple copies in `json_values_equal`.
- **Deterministic ASCII sequence regex engine (`ecma_regex.blood`):**
  - Added `CompiledRegex.AsciiSeq` for strictly deterministic full-string anchored (`^...$`) ASCII patterns using 128-bit character-class bitmaps (fast compile, zero-allocation match, automatic fallback to `pkg/regex` `Matcher`/`PcreMatcher` for all other ECMA-262 patterns).
- **Zero-clone schema compilation & pointer resolution (`compiler.blood`, `pointer.blood`):**
  - Added `resolve_json_pointer_view` for zero-clone JSON Pointer traversal.
  - Eliminated deep `std.json.Value` cloning during document indexing and node compilation, and consolidated `compile_node` keyword extraction into a single object pass.

### Added
- GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, VM + native tests, `blood lint`, and purity audit (`caps: []`, `0 unsafe`).
- Fast-path equivalence tests (`is_valid()` vs `validate()` / `iter_errors().is_empty()`) covering `unevaluatedProperties`, `unevaluatedItems`, `$dynamicRef`, `$recursiveRef`, `allOf`/`anyOf`/`oneOf`/`not`, `format`, and `uniqueItems`, plus `@budget(max_heap_allocs: 0)` allocation proofs.

## [0.1.0] - 2026-12-30

### Added
- Initial pure Blood (`v0.0.26`, `caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`) multi-draft JSON Schema validator supporting Draft 4, Draft 6, Draft 7, Draft 2019-09, and Draft 2020-12.
- 100.0% conformance (`6,282 / 6,282` assertions across 286 test groups) against the official `JSON-Schema-Test-Suite`.
- Exact arbitrary-precision decimal arithmetic, 17 RFC-compliant format validators (including RFC 3492 Punycode & RFC 5891/5892 IDNA), ECMA-262 regex translation over `pkg/regex`, and pure `service SchemaResolver`.
