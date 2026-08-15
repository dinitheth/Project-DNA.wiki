# Project DNA

**The Living Intelligence Layer for Software**

Project DNA is a Visual Studio Code extension that analyzes a software repository and creates a persistent, navigable model of its architecture, dependencies, knowledge, health, risks, critical components, and evolution.

---

## Current Status

| Area | Status |
|---|---|
| Core analysis engine | Complete |
| VS Code extension | Complete |
| Architecture view | Complete |
| Knowledge Graph view | Complete |
| Sidebar navigation and state restoration | Complete |
| SQLite persistence | Complete |
| Native runtime packaging | Complete |
| Deterministic VSIX packaging | Complete |
| Installed VS Code Server validation | Complete |
| Marketplace platform packages | Complete |
| VS Code 1.133 compatibility expansion | Under validation |
| Phase 4 navigation feedback | Deferred and optional |

---

## Stable Release

The published `1.0.0` release currently declares:

```text
engines.vscode = 1.132.x
```

The release provides platform-specific packages for:

- Windows x64
- Linux x64
- macOS Intel x64
- macOS ARM64

The published release remains unchanged while broader VS Code compatibility is validated separately.

---

## Compatibility Candidate

An unreleased compatibility candidate is testing:

```text
Manifest minimum: >=1.132.0
Validated compatibility ceiling: <1.133.1
```

### Proven Compatibility

| Platform | VS Code 1.132.0 | VS Code 1.132.1 | VS Code 1.133.0 |
|---|---:|---:|---:|
| Linux x64 Desktop | Passed | Passed | Passed |
| Linux x64 Remote Server | Passed | Passed | Passed |
| macOS Intel x64 | Passed | Passed | Passed |
| macOS ARM64 | Passed | Passed | Passed |
| Windows x64 | Validation pending | Validation pending | Validation pending |

The Windows cells currently stop before VS Code runtime validation because the test validator does not complete its `Code.exe --version` check. These are test-harness results, not demonstrated compatibility failures.

VS Code `1.133.0` must not be considered supported by a published Project DNA release until the complete compatibility matrix passes and a new release is approved.

---

## What Project DNA Can Do

Project DNA can:

- Scan and analyze a software repository
- Detect source languages and frameworks
- Build AST-derived software intelligence
- Model dependencies and architectural relationships
- Identify architectural domains and capabilities
- Calculate repository health
- Surface risks and critical components
- Build a repository knowledge graph
- Track project evolution using persistent snapshots
- Compare historical analysis results
- Navigate from intelligence views to repository files and directories
- Store analysis results in SQLite
- Restore sidebar navigation and view state
- Run inside desktop and remote VS Code Extension Hosts

---

## Main Views

### Architecture

The Architecture view exposes the analyzed structure of the repository, including:

- Architectural domains
- Capabilities
- Components
- Dependencies
- Health information
- Risks
- Critical components

### Knowledge Graph

The Knowledge Graph view presents relationships between repository entities, concepts, files, components, and architectural knowledge.

### Dependencies

Dependency intelligence shows how analyzed components depend on each other and helps identify highly connected or critical areas.

### Health and Risks

Project DNA computes repository health and surfaces risks derived from the analyzed software structure.

### Critical Components

Critical components identify areas of the repository with significant architectural, dependency, or operational importance.

### Evolution

Evolution data records persistent analysis snapshots so repository changes can be inspected and compared over time.

---

## How It Works

Project DNA uses a staged analysis pipeline:

1. Scan the active repository.
2. Detect supported files, languages, and frameworks.
3. Parse source files using Tree-sitter.
4. Build dependency and architecture models.
5. Generate knowledge and DNA graphs.
6. Calculate health, risks, and critical components.
7. Store the completed analysis in SQLite.
8. Publish the resulting intelligence to the VS Code sidebar.
9. Record an evolution snapshot for future comparison.

The analysis engine, persistence layer, extension host, and webview communicate through typed public contracts and runtime-validated messages.

---

## Native Runtime Support

Project DNA packages native `better-sqlite3` bindings for its validated runtimes.

| Target | Runtime | ABI |
|---|---|---:|
| Windows x64 | Electron | 146 |
| Linux x64 | Electron | 146 |
| Linux x64 Remote Extension Host | Node | 137 |
| macOS Intel x64 | Electron | 146 |
| macOS ARM64 | Electron | 146 |

The extension uses an exact native-binding resolver and rejects unsupported runtime combinations.

No generic native fallback is included.

---

## Packaging and Integrity

Project DNA uses a deterministic packaging process.

Every canonical VSIX is validated for:

- Exact positive file allowlist
- Correct target platform metadata
- Required native bindings
- Deterministic ZIP ordering
- Stable timestamps through `SOURCE_DATE_EPOCH`
- SHA-256 integrity
- Byte-identical repeated builds
- Successful extraction and package validation
- Included `LICENSE.txt`
- Included `THIRD_PARTY_NOTICES.txt`
- Absence of unexpected files

