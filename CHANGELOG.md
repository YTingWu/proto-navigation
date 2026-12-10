# Change Log

All notable changes to the "proto-navigation" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [0.2.12] – 2026-12-10

### Security
- Upgraded `protobufjs` to `^7.6.6` (from `^7.6.5`, declared runtime dependency; not imported by `src/`) to remediate GHSA-vr58-973w-rrxh (unbounded recursion in `Any.fromObject`) and GHSA-85hq-9rm8-3w8q (malformed input decoded across field/message boundaries).
- Added override `cross-spawn` → `^7.1.1` (dev-only via `eslint`, `webpack-cli`, `c8`; resolves `7.1.2`) to remediate GHSA-ghv9-86vm-4v8m (critical), GHSA-m6qr-m48x-3xhh, and GHSA-w3gc-668g-rf8f — Windows command/argument injection when spawning batch files.
- Raised scoped overrides `glob@>=9` → `^14.0.6` (resolves `14.0.9`) and `minimatch@>=7` → `^11.0.8` (resolves `11.0.12`) to remediate GHSA-qxr8-q827-836c, GHSA-c6wh-w8c3-cv3g (glob `ignore` handling) and GHSA-cf2h-pxjq-68xw (high), GHSA-c859-jr93-m5j4, GHSA-hqmv-qgp3-jx75 (minimatch).
- Added override `rimraf@<4` → `^6.1.4` (dev-only via `eslint@8` → `file-entry-cache` → `flat-cache`) so the last `glob@7` copy is dropped; `flat-cache` only calls `require('rimraf').sync(file, { glob: false })`, which rimraf 6 still exports — smoke-tested.
- Added override `terser` → `^5.51.3` (dev-only via `terser-webpack-plugin`; resolves `5.51.4`) to remediate GHSA-6jpm-p5cq-9q44 (input sourcemap `sourcesContent` leak).
- `npm audit` now reports 0 vulnerabilities; verified with `npm run lint`, `npm run package`, and `npm test` (31/31 passing).

## [0.2.11] – 2026-11-10

### Security
- Upgraded `fast-uri` override to `^4.2.3` (from `^4.1.4`, dev-only transitive via `webpack` → `schema-utils` → `ajv`) — latest release — to remediate six advisories (Dependabot: CVE-2026-110725, CVE-2026-110095, CVE-2026-110180, CVE-2026-110306):
  - GHSA-hrr3-gc8f-f4qj — inconsistent host case normalization via percent-encoded octets
  - GHSA-jvvf-x445-j334 — mailto header injection via percent-encoded field-name desynchronization
  - GHSA-w74x-v6f9-j3xg — URI scheme spoofing via percent-encoded scheme decoding
  - GHSA-xhq7-xmqj-769h — improper path equivalence in relative reference normalization
  - GHSA-wjr9-j795-jxcr — host confusion via unchecked WHATWG host canonicalization
  - GHSA-333x-w4r6-6crp — scheme injection via an unescaped first-segment colon in suffix references
- Upgraded `brace-expansion` override to `^2.1.7` (from `^2.1.4`, dev-only), now scoped as `brace-expansion@<3` so `minimatch@11` can keep its own `brace-expansion@5`. Remediates GHSA-q2hr-2g5m-vwhr, GHSA-qhr7-859c-m2p7, GHSA-6j4f-fj2g-mc7p (high, DoS).
- Upgraded `serialize-javascript` override to `^7.1.4` (from `^7.0.5`, dev-only via `mocha`) to remediate GHSA-m5mm-p8h7-m29v (XSS via unescaped `</script`).
- Added scoped overrides `glob@>=9` → `^14.0.4` and `minimatch@>=7` → `^11.0.5` (dev-only via `@vscode/test-cli`, `mocha`, `c8`, `@typescript-eslint/typescript-estree`) to remediate GHSA-3g3m-2fjr-6pw4 (glob AbortSignal bypass) and GHSA-g3hv-75wg-m249 (minimatch globparts DoS). `eslint@8`'s `minimatch@3` / `glob@7` are untouched. `npm audit` now reports 0 vulnerabilities; verified with `npm run lint`, `npm run package`, and `npm test` (31/31 passing).

## [0.2.10] – 2026-09-17

### Security
- Upgraded `js-yaml` override to `^5.4.2` (from `^4.3.1`, dev-only transitive via `eslint` → `@eslint/eslintrc` and `@vscode/test-cli` → `mocha`) to remediate GHSA-2883-xcg3-v3hh (CVE-2026-84375, high) — `maxTotalMergeKeys` did not count empty mapping merge sources, allowing quadratic CPU consumption from a crafted YAML document. Patched upstream in `4.3.2`; jumped to the latest `5.4.2` per project policy of tracking the newest release rather than the minimum patched version. Verified both call sites (`eslintrc`'s and `mocha`'s config loaders) only use the unaffected `yaml.load()` API — `safeLoad`/`safeDump` and other APIs removed in v5 are not used — and confirmed with a clean `npm run lint`, `npm run compile`, `npm run compile-tests`, and `npm test` (31/31 passing).

