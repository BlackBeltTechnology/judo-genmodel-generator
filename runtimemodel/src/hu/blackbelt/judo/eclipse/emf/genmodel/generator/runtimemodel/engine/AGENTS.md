# AGENTS.md — `runtimemodel/src/hu/blackbelt/judo/eclipse/emf/genmodel/generator/runtimemodel/engine`

Runtime-model generator wiring: mwe2 workflow, config bean, Guice module and standalone setup.

| File | Purpose |
| --- | --- |
| `GeneratorWorkflow.mwe2` | mwe2 workflow: setup bean with `config.javaGenPath` and `doInit = true`; Reader on `modelDir` (no default); `DirectoryCleaner` on `javaGenPath`; GeneratorComponent writes `javaGenPath` and the `gen-once` outlet to `javaPath` (default `src`). The module name `hu.blackbelt.emfhelpergenerator.Generator` does not match the file path. |
| `RuntimeModelGeneratorConfig.xtend` | `RuntimeModelGeneratorConfig` extends `GeneratorConfig` with `resolveModelName` and `resolveModelVersion` (both `""`) and `genModelNames` (empty list). |
| `RuntimeModelGeneratorModule.java` | Guice module: `bindIGenerator2()` returns `RuntimeModelGenerator`. No other binding is added. |
| `RuntimeModelGeneratorStandaloneSetup.java` | `setConfig(RuntimeModelGeneratorConfig)` stores the config. The inherited `setConfig(GeneratorConfig)` fills a field that `getDynamicModule()` never binds. `getGenModelModule()` returns a new `RuntimeModelGeneratorModule` (the auto-generated TODO comment is a leftover). |
