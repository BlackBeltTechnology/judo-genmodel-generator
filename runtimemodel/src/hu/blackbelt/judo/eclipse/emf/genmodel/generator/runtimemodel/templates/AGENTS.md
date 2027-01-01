# AGENTS.md — `runtimemodel/src/hu/blackbelt/judo/eclipse/emf/genmodel/generator/runtimemodel/templates`

Xtend templates that emit the runtime model Java class for each GenModel.

| File | Purpose |
| --- | --- |
| `Naming.xtend` | Xtend extension with `packageName`, `packageFqName`, `packagePath`, `capitalize`, `decapitalize` and `moduleEmfName`. `packageName` uses only the first `genPackages` entry. |
| `RuntimeModel.xtend` | `doGenerate` writes `<package>/runtime/<Model>Model.java` for each GenModel whose name is in `genModelNames` (all, if the list is empty). `resolveModelName` and `resolveModelVersion` are inserted as raw Java, so a literal must be passed as a quoted expression. The generated `load` catches the validation exception and throws `IllegalStateException`. |
| `RuntimeModelGenerator.xtend` | `RuntimeModelGenerator` implements `IGenerator2`. `doGenerate` delegates to `RuntimeModel`; `beforeGenerate` and `afterGenerate` are empty. |
