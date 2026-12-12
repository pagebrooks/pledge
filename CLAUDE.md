# Pledge

Design by Contract for C#: `Pledge.Requires/Ensures/Old/Result` calls at the top of a method body are lifted
by a Roslyn incremental generator into interceptor wrappers. `README.md` has usage and the package table;
`DESIGN.md` the semantics, generated-code shape, modes and rule table; `RELEASING.md` the release pipeline;
`docs/rules/` one page per diagnostic; `website/docs/` the site pages (`performance.md`: benchmark results).
Out of date: `DESIGN.md` also describes work not in `src/` yet (invariants, decorators, PLEDGE010+; trust its
"Ships in" columns), and the sample message in `README.md`, `src/Pledge/README.md` and `website/docs/intro.md`
ends `(at file:line)` where the runtime prints `(called from file:line)` (`src/Pledge/PledgeViolation.cs`).

## Rules

- **Warnings are errors, style included** (`TreatWarningsAsErrors`, `EnforceCodeStyleInBuild` and
  `AnalysisLevel` in `Directory.Build.props`), so `.editorconfig` rules marked `:warning` fail the build. CI
  builds on Linux and Windows and runs `dotnet format --verify-no-changes`; line endings are LF.
- **Public API is tracked.** Each packable project under `src/` has a `PublicAPI.Unshipped.txt`; a public
  member added or removed without editing it fails the build (RS0016/RS0017). The README has the
  `dotnet format analyzers` command that fills it in. XML docs are not required and the public surface has none.
- **A new diagnostic touches four places**: `DiagnosticIds.cs` and `Diagnostics.cs` in `src/Pledge.Roslyn/`,
  `src/Pledge.Roslyn/AnalyzerReleases.Unshipped.md`, and a page in `docs/rules/` plus its row in
  `docs/rules/README.md`, which the diagnostic's help link points at.
- **Namespaces are rooted at `PledgeContracts`, never `Pledge`**: a `Pledge` namespace makes `Pledge.Requires`
  fail with CS0234. `RootNamespace` is derived centrally; `tests/Pledge.Tests/NamespaceTests.cs` guards it.
- **Package versions live only in `Directory.Packages.props`.** `Microsoft.CodeAnalysis.CSharp*` stays at
  5.0.0, the compiler of the oldest supported SDK. `TUnit` and `TUnit.Core` move together: a split bump failed
  at test time. The SDK pin is in both `global.json` and `mise.toml`; `tools/check-sdk-pin.py` fails on drift.
- **Assemblies are strong-named** with the checked-in `Pledge.snk`; `Directory.Build.props` adds the public
  key to every `InternalsVisibleTo` item, so write those as plain `<InternalsVisibleTo Include="..." />`.
- **Commits are Conventional Commits** (`commit-msg` hook in `.pre-commit-config.yaml`). Workflow actions are
  pinned to SHAs; do not replace one with a floating tag.
- **Releases are tag-driven**: MinVer reads the version from git tags. Manual steps: for a stable release move
  each `PublicAPI.Unshipped.txt` into `PublicAPI.Shipped.txt`, then tag `vX.Y.Z` and push the tag.
  `.github/workflows/release.yml` does the rest, through NuGet.org and the site; run by hand it is a dry run.

## Build and test

Run from the repository root with the SDK pinned in `global.json`. Output goes to `artifacts/`.

```sh
dotnet build                               # Debug; CI adds --configuration Release
dotnet test                                # whole solution, under a minute; CI adds --solution Pledge.slnx
dotnet format --verify-no-changes          # the CI check; drop the flag to fix
dotnet run --project samples/BankAccount   # prints a balance and one precondition violation
dotnet run -c Release --project benchmarks/Pledge.Benchmarks -- --list flat   # list; --filter '*' runs them
```

- Tests run on Microsoft.Testing.Platform, so VSTest's `--filter` does not apply. One xUnit test:
  `dotnet test --project tests/Pledge.Roslyn.Tests --filter-method "*Name*"` (or `--filter-class "*Tests"`).
  The TUnit project takes `--treenode-filter "/*/*/TUnitAdapterTests/*"` instead.
