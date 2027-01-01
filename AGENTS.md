# JUDO GenModel Generator - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-genmodel-generator
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21 (compiler targets Java 11 bytecode via Tycho)
**Build System:** Maven 3.9.4 with Tycho 4.0.13 (Eclipse PDE build) and Xtext/Xtend 2.39.0

1. Generates JUDO runtime helper classes for EMF GenModels — producing type-safe Java wrapper classes with fluent builder APIs, load/save operations, and validation support
2. Uses Xtend templates to transform EMF `.genmodel` definitions into `{ModelName}Model.java` runtime classes
3. Orchestrates code generation through an MWE2 (Modeling Workflow Engine) pipeline with Guice dependency injection
4. Distributed as an Eclipse plugin via a P2 Update Site for installation into Eclipse-based IDEs
5. Part of the JUDO NG platform by BlackBelt Technology

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-genmodel-generator/
├── runtimemodel/           # Core Eclipse plugin — all source code lives here
│   ├── src/                # Xtend/Java sources (Eclipse PDE layout, NOT src/main/java)
│   ├── META-INF/           # OSGi bundle manifest
│   └── xtend-gen/          # Generated Java from Xtend (build output)
├── feature/                # Eclipse Feature packaging
│   └── feature.xml         # Feature descriptor
├── site/                   # P2 Update Site
│   └── category.xml        # Update site category definition
├── .mvn/                   # Maven Wrapper config and JVM arguments
├── .github/                # CI/CD workflows and documentation
├── .vscode/                # VS Code Java settings
├── .zed/                   # Zed editor settings
└── openspec/               # OpenSpec configuration and specs
```

## Core Modules

### Generator Plugin

| Module | Type | Purpose |
|--------|------|---------|
| `runtimemodel/` | `eclipse-plugin` | Core OSGi bundle containing the code generation engine: MWE2 workflow, Guice DI module, Xtend code generation templates, and naming utilities |

### Distribution

| Module | Type | Purpose |
|--------|------|---------|
| `feature/` | `eclipse-feature` | Eclipse Feature that packages the runtimemodel plugin for installation |
| `site/` | `eclipse-repository` | P2 Update Site aggregating features into a deployable repository |

## Technology Stack

### Core Technologies
- **Xtend 2.39.0** — JVM language used for code generation templates (compiles to Java via xtend-maven-plugin)
- **Eclipse MWE2** — Modeling Workflow Engine that orchestrates the generation pipeline
- **Eclipse EMF** — Eclipse Modeling Framework; the generator reads `.genmodel` files and produces model wrappers
- **Google Guice** — Dependency injection for binding generator components (`IGenerator2` interface)
- **Eclipse Xtext 2.39.0** — Language engineering framework providing the `IGenerator2` contract and file system access
- **Tycho 4.0.13** — Maven plugin for building Eclipse/OSGi bundles, features, and update sites

### Build & Quality
- **Maven 3.9.4** (via `./mvnw` wrapper with JVM config in `.mvn/jvm.config`)
- **Maven Surefire 3.5.1** — test execution
- **JaCoCo 0.8.16** — code coverage reporting
- **SonarQube** (sonar-maven-plugin 3.9.1.2184) — static analysis
- **Flatten Maven Plugin** — resolves CI-friendly `${revision}` version placeholders
- **Lombok 1.18.48** — boilerplate reduction annotations

## Build Commands

> Always use `./mvnw` (Maven Wrapper) — it pins the correct Maven version and JVM arguments.

```bash
# Full clean build (all modules)
./mvnw clean install

# Run tests only
./mvnw clean test

# Build without submodules (parent POM only)
./mvnw clean install -DskipModules=true

