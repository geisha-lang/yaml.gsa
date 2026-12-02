# AGENTS.md — Maintenance & PR Rules (`yaml.gsa`)

Pure-Geisha YAML 1.2 (Core Schema) parser, lossless `YamlNode` AST, and canonical serializer (`yaml`), built on `parsec` and `std.codec` (`native`, `wasm32`, `wasm-gc`, `js`, `ios`).

## Branch, Worktree & Pull Request Workflow (No Direct Push to `main`)

`main` is protected on GitHub and gated by `Test (linux-x86_64)` and `Test (darwin-arm64)`.

1. **Never edit or commit directly on `main` in `~/code/yaml.gsa`**:
   - Keep `~/code/yaml.gsa` strictly on clean `main` (`git pull --ff-only`).
   - Always open an isolated `git worktree` on a feature/fix branch (`git -C ~/code/yaml.gsa worktree add -b <type>/<topic> <workspace>/yaml-wt origin/main`).
2. **Open a Pull Request & wait for CI before merging**:
   - Push your branch (`git push -u origin <branch>`), open a PR via `gh pr create`, and merge only after CI passes.
   - Do not self-merge breaking public API changes without user review.

## Architecture & Invariants

1. **Two-stage `parsec` + `std.codec` pipeline**:
   - `src/scanner.gsa`: deterministic indentation-aware YAML 1.2 scanner (indent stack, `simple_keys` tracking, flow depth, block scalars `|`/`>`, single/double-quoted escapes, anchors/aliases/tags, document markers `---`/`...`) emitting `Vec (TokEntry YamlTok)`.
   - `src/parser.gsa`: LL(1) recursive-descent parser over `parsec.TokCursor YamlTok` producing `YamlNode` (preserving `Span`, `Tag`, `ScalarStyle`), then lowering to `std.codec.Value` with YAML 1.2 Core Schema resolution, anchor/alias dereferencing (with cycle detection + expansion budget), optional `<<` merge keys, and duplicate-key checks.
   - `src/emit.gsa`: canonical YAML 1.2 serializer (`stringify`, `stringifyWith`, `stringifyAll`, `toYaml`, `toYamlWith`) with `verified def` contracts.
   - `src/yaml.gsa`: public facade aligned with `json.gsa` and `toml.gsa`.
2. **Strict YAML 1.2 Core Schema**:
   - Never coerce YAML 1.1 booleans (`yes`/`no`/`on`/`off`) or legacy octal (`010`) / sexagesimal (`1:20`) to non-strings.
   - Always enforce `maxDepth`, cyclic alias detection, and alias expansion budget to prevent Billion Laughs DoS.
3. **Cross-target & contracts**:
   - Keep 100% pure Geisha (only `parsec` dependency) so `native`, `wasm32`, `wasm-gc`, `js`, and `ios` all build cleanly.
   - Keep `verified def` contracts passing `geisha verify`.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 geisha fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha verify
MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc yaml
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test --release
MACOSX_DEPLOYMENT_TARGET=14.0 GEISHA_GC_HEAP_WORDS=4096 geisha test
```
