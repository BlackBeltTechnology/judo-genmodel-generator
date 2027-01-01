# AGENTS.md — `runtimemodel/src/hu/blackbelt/judo/eclipse/emf/genmodel/generator/runtimemodel`

Composite mwe2 workflow component for the runtime-model generator.

| File | Purpose |
| --- | --- |
| `RuntimeModelGeneratorWorkflow.xtend` | `RuntimeModelGeneratorWorkflow` composite component with `javaGenPath`, `modelDir`, `slot`, `printXmlOnError`, `resolveModelName`, `resolveModelVersion` and `genModelNames` (`addGenModelName`). `preInvoke()` builds a `RuntimeModelGeneratorConfig` and adds a Reader and a GeneratorComponent. |
