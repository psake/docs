---
title: "Migrating from v4 to v5"
description: "Upgrade a psake v4 build script to v5: breaking changes, the new declarative syntax, task caching, and structured output."
---

# Migrating from psake v4 to v5

Most v4 build scripts work in v5 without changes — `Task`, `Properties`, `-depends`, `exec`, `Assert`, `Include`, and the rest of the v4 syntax are all still supported. This guide covers the handful of breaking changes, plus the new v5 features worth adopting.

## Quick Start

The breaking changes:

1. **`default.ps1` is no longer auto-detected** — rename your build file to `psakefile.ps1`, or pass it explicitly with [`-BuildFile`](/docs/commands/Invoke-Psake). See the [Configuration Reference](/docs/reference/configuration-reference#-buildfile) for the full search behavior.
2. **`psake.ps1` / `psake.cmd` are removed** — use `Import-Module psake; Invoke-psake` instead of the standalone runner scripts.
3. **.NET Framework below 4.0 is no longer supported** — update any `-Framework` calls or `psake-config.ps1` settings that target `1.0`, `1.1`, `2.0`, `3.0`, or `3.5`.
4. **The `$framework` global variable is removed** — use the [`Framework`](/docs/commands/Framework) function, or set it in `psake-config.ps1`.
5. **`OutputHandler`, `OutputHandlers`, and `ColoredOutput` configuration properties are removed** — see [Output Handlers Removed](#output-handlers-removed) below for the replacement.
6. **Minimum PowerShell version is now 5.1** (was 3.0).

If your build script only uses v4 syntax and none of the above, you can upgrade in place with no script changes beyond the build file rename.

## New Declarative Syntax

[`Task`](/docs/commands/Task) now accepts a hashtable definition as an alternative to named parameters:

```powershell
# Before (v4)
Task Build -Depends Clean -Action {
    dotnet build -c $Configuration
}
```

```powershell
# After (v5 — both syntaxes work)
Task 'Build' @{
    DependsOn = 'Clean'
    Action    = { dotnet build -c $Configuration }
}

# Old style still works
Task Build -Depends Clean -Action {
    dotnet build -c $Configuration
}
```

[`Properties`](/docs/commands/Properties) accepts the same hashtable alternative to its scriptblock form:

```powershell
# New style
Properties @{
    Configuration = 'Release'
    OutputDir     = './artifacts'
}

# Old style still works
Properties {
    $Configuration = 'Release'
    $OutputDir     = './artifacts'
}
```

A typo'd key in either hashtable throws a validation error at compile time, rather than silently being ignored.

## Task Caching with Inputs/Outputs

```powershell
Task 'Build' @{
    DependsOn = 'Clean'
    Inputs    = 'src/**/*.cs', 'src/**/*.csproj'
    Outputs   = 'bin/**/*.dll'
    Action    = { dotnet build -c $Configuration }
}
```

When the task runs, psake computes a SHA256 hash of all input files plus the `Action` scriptblock text. On subsequent runs, if the hash matches and the output files exist, the task is skipped and reported as cached.

`Inputs` and `Outputs` also accept scriptblocks for dynamic file resolution:

```powershell
Task 'Build' @{
    DependsOn = 'Clean'
    Inputs    = { Get-ChildItem src -Recurse -Include *.cs | Where-Object { $_.Name -notmatch '\.generated\.' } }
    Outputs   = { Get-ChildItem bin -Recurse -Include *.dll -ErrorAction SilentlyContinue }
    Action    = { dotnet build -c $Configuration }
}
```

This is useful when the file list depends on configuration, environment, or filtering logic that glob patterns can't express.

Use [`Clear-PsakeCache`](/docs/commands/Clear-PsakeCache) to force a full rebuild, or `Invoke-psake -NoCache` to bypass the cache for a single run.

## Structured Output

[`Invoke-Psake`](/docs/commands/Invoke-Psake) now returns a `PsakeBuildResult`:

```powershell
$result = Invoke-psake -BuildFile ./psakefile.ps1 -Quiet
$result.Success          # $true / $false
$result.Duration         # TimeSpan
$result.Tasks            # PsakeTaskResult[] with Name, Status, Duration, Cached
$result.ErrorMessage     # Error details if failed
```

For CI, use JSON or CI-native annotation output:

```powershell
Invoke-psake -OutputFormat JSON
Invoke-psake -OutputFormat GitHubActions
```

`$psake.build_success` is still set after each build, so existing scripts like `Invoke-psake; if (!$psake.build_success) { exit 1 }` keep working unchanged.

## Version Declaration

Pin a build script to a required psake major version with [`Version`](/docs/commands/Version):

```powershell
Version 5

Task 'default' -depends 'Build'
Task 'Build' { dotnet build }
```

The compile phase validates the running psake version against this declaration and fails fast if they don't match, instead of failing partway through a build with an unrelated error.

## Testing Your Build Scripts

Two new functions let you validate a build script without running the whole build:

```powershell
# Inspect the compiled build plan
$plan = Get-PsakeBuildPlan -BuildFile './psakefile.ps1'
$plan.ExecutionOrder    # ['clean', 'build', 'test', 'default']
$plan.TaskMap['build'].DependsOn  # ['Clean']
$plan.IsValid           # $true
$plan.ValidationErrors  # @()

# Run a single task in isolation
$result = Test-PsakeTask -BuildFile './psakefile.ps1' -TaskName 'Build' -Variables @{
    Configuration = 'Debug'
}
$result.Status    # 'Executed'
$result.Duration  # TimeSpan
```

See [Testing Build Scripts](/docs/best-practices/testing-build-scripts) for a fuller walkthrough.

## Output Handlers Removed

The `OutputHandler`, `OutputHandlers`, and `ColoredOutput` configuration properties have been removed. If you customized output via `psake-config.ps1`, those overrides no longer apply.

What replaces them:

- Console output respects `$env:NO_COLOR` — set it to disable colored output.
- Use `-OutputFormat GitHubActions` for CI workflow annotations (`::error::`, `::warning::`, `::debug::`).
- Use `-OutputFormat JSON` for machine-readable output.
- Use `-Quiet` to suppress all console output while still getting a `PsakeBuildResult` back.

## See Also

- [Configuration Reference](/docs/reference/configuration-reference) — full parameter and property reference
- [Cheat Sheet](/docs/reference/cheat-sheet) — quick patterns for common tasks
- [Glossary](/docs/reference/glossary) — definitions for `PsakeBuildResult`, task caching, build plans, and other v5 terms
- [Invoke-Psake command reference](/docs/commands/Invoke-Psake)
