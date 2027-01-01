# jsonschema (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/jsonschema/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/jsonschema/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/jsonschema@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/jsonschema/](https://blood-libs.github.io/jsonschema/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.453 ms | 0.803 ms | **Blood 1.77× faster** |
| WASM32 `Oz` gz | 292.8 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 1355.0 KiB / 3624 KiB | 5870.7 KiB / 7632 KiB | -77% ELF |
| LLVM Tests | 290/290 passed (4.42s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) multi-draft JSON Schema validator supporting **Draft 4**, **Draft 6**, **Draft 7**, **Draft 2019-09**, and **Draft 2020-12**.

Independent port inspired by Rust's [`Stranger6667/jsonschema`](https://github.com/Stranger6667/jsonschema) (MIT), verified against the official [`JSON-Schema-Test-Suite`](https://github.com/json-schema-org/JSON-Schema-Test-Suite).

- **`caps: []` and `0 unsafe`:** zero host capabilities, zero FFI, native and `wasm32-unknown-unknown` ready.
- **Exact decimal arithmetic:** built over `std.json.Value` raw numeric spelling + `std.bigint.BigInt` (handles arbitrary-precision integers, exact `multipleOf` on decimals and `1e308 / 0.5`, and structural equality `1 == 1.0 == 1e0`).
- **Arena-compiled graph:** schemas compile once into an indexed `Vec<SchemaNode>` arena (`O(1)` recursive `$ref` cycle resolution, immutable borrow-only validation).
- **Effect-based resolution:** pure `service SchemaResolver` (`SchemaResolver.Empty`, `SchemaResolver.Memory`, or user-supplied layers) plus `Options.with_resource` for in-memory external schemas.
- **ECMA-262 regular expressions:** syntax validator and translator backed by Blood's official `pkg/regex` (`Matcher` DFA/PikeVM primary path with bounded-backtracking `PcreMatcher` fallback for lookaround/backreferences).

---

## Installation

Add `jsonschema` to your `package.blood` via a Git or local path dependency:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep { name: "jsonschema", source: .Git { url: "https://github.com/Blood-Libs/jsonschema.git", tag: "v0.2.0" } }
    ]
}
```

Or via `blood pkg add`:

```sh
blood pkg add github:Blood-Libs/jsonschema@v0.2.0
```

---

## Usage

### Basic validation (`is_valid`, `validate`, `iter_errors`)

```blood
namespace example