- Generator output: `dotnet build samples/BankAccount -p:EmitCompilerGeneratedFiles=true` writes it under
  `artifacts/obj/BankAccount/debug/generated/`. In tests, `GeneratorHarness.Run(source)` returns `Wrappers`,
  `Probes` and `Metadata` as text and can compile and invoke the result. There are no snapshot files.
- Not run here: a full benchmark run, and the site build (`npm ci && npm run build` in `website/`, Node 24).

## Layout

- `src/Pledge` (net10.0, AOT-compatible) is the runtime. Its contract methods are `[Conditional]` on a symbol
  no build defines, so the calls in user code always compile away; checks exist only in generated code.
- `src/Pledge.Roslyn` (netstandard2.0; records compile only through its `Polyfills.cs`) holds the generator
  and the analyzers, which share `Generator/ContractParser.cs`. `PledgeGenerator.cs` is the pipeline: methods
  and call sites become value-equal models (`Generator/Models.cs`), then the emitters write one wrapper and one
  probe per method and one file of assembly attributes. PLEDGE005, PLEDGE009 and the no-call-sites PLEDGE006
  come from the generator, the rest from `Analyzers/`.
- `src/Pledge.Roslyn.CodeFixes` (netstandard2.0) is separate because it needs Workspaces; it takes
  `DiagnosticIds.cs` and `Generator/ContractSyntax.cs` from `src/Pledge.Roslyn` as linked source.
- Both Roslyn assemblies ship inside the `Pledge` package, with `src/Pledge/build/Pledge.targets` packed as
  `buildTransitive/`. The targets pick the mode (`Enforce` in Debug, `Ignore` in Release), hand it to the
  generator as `build_property.*` and append `PledgeContracts.Generated` to `InterceptorsNamespaces`. `Ignore`
  emits no wrappers or probes, only the metadata attributes (`PledgeMetadata=false` turns those off).
- `src/Pledge.Attributes` (netstandard2.0) and `src/Pledge.Testing` with its `.Xunit` and `.TUnit` adapters
  (net10.0) are separate packages. `website/` is the Docusaurus site; it also renders `docs/rules/`.
- `tests/Pledge.Roslyn.Tests` runs everything over in-memory snippets; `tests/Pledge.Build.Tests` builds
  throwaway projects with the real SDK in the temp directory. A project here that uses contracts imports the
  props and targets by hand and takes the generator as an analyzer; copy `samples/BankAccount/BankAccount.csproj`.

## Traps

- **Pipeline models must compare by value**: `EquatableArray<T>` and `SourceSite`, never `ImmutableArray`,
  `Location`, symbols or syntax nodes. Tests assert that the `Methods`, `Wrappers` and `Probes` steps stay
  cached after an unrelated edit; one combined wrapper output used to re-emit every file on each keystroke.
- **Release defaults to `Ignore`, and CI tests in Release.** A project whose tests need checks or probes sets
  `<PledgeMode>Enforce</PledgeMode>` itself, as every contracted test project here does.
- **`Ignore` must stay byte-identical to a build without Pledge** (`IgnoreModeIlTests.cs` in the build tests):
  anything new the generator emits has to be gated on the modes, `PledgeMetadata` or `PledgeRegistry`.
- **Consumer MSBuild properties go in `Pledge.targets`, not `Pledge.props`**: a project's own
  `InterceptorsNamespaces` overwrote the props value and caused PLEDGE005, as did packing under `build/`.
- **Code-fix tests give their workspace an LF `.editorconfig`** (`AnalyzerHarness.cs`): without it the
  formatter wrote CRLF and the Windows CI job failed.
- **The compiler server caches analyzers by path**, so `BuildHarness.cs` copies the Pledge assemblies into
  each fixture; `PackageConsumerTests.cs` packs with `--no-build`, so the solution must be built first.
