# yaml.gsa

Pure-Geisha YAML 1.2 (Core Schema) parser, lossless `YamlNode` AST, and canonical serializer, built on [`parsec`](https://github.com/geisha-lang/parsec.gsa) and `std.codec` (`native`, `wasm32`, `wasm-gc`, `js`, `ios`).

## Installation

Add `yaml` to your `geisha.toml`:

```toml
[deps]
yaml = { git = "github.com/geisha-lang/yaml.gsa", version = "0.1.0" }
```

## Quick Example

```geisha
use std.result.{Result, Ok, Err}
use std.codec.{Encode, Decoder, object, (:=), (|>), succeed, req, str, int}
use yaml.{parse, stringify, toYaml, decodeString}

def main(): Void = {
    let raw = "name: geisha\nver: 2\n";
    match parse(raw) {
        Ok(val) -> printLn(stringify(val)),
        Err(msg) -> printLn(msg),
    }
}
```

## Features

- **100% `std.codec` compatible**: `parse`, `parseError`, `parseNamed`, `decodeString`, `stringify`, `toYaml` mirror `json.gsa` and `toml.gsa`, plus multi-document `parseAll` / `decodeAll` / `stringifyAll`.
- **Lossless `YamlNode` AST**: `parseNode` / `parseNodes` preserve source `Span`, `Tag`, `ScalarStyle`, and non-string keys before lowering to `std.codec.Value`.
- **Strict YAML 1.2 Core Schema**: No YAML 1.1 traps (`yes`/`no`/`on`/`off` stay strings; `0o`/`0x` integers; `.inf`/`.nan` floats; explicit `!!str`/`!!int`/`!!float`/`!!bool`/`!!null` tags).
- **Safe anchors, aliases & merge keys**: Supports `&anchor`, `*alias`, and `<<` merge keys with cycle detection, max nesting depth, and alias expansion budget (Billion Laughs protection).
- **Compiler-grade 1D diagnostics**: Powered by `parsec.TokCursor` and `parsec.formatParseError`.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 geisha fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha verify
MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc yaml
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
```