Four target-specific Marketplace packages are generated:

- `win32-x64`
- `linux-x64`
- `darwin-x64`
- `darwin-arm64`

---

## Real Installed-Host Validation

Project DNA is tested as an installed VSIX rather than through an extension development path.

The acceptance validation proves:

- The canonical VSIX is installed into an isolated extension directory.
- The real VS Code Extension Host discovers the extension.
- Project DNA activates.
- The packaged native binding is loaded.
- SQLite initializes.
- The real `project-dna.analyzeRepository` command executes.
- Analysis completes.
- Results are persisted.
- A valid SQLite database is created.
- The test driver produces machine-readable acceptance evidence.
- Timeout and process cleanup behavior is enforced.

The Linux remote acceptance test uses the official VS Code Server and proves loading of the packaged Node ABI 137 binding without an Electron runtime.

---

## Documentation

- [Installation](Installation)
- [User Guide](User-Guide)
- [Architecture](Architecture)
- [Analysis Pipeline](Analysis-Pipeline)
- [Native Runtime Matrix](Native-Runtime-Matrix)
- [Compatibility Status](Compatibility-Status)
- [Release and Packaging](Release-and-Packaging)
- [Developer Guide](Developer-Guide)
- [Testing and CI](Testing-and-CI)
- [Troubleshooting](Troubleshooting)
- [Security and Support](Security-and-Support)
- [Roadmap](Roadmap)

---

## Technology

Project DNA is built with:

- TypeScript
- Visual Studio Code Extension APIs
- React
- Tree-sitter
- SQLite
- `better-sqlite3`
- Vite
- esbuild
- pnpm workspaces
- Vitest
- Playwright
- GitHub Actions

---

## Repository Structure

```text
Project-DNA/
├── apps/
│   └── vscode-extension/
├── packages/
│   ├── architecture-engine/
│   ├── ast-engine/
│   ├── dependency-engine/
│   ├── dna-core/
│   ├── dna-engine/
│   ├── evolution-engine/
│   ├── knowledge-engine/
│   ├── repository-scanner/
│   ├── shared/
│   ├── software-intelligence-engine/
│   ├── storage/
│   └── ui-components/
├── scripts/
└── .github/
    └── workflows/
```

The repository uses package boundaries to separate scanning, parsing, architectural analysis, knowledge generation, intelligence calculation, persistence, reusable UI, and VS Code integration.

---

## Development Principles

Project DNA maintains:

- Deterministic analysis output
- Strict runtime validation
- Typed cross-boundary protocols
- Runtime message validation
- Isolated installed-extension testing
- Exact native-binding allowlists
- SHA-256 integrity verification
- Deterministic and byte-identical VSIX packaging
- Platform-specific Marketplace artifacts
- Accessibility and keyboard coverage
- Focused Conventional Commit history
- Evidence-based compatibility claims

Compatibility is not claimed solely from a manifest range. Supported versions must be proven through the compatibility matrix.

---

## Release Policy

The published `1.0.0` release remains immutable.

Compatibility expansion is developed and validated as a separate unreleased candidate. A future compatibility release will only be prepared after every required platform and runtime cell produces valid evidence.

Future changes must preserve:

- Native ABI contracts
- Native-binding layout
- SQLite behavior
- Deterministic packaging
- Integrity validation
- Installed-host acceptance testing
- Focused Git history

---

## Contributing

Contributions should follow the repository's existing architecture, package boundaries, tests, and Conventional Commit history.

Before submitting a change:

1. Use the supported Node and pnpm versions.
2. Install dependencies from the frozen lockfile.
3. Run focused tests for the changed behavior.
4. Run TypeScript validation.
5. Run ESLint with zero warnings.
6. Run Prettier validation.
7. Run the relevant integration tests.
8. Run `git diff --check`.
9. Keep the commit focused and reviewable.

See the [Contributing Guide](https://github.com/dinitheth/Project-DNA/blob/main/CONTRIBUTING.md) for repository-specific instructions.

---

## Project Links

- [Source Repository](https://github.com/dinitheth/Project-DNA)
- [Issues](https://github.com/dinitheth/Project-DNA/issues)
- [GitHub Actions](https://github.com/dinitheth/Project-DNA/actions)
- [Releases](https://github.com/dinitheth/Project-DNA/releases)
- [Contributing Guide](https://github.com/dinitheth/Project-DNA/blob/main/CONTRIBUTING.md)
- [MIT License](https://github.com/dinitheth/Project-DNA/blob/main/LICENSE)

---

## License

Project DNA is distributed under the MIT License.

The platform-specific VSIX packages include:

- `extension/LICENSE.txt`
- `extension/THIRD_PARTY_NOTICES.txt`

These files provide the Project DNA license and the notices required for distributed third-party software.
