# Proto Navigation

> 🚀 Navigate seamlessly from `.proto` files to C# and Python service implementations

![Demo](images/demo.gif)

## ✨ Features

## 📦 Release Notes

- **v0.2.12** — Upgraded `protobufjs` to `7.6.6`, plus overrides for `cross-spawn` `7.1.1` (critical, Windows command injection), `glob` `14.0.6`, `minimatch` `11.0.8`, `rimraf` `6.1.4`, `terser` `5.51.3`. `npm audit` clean.
- **v0.2.11** — Upgraded `fast-uri` override to `4.2.3` (6 URI-parsing advisories), plus `brace-expansion` `2.1.7`, `serialize-javascript` `7.1.4`, `glob` `14.0.4`, `minimatch` `11.0.5`. All devDependency transitive fixes; `npm audit` clean.
- **v0.2.10** — Upgraded `js-yaml` override to `5.4.2` (from `4.3.1`, CVE-2026-84375, high — quadratic-CPU DoS via empty merge-key mappings). Dev-only transitive fix via `eslint`/`mocha`.
- **v0.2.9** — Upgraded `fast-uri` override to `4.x` latest (4 SSRF/host-confusion advisories) and added `browserslist` override `4.28.7+` (2 DoS advisories). All devDependency transitive fixes.
- **v0.2.8** — Upgraded `fast-uri` to `3.1.5` (host-confusion/SSRF bypass, CVE-2026-16221, CVE-2026-18446), `brace-expansion` to `2.1.4` (DoS), and `js-yaml` to `4.3.1` (DoS, CVE-2026-59870). All dev-tooling transitive dependencies.
- **v0.2.7** — Upgraded `protobufjs` to `7.6.5` (DoS via unbounded `Any` expansion during JSON conversion) and pinned `js-yaml` to `4.3.0` (dev-only DoS).
- **v0.2.6** — Upgraded `protobufjs` to `7.5.8` to remediate 7 Dependabot advisories (DoS, code injection, prototype pollution, overlong UTF-8).
- **v0.2.5** — Patched `fast-uri` path traversal vulnerability (GHSA-69h6-vmm5-x7h2) via transitive dependency override.
- **v0.2.4** — Patched critical RCE vulnerability in `protobufjs` (CVE-2026-41242, CVSS 9.4).
- **v0.2.3** — Added `homepage` link to the extension's landing page.
- **v0.2.2** — Patched moderate severity vulnerabilities in `serialize-javascript`, `picomatch`, and `brace-expansion`. No user-facing configuration changes.
- **v0.2.1** — Refreshed development and test dependencies to address upstream security advisories. No user-facing configuration changes.

### 🎯 Smart Navigation
- **Go to Definition** (`F12`) — Navigate to message definitions or service implementations
- **Go to Implementation** (`Cmd/Ctrl+F12`) — Jump to service methods or message definitions
- **Peek Definition** (`Alt/Option+F12`) — Preview implementations without leaving your file

For **Request/Response** message types, both `F12` and `Cmd/Ctrl+F12` navigate to the message definition within the proto file. For **service methods**, they navigate to the C# or Python implementation.

### 🔍 Intelligent Search
- **Automatic Discovery** — Finds `*Service.cs` and `*Service.py` files in your project
- **Multi-Language Support** — Works with both C# and Python implementations
- **Configurable Paths** — Customize where to search for implementation files
- **Manual Override** — Use `service_file` directives when needed

### 📊 Developer-Friendly
- **Detailed Logging** — Track navigation and search progress in the Output panel
- **Smart Caching** — Fast subsequent navigations with intelligent caching
- **Zero Configuration** — Works out of the box with standard project structures

---

## 🚀 Quick Start

### 1️⃣ Installation

Install the extension from the VS Code Marketplace. The extension includes built-in syntax highlighting for `.proto` files.

> 💡 **Migrating from v0.1.x?** Version 0.2.0+ includes independent syntax highlighting and no longer requires the `DrBlury.protobuf-vsc` extension.

### 2️⃣ Basic Usage

**Option A: Zero Configuration (Recommended)**

If your project follows this structure, it just works:
```
project/
├── Protos/
│   └── user.proto
└── Services/
    ├── UserService.cs
    └── PaymentService.py
```

**Option B: Custom Configuration**

Press `F1` and run:
```
ProtoNavigation: Set Implementation Root Directory
```

Choose your implementation folder (e.g., `src/services/`) and save to User or Workspace settings.

**Option C: Per-File Override**

Add a directive in your `.proto` file:
```proto
// service_file = "Services/UserService";
```

### 3️⃣ Start Navigating!

| Keyboard Shortcut | Action | What It Does |
|---|---|---|
| `F12` | Go to Definition | Jump to message definition in proto file, or service implementation in C#/Python |
| `Cmd/Ctrl+F12` | Go to Implementation | For Request/Response: jump to proto definition; for methods: jump to C#/Python implementation |
| `Alt/Option+F12` | Peek Definition | Quick preview in a popup window |

---

## ⚙️ Configuration

### Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `protoNavigation.implementationRootDirectory` | `Services/` | Root directory for implementation files (relative to proto parent directory) |

**Example values:**
- `Services/` → searches `../Services/` relative to proto file
- `src/services/` → searches `../src/services/` relative to proto file
- `backend/grpc/` → searches `../backend/grpc/` relative to proto file

### Commands

Access via `F1` or `Cmd/Ctrl+Shift+P`:

| Command | Description |
|---------|-------------|
| **ProtoNavigation: Set Proto Service File** | Insert a `service_file` directive template in current file |
| **ProtoNavigation: Set Implementation Root Directory** | Configure implementation search path (User or Workspace) |

---

## 🔧 How It Works

### Search Priority

The extension resolves implementations in this order:

1. **📌 Proto file directive** (highest priority)
   ```proto
   // service_file = "Services/BillService";
   ```

2. **⚙️ User/Workspace configuration**
   - Value from `protoNavigation.implementationRootDirectory`

3. **📁 Default fallback**
   - Searches `Services/` directory

### Language Support

| Language | File Pattern | Method Pattern |
|----------|--------------|----------------|
| **C#** | `*Service.cs` | `\b{MethodName}\s*\(` |
| **Python** | `*Service.py` | `\bdef\s+{MethodName}\s*\(` |

---

## 🐛 Troubleshooting

### Not finding implementations?

1. **Check logs**: Open Output panel (`Cmd/Ctrl+Shift+U`) → Select **"Proto Navigation"**
2. **Verify structure**: Ensure implementation files follow `*Service.{cs,py}` naming
3. **Configure path**: Use `ProtoNavigation: Set Implementation Root Directory` if using non-standard structure

### Slow navigation?

If your `.proto` imports external files (e.g., `google/protobuf/empty.proto`), navigation may be slower due to dependency resolution.

---

## 🏗️ Architecture

For developers interested in extending or understanding the codebase:

| Module | Purpose |
|--------|---------|
| `extension.ts` | Extension entry point and provider registration |
| `providers/definitionProvider.ts` | Definition and Implementation provider logic |
| `services/protoParser.ts` | Proto directive parsing and message type detection |
| `services/serviceFileResolver.ts` | Implementation file search and resolution |
| `cache/cacheManager.ts` | Document and path caching |

---

## 📝 License

See [LICENSE.md](LICENSE.md)

## 🔗 Links

- [Homepage](https://proto-navigation.brucewu.dev/)
- [GitHub Repository](https://github.com/YTingWu/proto-navigation)
- [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=BruceWu.proto-navigation)
- [Report Issues](https://github.com/YTingWu/proto-navigation/issues)
