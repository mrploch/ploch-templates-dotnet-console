# Agent instructions

Instructions for AI coding agents working in this repository. Human contributors: see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Repository

- .NET command-line application, `Ploch.TemplateConsole`, targeting the SDK pinned in `global.json`.
- `src/UI.ConsoleApp` is the executable (Spectre.Console.Cli with Microsoft.Extensions.DependencyInjection);
  `tests/` holds its tests (xUnit v3, FluentAssertions, AutoFixture, Spectre.Console.Testing).
- Package versions are pinned centrally in `Directory.Packages.props`; never put a version in a `.csproj`.
- Shared MSBuild settings live in `Directory.Build.props`. Versions come from `version.json` (Nerdbank.GitVersioning).

## Commands

```bash
dotnet tool restore
dotnet build Ploch.TemplateConsole.slnx -c Release
dotnet test --solution Ploch.TemplateConsole.slnx -c Release
dotnet run --project src/UI.ConsoleApp -- --help
```

## Rules

- Register new commands in `ConsoleApplication.Create`; inject `IAnsiConsole` instead of using the static
  `AnsiConsole`, so commands stay testable against `TestConsole`.
- Release builds treat warnings as errors. Fix analyser warnings; do not suppress them without a written reason.
- Test methods are named `<Member>_should_<expected_behaviour>`; test classes `<TypeUnderTest>Tests`.
- New and changed code needs tests: CI requires 80% coverage of changed lines, and SonarCloud gates new code.
- Commits follow Conventional Commits. Add a `change-log/` entry for every user-visible change.
- Never commit credentials. Secrets reach CI only through GitHub secrets; see `README.md`.

<!-- ploch-dotnet:begin (managed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1; edits inside this block are overwritten) -->
## .NET standards (ploch-dotnet)

Before creating or changing a file that matches a rule's globs, read that rule in full and follow it.

| Rule | Applies to | Covers |
|---|---|---|
| [code-quality](.agents/rules/code-quality.md) | `**/*.cs` | Code quality: minimal readable code, error handling, logging format, no PII, IDE0058 discard policy |
| [naming](.agents/rules/naming.md) | `**/*.cs` | C# identifier naming: casing, Async suffix, verbs, booleans, acronyms, no abbreviations |
| [project-naming](.agents/rules/project-naming.md) | `**/*.csproj`, `**/*.slnx`, `**/*.sln`, `**/Directory.Build.props` | Project, assembly, namespace and package naming (Ploch.<Domain>, .Model suffix) |
| [project-structure](.agents/rules/project-structure.md) | `**/*.csproj`, `**/*.slnx`, `**/*.sln`, `**/Directory.*.props`, `**/Directory.*.targets`, `**/src/**/README.md`, `**/src/**/CLAUDE.md`, `**/tests/**/README.md`, `**/tests/**/CLAUDE.md` | Repository layout: src/tests/samples, Directory.Build/Packages.props hierarchy, Data vs Data.Provider projects |
| [documentation](.agents/rules/documentation.md) | `**/*.cs`, `**/*.md` | XML documentation on every public API, British English, README and docs upkeep |
| [dependencies](.agents/rules/dependencies.md) | `**/Directory.Packages.props`, `**/*.csproj`, `**/global.json` | Dependency management: centrally pinned versions, no floating versions, upgrade process |
| [writing-dotnet-tests](.agents/rules/writing-dotnet-tests.md) | `**/*Tests/**/*.cs`, `**/*Tests.cs` | Tests: xUnit v3, FluentAssertions, AutoFixture, AAA, Member_should_behaviour_when_condition snake-case naming |
<!-- ploch-dotnet:end -->