## [0.2.9] – 2026-09-07

### Security
- Upgraded `fast-uri` override to `^4.1.4` (from `^3.1.5`) to remediate four advisories where attacker-crafted URIs bypass host-allowlist/SSRF checks (transitive via `webpack` → `schema-utils` → `ajv`):
  - GHSA-5jgf-p345-68v8 (high) — host confusion via skipped IDN canonicalization on scheme-relative references
  - GHSA-f65p-4m7j-42xc (high) — SSRF via malformed IPv6 normalization
  - GHSA-fph4-wmhf-6fwf (high) — SSRF via repeated hostname percent-decoding
  - GHSA-jqff-g426-hqxp (high) — host confusion via percent-encoded scheme normalization
- Added `browserslist` override `^4.28.7` (dev-only transitive via `webpack`) to remediate two advisories:
  - GHSA-c83g-rgw3-j3cx (high) — unbounded memory growth via distinct query results leading to OOM
  - GHSA-73wf-gq9-2v4g (high) — uncaught crash via prototype write through untrusted `browserslist-stats.json`

## [0.2.8] – 2026-08-07

### Security
- Upgraded `fast-uri` override to `^3.1.5` (from `^3.1.2`) to remediate two host-confusion advisories that let attacker-crafted URIs bypass host-based allowlist/SSRF checks by parsing differently in `fast-uri` than in Node's WHATWG URL parser (transitive via `webpack` → `schema-utils` → `ajv`):
  - GHSA-v2hh-gcrm-f6hx (CVE-2026-16221, high, CVSS 7.5) — literal backslash not treated as an authority delimiter; patched in `3.1.4`
  - GHSA-7p8r-x3mc-p8w7 (CVE-2026-18446, high, CVSS 7.5) — backslash/forward-slash equivalence mismatch vs. Node's URL parser; patched in `3.1.5`
- Upgraded `brace-expansion` override to `^2.1.4` (from `^2.0.2`, dev-only transitive via `eslint`/`mocha`/`c8`) to remediate three DoS advisories:
  - GHSA-3jxr-9vmj-r5cp (high) — exponential-time expansion of consecutive non-expanding `{}` groups
  - GHSA-mh99-v99m-4gvg (high) — unbounded expansion length causing an out-of-memory crash
  - GHSA-rgw5-rvv9-x895 (high) — unbounded intermediate arrays bypassing the prior mitigation
- Upgraded `js-yaml` override to `^4.3.1` (from `^4.3.0`, dev-only transitive via `eslint`) to remediate GHSA-5p4m-2wfm-xmqj (CVE-2026-59870, high) — quadratic CPU consumption in `!!omap` resolution

## [0.2.7] – 2026-07-07

