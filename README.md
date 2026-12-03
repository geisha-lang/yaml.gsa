# yaml.sdr

Pure-Sidra YAML 1.2 (Core Schema) parser, lossless `YamlNode` AST, and canonical serializer, built on [`parsec`](https://github.com/sidra-lang/parsec.sdr) and `std.codec` (`native`, `wasm32`, `wasm-gc`, `js`, `ios`).

## Installation

Add `yaml` to your `sidra.toml`:

```toml
[deps]
yaml = { git = "github.com/sidra-lang/yaml.sdr", version = "0.1.0" }
```

## Quick Example

```sidra
use std.result.{Result, Ok, Err}
use std.codec.{Encode, Decoder, object, (:=), (|>), succeed, req, str, int}
use yaml.{parse, stringify, toYaml, decodeString}

def main(): Void = {
    let raw = "name: sidra\nver: 2\n";
    match parse(raw) {
        Ok(val) -> printLn(stringify(val)),
        Err(msg) -> printLn(msg),
    }
}
```

## Features

- **100% `std.codec` compatible**: `parse`, `parseError`, `parseNamed`, `decodeString`, `stringify`, `toYaml` mirror `json.sdr` and `toml.sdr`, plus multi-document `parseAll` / `decodeAll` / `stringifyAll`.
- **Lossless `YamlNode` AST**: `parseNode` / `parseNodes` preserve source `Span`, `Tag`, `ScalarStyle`, and non-string keys before lowering to `std.codec.Value`.
- **Strict YAML 1.2 Core Schema**: No YAML 1.1 traps (`yes`/`no`/`on`/`off` stay strings; `0o`/`0x` integers; `.inf`/`.nan` floats; explicit `!!str`/`!!int`/`!!float`/`!!bool`/`!!null` tags).
- **Safe anchors, aliases & merge keys**: Supports `&anchor`, `*alias`, and `<<` merge keys with cycle detection, max nesting depth, and alias expansion budget (Billion Laughs protection).
- **Compiler-grade 1D diagnostics**: Powered by `parsec.TokCursor` and `parsec.formatParseError`.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc yaml
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
```