# Generate code coverage report
./mvnw clean test jacoco:report
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Active by default — includes runtimemodel, feature, site. Deactivate with `-DskipModules=true` |
| `sign-artifacts` | GPG-signs artifacts for release distribution |
| `release-dummy` | Deploys to local `/tmp/` for testing the release process |
| `release-judong` | Deploys to JudoNG Nexus snapshot repository |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH |
| `generate-github-asciidoc-diagrams` | Generates PNG diagrams from AsciiDoc documentation |
| `update-source-code-license` | Updates EPL-2.0 license headers across all source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Parent POM — defines all dependency versions, plugin configurations, profiles, and module list |
| `.mvn/jvm.config` | JVM arguments for Maven: heap size (1024m–2048m), module opens, P2 mirror disable |
| `.mvn/extensions.xml` | Maven wagon extensions for file and WebDAV transport |
| `runtimemodel/META-INF/MANIFEST.MF` | OSGi bundle manifest — declares dependencies, exported packages, execution environment |
| `runtimemodel/build.properties` | Eclipse PDE build properties — source folders, output, binary includes |
| `runtimemodel/plugin.properties` | Eclipse plugin display metadata |
| `feature/feature.xml` | Eclipse Feature descriptor — lists included plugins |
| `site/category.xml` | P2 Update Site category — organizes features for the update site |
| `logback-test.xml` | Test logging configuration (used by Surefire via system property) |

## Source Code Layout

The `runtimemodel/` module uses Eclipse PDE conventions (source in `src/`, not `src/main/java/`):

```
runtimemodel/src/hu/blackbelt/judo/eclipse/emf/genmodel/generator/runtimemodel/
├── RuntimeModelGeneratorWorkflow.xtend  — MWE2 workflow component (orchestrates the pipeline)
├── engine/
│   ├── RuntimeModelGeneratorModule.java        — Guice module (binds IGenerator2)
│   ├── RuntimeModelGeneratorStandaloneSetup.java — Standalone injector setup
│   ├── RuntimeModelGeneratorConfig.xtend       — Configuration (modelDir, genModelNames, etc.)
│   └── GeneratorWorkflow.mwe2                  — MWE2 workflow definition
└── templates/
    ├── RuntimeModelGenerator.xtend  — IGenerator2 impl (entry point for generation)
    ├── RuntimeModel.xtend           — Main template (generates {ModelName}Model.java)
    └── Naming.xtend                 — Naming/package path utility extensions
```

## Development Environment

**Required:**
- Java 21 JDK ([Azul Zulu](https://www.azul.com/downloads/?version=java-21-lts&package=jdk) recommended)
- Maven 3.9.4+ (provided via `./mvnw`)

**Target Platform:**
- The Tycho build resolves Eclipse platform dependencies from P2 repositories
- Target environments: Linux (x86_64, aarch64), Windows (x86_64), macOS (x86_64, aarch64)

## Git Workflow

- **Main Branch:** `develop`
- **Release Branch:** `master`
- **Versioning:** `1.1.2-SNAPSHOT` (CI-friendly via `${revision}` property)
- **Branch naming:** `feature/JNG-XXX_description`, `bugfix/JNG-XXX_description`, `hotfix/JNG-XXX_description`
- **Commit rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **PR model:** GitHub forking model — fork the repo and submit PRs
- **CI/CD:** GitHub Actions with automated build, merge, and release workflows (see [CIFLOW.md](.github/CIFLOW.md))

## Important Notes

1. Source files use **Xtend** (`.xtend`), not plain Java — Xtend compiles to Java in the `xtend-gen/` directory during the build via the `xtend-maven-plugin`
2. The project uses **Eclipse PDE layout** (`src/` instead of `src/main/java/`) — this is required by Tycho and the OSGi bundle structure
3. The core generator framework classes (`AbstractGenModelGeneratorModule`, `AbstractGenModelGeneratorStandaloneSetup`, `GeneratorConfig`) come from the **`hu.blackbelt.eclipse.emf.genmodel.generator.core`** bundle — this is an external dependency resolved from the P2 repository
4. The `RuntimeModel.xtend` template is the heart of the project — it generates complete Java classes with builders, loaders, savers, validators, and exception classes for each GenModel
5. Generated output goes to `{javaGenPath}/{packagePath}/runtime/{ModelName}Model.java` — the `runtime` sub-package is hardcoded in the template
6. Configuration is injected via Guice: `RuntimeModelGeneratorConfig` holds `resolveModelName`, `resolveModelVersion`, and `genModelNames` which control which GenModels are processed and how the generated code behaves
7. The `bin/` directory contains Eclipse PDE build output and is gitignored — always look at `src/` for the authoritative source code

## Related Documentation

- [README.md](README.md) — Project overview and architecture diagrams
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup and submission guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD pipeline and GitFlow branching strategy

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