pub fn run_example() fails { jsonschema.CompileError, jsonschema.ValidationError } {
    let schema = r#"{
        "$schema": "https://json-schema.org/draft/2020-12/schema",
        "type": "object",
        "required": ["id", "email"],
        "properties": {
            "id": { "type": "integer", "minimum": 1 },
            "email": { "type": "string", "format": "email" }
        },
        "additionalProperties": false
    }"#

    // Compile once, validate many times
    let validator = jsonschema.options()
        .should_validate_formats(true)
        .build(std.json.Value.parse(schema)?)?

    // Boolean fast path (short-circuits on first failure)
    let ok = validator.is_valid_str(r#"{"id": 1, "email": "ada@example.com"}"#)?
    assert ok

    // Fail on first error
    validator.validate_str(r#"{"id": 1, "email": "ada@example.com"}"#)?

    // Collect every structured error (RFC 6901 instance_path & schema_path)
    let errs = validator.iter_errors_str(r#"{"id": 0, "email": "not-an-email"}"#)?
    for e in errs {
        let _text = e.format_text()
    }
}
```

### Explicit draft selection and in-memory registry

```blood
namespace example

pub fn draft_and_registry() fails { jsonschema.CompileError } {
    let sub = std.json.Value.parse(r#"{"type": "string", "minLength": 2}"#)?
    let root = std.json.Value.parse(r#"{"$ref": "https://local.test/nonempty.json"}"#)?

    let v = jsonschema.options()
        .with_draft(.Draft202012)
        .with_resource("https://local.test/nonempty.json", move sub)
        .build(root)?

    assert v.is_valid_str(r#""ok""#)?
    assert !v.is_valid_str(r#""x""#)?
}
```

### Pure effect service `SchemaResolver`

External `$ref` URIs can be resolved via Blood's `SchemaResolver` service without introducing I/O capabilities into the core:

```blood
namespace example

priv layer MyResolver: jsonschema.SchemaResolver {
    fn resolve(uri: str) -> Option<std.json.Value> {
        if uri == "https://example.test/positive.json" {
            try { .Some(std.json.Value.parse(r#"{"type": "integer", "minimum": 1}"#)?) } catch {
                std.json.Bad { .. } => .None,
            }
        } else {
            .None
        }
    }
}

pub fn with_resolver() fails { jsonschema.CompileError } {
    let root = std.json.Value.parse(r#"{"$ref": "https://example.test/positive.json"}"#)?
    let v = provide { MyResolver } {
        jsonschema.options().build_with_resolver(root)?
    }
    assert v.is_valid_str("42")?
    assert !v.is_valid_str("0")?
}
```

---

## Conformance Scoreboard (`JSON-Schema-Test-Suite`)

Measured directly on Blood `v0.0.26` BIR VM (`blood test --engine vm`) against `JSON-Schema-Test-Suite` commit `5010d028b8ad1ae1cce4ee85e495730cd38f374a`:

| Suite / Draft | Test Files (`test` fns) | Assertions Passed | Total Assertions | Pass Rate |
|---|---:|---:|---:|---:|
| **Draft 4** (core) | 37 / 37 | 723 | 723 | **100.0%** |
| **Draft 6** (core) | 45 / 45 | 942 | 942 | **100.0%** |
| **Draft 7** (core) | 54 / 54 | 1,036 | 1,036 | **100.0%** |
| **Draft 2019-09** (core) | 60 / 60 | 1,372 | 1,372 | **100.0%** |
| **Draft 2020-12** (core) | 59 / 59 | 1,402 | 1,402 | **100.0%** |
| **Format assertions** (17 formats, Draft 2020-12) | 17 / 17 | 680 | 680 | **100.0%** |
| **Optional suite** (`bignum`, `float-overflow`, `ecmascript-regex`, `non-bmp-regex`, `cross-draft`, `format-assertion`) | 6 / 6 | 127 | 127 | **100.0%** |
| **API & unit tests** (`api_tests.blood`) | 8 / 8 | — | — | **100.0%** |
| **Total** | **286 / 286** | **6,282** | **6,282** | **100.0%** |

---

## Feature & Parity Matrix vs `Stranger6667/jsonschema`

| Feature | Status | Notes |
|---|---|---|
| Drafts 4, 6, 7, 2019-09, 2020-12 | Full | Auto-detected from `$schema` or pinned via `Options.with_draft` |
| Boolean schemas (`true` / `false`) | Full | Draft 6+ and `$ref` targets |
| `$id` / `id`, `$defs` / `definitions`, `$anchor` | Full | RFC 3986 base URI resolution + embedded resources |
| `$ref` (RFC 6901 JSON Pointer + fragments) | Full | Draft 4/6/7 sibling-ignoring vs Draft 2019-09+ sibling evaluation |
| `$recursiveRef` / `$recursiveAnchor` (Draft 2019-09) | Full | Dynamic scope stack |
| `$dynamicRef` / `$dynamicAnchor` (Draft 2020-12) | Full | Bookending + outermost dynamic scope resolution |
| Custom metaschemas & `$vocabulary` | Full | Enables/disables vocabularies from resolved metaschema |
| `type`, `enum`, `const` | Full | Exact numeric equality (`1 == 1.0`), `integer` vs `number` |
| `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf` | Full | Draft 4 bool vs Draft 6+ numeric; exact arbitrary-precision decimal |
| `minLength`, `maxLength`, `pattern` | Full | Unicode codepoint length; ECMA-262 regex translation |
| `items`, `prefixItems`, `additionalItems`, `contains`, `minContains`, `maxContains`, `minItems`, `maxItems`, `uniqueItems` | Full | Structural JSON equality + hash bucketing for large arrays |
| `properties`, `patternProperties`, `additionalProperties`, `propertyNames`, `required`, `dependentRequired`, `dependentSchemas`, `dependencies`, `minProperties`, `maxProperties` | Full | HashDoS-resistant `std.SecureMap` |
| `allOf`, `anyOf`, `oneOf`, `not`, `if` / `then` / `else` | Full | Full annotation propagation without premature short-circuit under `unevaluated*` |
| `unevaluatedProperties`, `unevaluatedItems` | Full | Correct Draft 2019-09 vs Draft 2020-12 `contains` annotation semantics |
| `format` assertions (opt-in or via vocabulary) | 17 formats | `email`, `idn-email`, `hostname` (RFC 1034 & RFC 5891/5892 Punycode), `ipv4`, `ipv6`, `uri`, `uri-reference`, `iri`, `iri-reference`, `uri-template`, `uuid`, `date`, `time`, `date-time`, `duration`, `json-pointer`, `relative-json-pointer`, `regex` |
| Validation modes & structured errors | Full | `is_valid`, `validate`, `iter_errors`, `ValidationError { instance_path, schema_path, keyword, message }` |
| Remote HTTP / filesystem fetching | Out of scope (pure core) | Abstracted via `service SchemaResolver`; host apps can supply custom layers |
| `idn-hostname` full UTS #46 / Bidi tables | Partial / Phase 2 | `hostname` A-labels (`xn--`) pass 61/61 RFC 5891/5892 tests; full Unicode `idn-hostname` UTS #46 mapping & Bidi checks are left for Phase 2 |
| `contentEncoding` / `contentMediaType` assertion | Annotation-only | Matches Draft 2019-09 / 2020-12 default specification behavior |
| Structured Output v1 (`flag`/`list`/`hierarchical` JSON output), bundler, dereferencer, compile-time macros | Phase 2 | Core validation, error reporting, and multi-draft referencing are implemented |

---

## Known Limitations

1. **`idn-hostname` format:** ASCII and Punycode A-label `hostname` validation passes 100% (61/61, including RFC 3492 + RFC 5891/5892 contextual rules), while full Unicode `idn-hostname` (UTS #46 normalization + RFC 5893 Bidi rule) is not yet enabled as a separate format validator.
2. **Pure core (`caps: []`):** HTTP and filesystem `$ref` fetching are intentionally excluded from the core package so it remains `wasm32`-compatible and capability-free. External schemas are supplied via `Options.with_resource` or a `SchemaResolver` layer.
3. **BIR VM & parameterized layers:** On Blood `v0.0.26`, `SchemaResolver.Memory(map)` compiles cleanly (`blood check`/`blood lint`), while the BIR VM test runner currently classifies parameterized layers capturing heap state as requiring native execution; stateless `SchemaResolver` layers and `Options.with_resource` execute natively on the BIR VM.
4. **Optional `zero-terminated-floats` (Draft 4):** Per JSON Schema Draft 6+ and mathematical JSON number semantics, `1.0` is treated as an `integer` across all drafts (passing all required Draft 4–2020-12 suite tests).

---

## Module Layout

| File | Role |
|---|---|
| `types.blood` | `Draft`, `VocabularyFlags`, `Options`, `CompileError`, `ValidationError`, `service SchemaResolver` |
| `decimal.blood` | Exact `JsonDecimal`, modular `multipleOf`, Unicode codepoint length, structural JSON equality & hashing |
| `pointer.blood` | RFC 6901 JSON Pointer, percent-decoding, RFC 3986 URI reference resolution |
| `ecma_regex.blood` | ECMA-262 regex syntax validator & translator to `pkg/regex` (`Matcher` + `PcreMatcher`) |
| `format.blood` | 17 RFC-compliant format validators (including RFC 3492 Punycode & RFC 5891/5892 IDNA) |
| `compiler.blood` | Multi-draft resource/anchor indexer, `$vocabulary` parser, memoized arena compiler |
| `validator.blood` | Evaluation engine (`is_valid`, `validate`, `iter_errors`), annotation tracker, dynamic scope stack |
| `lib.blood` | Top-level ergonomic API facade |

---

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `Stranger6667/jsonschema` 0.68.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`9158523795230749171`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Compile a Draft 2020-12 schema (`$defs`/`$ref`, `allOf`/`anyOf`/`oneOf`, `pattern`, `format` assertions, `uniqueItems`, `dependentRequired`) and validate 500 JSON documents (250 valid / 250 invalid).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.453 ms/call | 0.803 ms/call | **Blood 1.77× faster** |
| **`v0.1.0` → `v0.2.0` speedup** | `2.025 ms` → **`0.453 ms`** | — | **4.47× faster** (5.35× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 3624 KiB | 7632 KiB | -53% |
| **Native ELF binary** (stripped release) | 1355.0 KiB | 5870.7 KiB | -77% |
| **Release build time** (cold) | 11.9s | 25.1s | 2.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.971 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 1142.1 KiB / **401.8 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 707.9 KiB / **292.8 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=290 executed=290 passed=290 failed=0 skipped=0 refused=0` (4.42s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, static `needs_annotations` analysis and a zero-allocation boolean `is_valid()` fast path (proven with `@budget(max_heap_allocs: 0)`) delivered a **4.47× speedup** (`2.025 ms` → `0.453 ms`), beating Rust by **1.77×** with 53% lower RSS and 77% smaller ELF. Rust `jsonschema` still fails freestanding `wasm32-unknown-unknown` (6 `wasm-bindgen`/`getRandomValues` host imports), while Blood runs 100% freestanding (`0` imports) at `0.971 ms`.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **MIT License** — see [`LICENSE`](./LICENSE) and [`NOTICE.md`](./NOTICE.md).