### Security
- Upgraded `protobufjs` to `^7.6.5` (from `7.5.8`) to remediate a denial-of-service advisory:
  - GHSA — Denial of service through unbounded `Any` expansion during JSON conversion (Dependabot alert #54; requires `protobufjs ≥7.6.3`)
- Added `js-yaml` override to `^4.3.0` to remediate a quadratic-complexity DoS in merge key handling via repeated aliases (GHSA-h67p-54hq-rp68, dev-only transitive via `eslint` and `@vscode/test-cli` → `mocha`)

## [0.2.6] – 2026-05-14

### Security
- Upgraded `protobufjs` to `^7.5.8` (resolves to `7.5.8`, bringing transitive `@protobufjs/utf8` to `1.1.1`) to remediate 7 advisories on `protobufjs ≤7.5.5` and `@protobufjs/utf8 ≤1.1.0`:
  - GHSA-685m-2w69-288q (high) — DoS via unbounded protobuf recursion
  - GHSA-66ff-xgx4-vchm (high) — Code injection through bytes field defaults in generated `toObject` code
  - GHSA-75px-5xx7-5xc7 (high) — Code-generation gadget after prototype pollution
  - GHSA-jvwf-75h9-cwgg (high) — Process-wide DoS through unsafe option paths
  - GHSA-2pr8-phx7-x9h3 (medium) — DoS from crafted field names in generated code
  - GHSA-fx83-v9x8-x52w (medium) — Prototype injection in generated message constructors
  - GHSA-q6x5-8v7m-xcrf (medium) — Overlong UTF-8 decoding in `@protobufjs/utf8`

## [0.2.5] – 2026-05-11

### Security
- Added `fast-uri` override to `^3.1.2` to remediate path traversal via percent-encoded dot segments (GHSA-69h6-vmm5-x7h2, transitive via `webpack` → `schema-utils` → `ajv`)

## [0.2.4] – 2026-04-20

### Security
- Upgraded `protobufjs` to `7.5.5` to remediate critical arbitrary code execution vulnerability (CVE-2026-41242, CVSS 9.4)

## [0.2.3] – 2026-04-09

### Added
- Added `homepage` field in `package.json` pointing to the extension's landing page

## [0.2.2] – 2026-04-09

### Security
- Updated dependency overrides to remediate moderate severity vulnerabilities:
  - `serialize-javascript` upgraded to `^7.0.5` (CVE-2026-34043)
  - `picomatch` upgraded to `^2.3.2` (CVE-2026-33672)
  - `brace-expansion` upgraded to `^2.0.2` (GHSA-f886-m6hf-6m8v: zero-step sequence DoS)

## [0.2.1] – 2026-03-19

### Fixed
- Updated development and test dependencies to remediate upstream security advisories affecting `@typescript-eslint/*`, `minimatch`, `ajv`, `flatted`, and the VS Code test toolchain

## [0.2.0] – 2026-02-09

### Added
- **Built-in Syntax Highlighting**: Added native TextMate grammar for `.proto` files, eliminating external extension dependency
  - Complete proto2 and proto3 syntax support (based on protobuf-vsc grammar)
  - Highlights keywords, comments, strings, messages, services, RPCs, options, and more
- **Enhanced Navigation for Request/Response**: Both "Go to Definition" (`F12`) and "Go to Implementation" (`Cmd/Ctrl+F12`) now navigate to message definitions in proto files for Request/Response types
  - Previously, `Cmd+F12` on Request/Response returned nothing
  - Now provides consistent navigation experience for message types

### Changed
- **Breaking:** Removed `DrBlury.protobuf-vsc` from extension dependencies
  - Extension now provides its own syntax highlighting
  - Users no longer need to install external protobuf extensions
  - If you were using DrBlury's advanced features (diagnostics, formatting, compilation), you'll need to install it separately
- Implementation Provider behavior: now returns proto definition for message types instead of nothing

### Fixed
- `Cmd/Ctrl+F12` (Go to Implementation) now works on Request/Response message types

## [0.1.2] – 2026-02-09

### Changed
- **Documentation**: Refactored README.md for better UX with emoji icons, clear section structure, and Quick Start guide
- **Package Metadata**: Improved extension description and added relevant keywords for better marketplace discoverability
- **Categories**: Added "Programming Languages" category for better VS Code marketplace categorization

## [0.1.1] – 2026-02-09

### Added
- **Python Support**: Added support for Python service implementations (`.py` files) alongside C# (`.cs` files)
  - Searches for `*Service.py` files in implementation directory
  - Recognizes Python function pattern: `def {MethodName}(`
  - Excludes Python cache directories (`__pycache__`, `venv`, `.venv`)
- **Configuration Setting**: New `protoNavigation.implementationRootDirectory` setting to customize where to search for service implementations
  - Default: `Services/` (relative to proto file's parent directory)
  - Users can specify custom paths like `src/services/`
- **F1 Command**: `ProtoNavigation: Set Implementation Root Directory` command to configure implementation root directory
  - Interactive dialog with input validation
  - Option to save to User Settings (global) or Workspace Settings (project-specific)
  - Shows current value as default
- Comprehensive test suite for Python support and configuration handling

### Changed
- **Command Rename**: Updated command title from `Set Proto Service File` to `ProtoNavigation: Set Proto Service File` for better visibility in command palette
- **Search Logic**: Implementation search now supports both C# and Python files simultaneously
- **Priority**: Search priority now respects: proto file directive → user configuration → default `Services/` directory
- Enhanced logging to show C# and Python file counts separately

### Fixed
- Service file path handling now correctly supports both `.cs` and `.py` extensions

## [0.1.0] – 2026-02-09

### Added
- **Implementation Provider**: Added support for "Go to Implementation" (Cmd+F12 / Ctrl+F12) to jump directly to C# service method implementations
- **Detailed Logging**: New "Proto Navigation" output channel showing search process, file matches, and navigation results
- **Auto-activation**: Extension now automatically activates when opening `.proto` files or when workspace contains proto files
- **Smart Search**: Automatically searches for service implementations in `Services/` directory when no `service_file` directive is specified
- Comprehensive test suite covering proto parser, cache manager, and integration with real `.proto` files
- GitHub Actions CI/CD pipeline: lint, test, and package on push/PR; publish `.vsix` on tagged release
- Architecture documentation in README

### Changed
- **Breaking:** Replaced dependency on `zxh404.vscode-proto3` with `DrBlury.protobuf-vsc` for language server and syntax support
- Refactored monolithic `extension.ts` into decoupled modules: `providers/definitionProvider`, `services/protoParser`, `services/serviceFileResolver`, and `cache/cacheManager`
- Activation events now support `onLanguage:proto`, `onLanguage:proto3`, `onLanguage:protobuf`, and `workspaceContains:**/*.proto`
- Improved service file search with priority: Services directory → parent directory → fallback
- Enhanced proto parser to skip double-commented directives (`////`)

### Fixed
- Go to Definition and navigation features now work correctly with the protobuf-vsc language server
- Improved error handling throughout the definition provider and service file resolver
- Service file search now excludes proto files and uses precise regex matching

## [Unreleased]

- Initial release