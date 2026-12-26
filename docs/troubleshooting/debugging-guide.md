---
title: "Debugging Guide"
description: "Complete guide to debugging psake builds using PowerShell debugger, verbose output, logging strategies, and task execution analysis"
---

# Debugging Guide

This comprehensive guide covers debugging techniques for psake build scripts, from basic output inspection to advanced PowerShell debugging.

## Quick Debugging Checklist

When your build fails or behaves unexpectedly:

1. **Enable verbose output:** `Invoke-psake -Verbose`
2. **Check task execution order:** `Invoke-psake -docs -detaileddocs`
3. **Verify properties:** Add `Write-Host` statements in your Properties block
4. **Test individual tasks:** Run tasks one at a time
5. **Check external command output:** Use `exec` with verbose flag
6. **Use the PowerShell debugger:** Set breakpoints for complex issues

## Verbose Output

### Basic Verbose Mode

The simplest debugging approach is enabling verbose output:

```powershell
# Enable verbose output
Invoke-psake -buildFile .\psakefile.ps1 -Verbose

# Combine with specific task
Invoke-psake -taskList Build -Verbose

# Also enable debug output
Invoke-psake -Verbose -Debug
```

This shows:
- Task execution order
- Dependency resolution
- Property values
- Detailed execution flow

### Adding Custom Verbose Messages

```powershell
Properties {
    $Configuration = 'Release'
    $BuildDir = Join-Path $PSScriptRoot 'build'

    Write-Verbose "Properties initialized:"
    Write-Verbose "  Configuration: $Configuration"
    Write-Verbose "  BuildDir: $BuildDir"
}

Task Build {
    Write-Verbose "Starting build process"
    Write-Verbose "Current directory: $PWD"

    exec { dotnet build } -Verbose

    Write-Verbose "Build completed successfully"
}
```

### Controlling Output Levels

```powershell
Properties {
    $VerbosePreference = 'Continue'  # Always show verbose
    # Or: 'SilentlyContinue' to hide verbose
}

Task Build {
    # This will show even without -Verbose flag
    Write-Verbose "This is verbose output"

    # Different output levels
    Write-Debug "Debug level information"
    Write-Information "Informational message"
    Write-Warning "Warning message"
    Write-Host "Always visible output"
}
```

## Using PowerShell Debugger

### Setting Breakpoints

**Method 1: Line breakpoints**

```powershell
# Before running psake
Set-PSBreakpoint -Script .\psakefile.ps1 -Line 25

# Run psake (will pause at line 25)
Invoke-psake

# At the breakpoint:
# - Inspect variables: $Configuration, $BuildDir, etc.
# - Step through: s (step into), v (step over), o (step out)
# - Continue: c
# - Quit debugging: q
```

**Method 2: Function/Task breakpoints**

```powershell
# Break when a specific task runs
Set-PSBreakpoint -Script .\psakefile.ps1 -Command Build

# Run psake
Invoke-psake -taskList Build
```

**Method 3: Variable breakpoints**

```powershell
# Break when a variable is read or written
Set-PSBreakpoint -Variable Configuration -Mode ReadWrite -Script .\psakefile.ps1

Invoke-psake
```

**Method 4: Inline breakpoint — prefer `Wait-Debugger`**

Add directly in your psakefile.ps1:

```powershell
Task Build {
    # Execution will pause here
    Wait-Debugger

    exec { dotnet build }
}
```

`Wait-Debugger` is the better fit for task bodies specifically because of
*how* psake invokes them: `Invoke-psake` dot-sources your psakefile into its
own module scope rather than running it as a plain top-level script, so a
line breakpoint you set beforehand with `Set-PSBreakpoint -Script $PSCommandPath
-Line $MyInvocation.ScriptLineNumber` may not bind the way it would for a
directly-executed script. `Wait-Debugger` has no such dependency — drop it
into the task body you want to inspect and PowerShell stops execution there
unconditionally, no pre-set breakpoint required.

What happens next depends on *where* you ran `Invoke-psake`. If you ran it
in an ordinary interactive console — a plain terminal window, or VS Code's
own integrated terminal — that console immediately becomes its own debugger:
you'll see an `Entering debug mode` message and a `[DBG]: PS>>` prompt right
there, and you debug with the same `s`/`v`/`o`/`c`/`q` commands as any other
breakpoint (this is exactly what Microsoft's own `Wait-Debugger` example
shows — running a script with `Wait-Debugger` in it from `PS D:\>` drops you
straight into `[DBG]: PS D:\>>` in that same window). Nothing external needs
to attach, and nothing external *can* take over that debug loop — don't
bother with VS Code's "attach to process" here, it won't gain control of a
console that's already debugging itself; just type debugger commands into
the window where `Invoke-psake` is running.

`Wait-Debugger`'s "waits for a debugger to be attached" behavior only
matters when there's no interactive console to claim the break — a
background job (`Start-Job`/`Start-ThreadJob`), a Windows Scheduled Task, or
a non-interactive CI/remote run. That's the scenario an external debugger
(VS Code's "attach to process", or `Debug-Runspace`/`Enter-PSHostProcess`
from another console) is actually for.

### Debugger Commands

When paused at a breakpoint:

```powershell
# Inspect variables
$Configuration
$BuildDir
Get-Variable

# Evaluate expressions
Test-Path $BuildDir
$PSScriptRoot

# List local variables
Get-Variable -Scope Local

# View call stack
Get-PSCallStack

# Step commands
s          # Step into
v          # Step over (or 'o' in older versions)
o          # Step out
c          # Continue execution
q          # Quit debugger

# List breakpoints
Get-PSBreakpoint

# Remove breakpoints
Get-PSBreakpoint | Remove-PSBreakpoint
```

### Debugging in VS Code

If using Visual Studio Code with PowerShell extension, add this launch
configuration to `.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "PowerShell Interactive Session",
            "type": "PowerShell",
            "request": "launch",
            "cwd": "${workspaceFolder}"
        }
    ]
}
```

It's tempting to instead point a `launch` configuration's `script` property
directly at `psakefile.ps1` (or even at `Invoke-psake` itself) so F5 "just
runs the build," but **neither works**: `script` must be a path to a script
file, never a cmdlet name, so `"script": "Invoke-psake"` never launches
anything. And launching `psakefile.ps1` on its own throws immediately —
`Invoke-psake` pushes a psake context (`$psake.Context.Push(...)`) *before*
dot-sourcing your build file via an internal `Invoke-InBuildFileScope` call;
skip that step and the first `Task` declaration in the file fails with
`Exception calling "Peek" with "0" argument(s): "Stack empty."`, because
`Task` expects that context to already exist.

Use "PowerShell Interactive Session" instead: it opens a debugger-attached
console without targeting a specific script, so you run the build the way
you actually would:

1. Open your psakefile.ps1 in VS Code.
2. Click in the gutter to set breakpoints (red dots), or call
   `Set-PSBreakpoint`/`Wait-Debugger` inline.
3. Press F5 or use "Run and Debug", selecting "PowerShell Interactive
   Session". An Integrated Console opens, attached to the debugger.
4. Type the full `Invoke-psake` command at that prompt:

```powershell
Invoke-psake -buildFile ./psakefile.ps1 -taskList Build
```

Execution stops at your breakpoints as soon as the dot-sourced task body
reaches them, same as it would in a plain script.

psake's module keeps mutable state across a run (the `$psake` context
stack, cached properties, etc.), so a debug session that reuses the same
console between runs can show stale values left over from a previous
`Invoke-psake` call. Set `createTemporaryIntegratedConsole` on the launch
configuration to get a fresh PowerShell runspace — and therefore a clean
`$psake` context — every time you start debugging:

```json
{
    "name": "PowerShell Interactive Session",
    "type": "PowerShell",
    "request": "launch",
    "cwd": "${workspaceFolder}",
    "createTemporaryIntegratedConsole": true
}
```

The temporary console stays open by default when the debug session ends,
so you can inspect a failed build's last output. You can also set
`temporaryConsoleWindowActionOnDebugEnd` to `"keep"` explicitly to preserve
that behavior:

```json
{
    "name": "PowerShell Interactive Session",
    "type": "PowerShell",
    "request": "launch",
    "cwd": "${workspaceFolder}",
    "createTemporaryIntegratedConsole": true,
    "temporaryConsoleWindowActionOnDebugEnd": "keep"
}
```

## Inspecting Task Execution

### View Task Documentation

```powershell
# List all tasks with descriptions
Invoke-psake -docs

# Detailed documentation with dependencies
Invoke-psake -detaileddocs
```

**Example output:**

```
Name            Depends On
----            ----------
Build           Clean, Restore
Test            Build
Package         Test
Deploy          Package
```

### Understanding Task Execution Order

```powershell
# Add task execution logging
FormatTaskName {
    param($taskName)

    Write-Host "======================================" -ForegroundColor Cyan
    Write-Host "Executing Task: $taskName" -ForegroundColor Cyan
    Write-Host "======================================" -ForegroundColor Cyan
}

Task Build -depends Clean, Restore {
    Write-Host "Build task running"
}
```

### Tracing Task Dependencies

```powershell
# Create a helper to trace execution
Properties {
    $script:ExecutionTrace = @()
}

FormatTaskName {
    param($taskName)

    $script:ExecutionTrace += @{
        Task = $taskName
        Timestamp = Get-Date
    }

    Write-Host "[$(Get-Date -Format 'HH:mm:ss')] Starting: $taskName" -ForegroundColor Green
}

Task Build -depends Test {
    # Build logic
}

Task Cleanup {
    # Show execution trace at the end
    Write-Host "`nExecution Trace:" -ForegroundColor Yellow
    $script:ExecutionTrace | ForEach-Object {
        Write-Host "  $($_.Timestamp.ToString('HH:mm:ss.fff')) - $($_.Task)"
    }
}
```

### Testing Task Dependencies Individually

```powershell
# Test each task independently
Invoke-psake -taskList Clean
Invoke-psake -taskList Restore
Invoke-psake -taskList Build

# This helps identify which task is failing
```

## Logging Strategies

### Basic File Logging

```powershell
Properties {
    $LogFile = Join-Path $PSScriptRoot 'build.log'

    # Initialize log file
    "Build started at $(Get-Date)" | Set-Content $LogFile
}

function Write-BuildLog {
    param([string]$Message)

    $timestamp = Get-Date -Format 'yyyy-MM-dd HH:mm:ss'
    $logMessage = "[$timestamp] $Message"

    # Write to console and file
    Write-Host $logMessage
    $logMessage | Add-Content $script:LogFile
}

Task Build {
    Write-BuildLog "Starting build for configuration: $Configuration"

    try {
        exec { dotnet build }
        Write-BuildLog "Build succeeded"
    } catch {
        Write-BuildLog "Build failed: $_"
        throw
    }
}
```

### Structured Logging

```powershell
Properties {
    $LogFile = Join-Path $PSScriptRoot 'build.json'
    $script:BuildLog = @{
        StartTime = Get-Date
        Tasks = @()
        Properties = @{
            Configuration = $Configuration
            BuildNumber = $BuildNumber
        }
    }
}

function Add-TaskLog {
    param(
        [string]$TaskName,
        [string]$Status,
        [string]$Message = '',
        [timespan]$Duration
    )

    $script:BuildLog.Tasks += @{
        Task = $TaskName
        Status = $Status
        Message = $Message
        Duration = $Duration.TotalSeconds
        Timestamp = Get-Date
    }
}

FormatTaskName {
    param($taskName)

    $script:CurrentTaskStart = Get-Date
    $script:CurrentTaskName = $taskName
}

Task Build {
    $taskStart = Get-Date

    try {
        exec { dotnet build }
        $duration = (Get-Date) - $taskStart
        Add-TaskLog -TaskName 'Build' -Status 'Success' -Duration $duration
    } catch {
        $duration = (Get-Date) - $taskStart
        Add-TaskLog -TaskName 'Build' -Status 'Failed' -Message $_.Exception.Message -Duration $duration
        throw
    }
}

Task Cleanup {
    # Save log to file
    $script:BuildLog.EndTime = Get-Date
    $script:BuildLog.Duration = ($script:BuildLog.EndTime - $script:BuildLog.StartTime).TotalSeconds

    $script:BuildLog | ConvertTo-Json -Depth 10 | Set-Content $LogFile
    Write-Host "Build log saved to: $LogFile"
}
```

### Logging External Command Output

```powershell
Task Build {
    $logFile = Join-Path $PSScriptRoot 'build-output.log'

    # Capture and log command output
    $output = exec { dotnet build } -PassThru
    $output | Set-Content $logFile

    # Or redirect output
    exec { dotnet build 2>&1 | Tee-Object -FilePath $logFile }
}
```

### Integration with Logging Frameworks

```powershell
# Using PSFramework (install: Install-Module PSFramework)
Import-Module PSFramework

Properties {
    # Configure logging
    Set-PSFLoggingProvider -Name logfile -FilePath './logs/build.log' -Enabled $true
}

Task Build {
    Write-PSFMessage -Level Important "Starting build"

    try {
        exec { dotnet build }
        Write-PSFMessage -Level Significant "Build completed successfully"
    } catch {
        Write-PSFMessage -Level Error "Build failed" -ErrorRecord $_
        throw
    }
}
```

## Debugging External Commands

### Using exec with Verbose Output

```powershell
Task Build {
    # Show command being executed
    exec { dotnet build } -Verbose

    # Or manually log it
    $cmd = 'dotnet build'
    Write-Host "Executing: $cmd" -ForegroundColor Yellow
    exec { & $cmd }
}
```

### Capturing Exit Codes

```powershell
Task Build {
    # exec will throw on non-zero exit code
    try {
        exec { dotnet build }
    } catch {
        Write-Host "Command failed with exit code: $LASTEXITCODE"
        Write-Host "Error: $_"
        throw
    }
}
```

### Debugging Command Failures

```powershell
Task Build {
    # Run command with error handling
    $ErrorActionPreference = 'Continue'

    $output = dotnet build 2>&1

    if ($LASTEXITCODE -ne 0) {
        Write-Host "Build failed with exit code: $LASTEXITCODE" -ForegroundColor Red
        Write-Host "Output:" -ForegroundColor Red
        $output | ForEach-Object { Write-Host $_ -ForegroundColor Red }

        # Optionally save to file for analysis
        $output | Set-Content './build-error.log'

        throw "Build failed. See build-error.log for details."
    }
}
```

### Testing Commands Interactively

```powershell
Task Build {
    # Use -WhatIf pattern for dry runs
    if ($WhatIfPreference) {
        Write-Host "Would execute: dotnet build -c $Configuration"
        return
    }

    exec { dotnet build -c $Configuration }
}

# Invoke with:
# Invoke-psake -WhatIf
```

### Debugging Inside an `exec {}` Child Process

The PowerShell debugger — whether you're stepping through the console,
VS Code, or any other PowerShell debug session — only steps through
PowerShell code. `exec { }` launches an external process (`dotnet`, `npm`,
`msbuild`, etc.), and a breakpoint or `Wait-Debugger` call inside the
`exec` block pauses *psake's* PowerShell code around the call, not the
child process itself; you can't step into a hanging `dotnet build` the
same way you step into a task body.

Stepping over an `exec { ... }` line takes **two** "Step Over" presses, not
one: `exec` invokes the scriptblock argument with `& $Cmd` internally, and
since that scriptblock is written inline in your psakefile (not a separately
defined function), the debugger still treats its source lines as part of
the file you're debugging and steps into it first. The second "Step Over"
is the one that passes over the actual external command — the one you
genuinely can't step into, because at that point it's a real OS process,
not PowerShell code.

To debug the child process interactively, attach a debugger built for
*its* runtime to the running process instead:

- **.NET processes** (`dotnet build`, `dotnet test`, etc.): attach VS Code's
  C# extension's debugger with `"type": "coreclr"`, `"request": "attach"`,
  and `processId` set to the target process's PID in `launch.json`.
- **Node.js processes** (`npm run build`, etc.): launch with
  `node --inspect-brk` and attach VS Code's Node debugger.

For anything else, fall back to the output-capture techniques above
(`$output = exec { ... }`, redirecting to a log file, or running the
command manually outside of psake with its own `--verbose`/`--debug`
flag) to see what it's doing.

## Common Debugging Scenarios

### Scenario 1: Task Not Running as Expected

**Problem:** A task doesn't execute or executes in wrong order.

**Debug steps:**

```powershell
# 1. Check if task exists
Invoke-psake -docs

# 2. View task dependencies
Invoke-psake -detaileddocs

# 3. Add execution tracing
FormatTaskName {
    param($taskName)
    Write-Host ">>> Executing: $taskName at $(Get-Date -Format 'HH:mm:ss.fff')"
}

# 4. Check preconditions
Task Build -precondition { $Configuration -eq 'Release' } {
    Write-Host "Precondition passed: Configuration = $Configuration"
    # Task logic
}
```

### Scenario 2: Properties Have Unexpected Values

**Problem:** Properties don't have the values you expect.

**Debug steps:**

```powershell
Properties {
    $Configuration = 'Debug'
    $BuildNumber = $env:BUILD_NUMBER ?? '0'

    # Debug output
    Write-Host "=== Property Values ===" -ForegroundColor Cyan
    Get-Variable -Scope Script | Where-Object {
        $_.Name -in @('Configuration', 'BuildNumber')
    } | ForEach-Object {
        Write-Host "$($_.Name) = $($_.Value)"
    }
}

# Or create a debug task
Task ShowProperties {
    Write-Host "Configuration: $Configuration"
    Write-Host "BuildNumber: $BuildNumber"
    Write-Host "PSScriptRoot: $PSScriptRoot"

    # Show all properties
    Get-Variable -Scope Script | Format-Table Name, Value
}

# Run: Invoke-psake -taskList ShowProperties
```

### Scenario 3: Path Issues

**Problem:** Files or directories not found.

**Debug steps:**

```powershell
Task Build {
    # Debug paths
    Write-Host "Current directory: $PWD"
    Write-Host "Script root: $PSScriptRoot"
    Write-Host "Build directory: $BuildDir"

    # Verify paths exist
    @($BuildDir, $SrcDir, $TestDir) | ForEach-Object {
        if (Test-Path $_) {
            Write-Host "✓ Found: $_" -ForegroundColor Green
        } else {
            Write-Host "✗ Missing: $_" -ForegroundColor Red
        }
    }

    # List contents
    Write-Host "`nContents of $SrcDir:"
    Get-ChildItem $SrcDir | ForEach-Object {
        Write-Host "  $($_.Name)"
    }
}
```

### Scenario 4: Dependency Cycle

**Problem:** Circular dependency error.

**Debug steps:**

```powershell
# Use detailed docs to visualize dependencies
Invoke-psake -detaileddocs

# Create a dependency graph
Task ShowDependencies {
    $tasks = @{
        Build = @('Clean', 'Restore')
        Test = @('Build')
        Package = @('Test')
        Deploy = @('Package')
    }

    Write-Host "Task Dependency Graph:"
    $tasks.GetEnumerator() | ForEach-Object {
        Write-Host "$($_.Key) -> $($_.Value -join ', ')"
    }
}
```

## Performance Debugging

### Measuring Task Execution Time

```powershell
Properties {
    $script:TaskTimings = @{}
}

FormatTaskName {
    param($taskName)

    $script:CurrentTask = $taskName
    $script:TaskTimings[$taskName] = @{
        Start = Get-Date
    }

    Write-Host "[$([Math]::Round(((Get-Date) - $script:BuildStart).TotalSeconds, 2))s] Starting: $taskName"
}

# Override TaskTearDown to capture end time
TaskTearDown {
    $end = Get-Date
    $start = $script:TaskTimings[$script:CurrentTask].Start
    $duration = ($end - $start).TotalSeconds

    $script:TaskTimings[$script:CurrentTask].Duration = $duration

    Write-Host "[$([Math]::Round(((Get-Date) - $script:BuildStart).TotalSeconds, 2))s] Completed: $script:CurrentTask (took $([Math]::Round($duration, 2))s)"
}

Properties {
    $script:BuildStart = Get-Date
}

Task Summary {
    Write-Host "`n=== Task Performance ===" -ForegroundColor Yellow
    $script:TaskTimings.GetEnumerator() | Sort-Object { $_.Value.Duration } -Descending | ForEach-Object {
        $duration = [Math]::Round($_.Value.Duration, 2)
        Write-Host "$($_.Key): ${duration}s"
    }

    $total = [Math]::Round(((Get-Date) - $script:BuildStart).TotalSeconds, 2)
    Write-Host "`nTotal build time: ${total}s" -ForegroundColor Green
}
```

### Identifying Slow Operations

```powershell
function Measure-BuildStep {
    param(
        [string]$Name,
        [scriptblock]$ScriptBlock
    )

    Write-Host "Starting: $Name..." -NoNewline
    $start = Get-Date

    try {
        & $ScriptBlock
        $duration = ((Get-Date) - $start).TotalSeconds
        Write-Host " completed in $([Math]::Round($duration, 2))s" -ForegroundColor Green
    } catch {
        $duration = ((Get-Date) - $start).TotalSeconds
        Write-Host " failed after $([Math]::Round($duration, 2))s" -ForegroundColor Red
        throw
    }
}

Task Build {
    Measure-BuildStep "Restore packages" {
        exec { dotnet restore }
    }

    Measure-BuildStep "Compile code" {
        exec { dotnet build --no-restore }
    }

    Measure-BuildStep "Run tests" {
        exec { dotnet test --no-build }
    }
}
```

## Advanced Debugging Techniques

### Remote Debugging

```powershell
# On remote machine, enable PowerShell remoting
Enable-PSRemoting -Force

# From local machine
$session = New-PSSession -ComputerName remote-server

# Run psake remotely with debugging
Invoke-Command -Session $session -ScriptBlock {
    Import-Module psake
    Set-PSBreakpoint -Script C:\builds\psakefile.ps1 -Line 50
    Invoke-psake -buildFile C:\builds\psakefile.ps1
}

# Enter interactive session for debugging
Enter-PSSession $session
```

### Attaching to a Running Build

This section is for a build running **without an interactive console of its
own** — a background job (`Start-Job`/`Start-ThreadJob`), a Windows
Scheduled Task, or a headless remote/CI run. PowerShell can attach its
debugger to that runspace from the outside.

If instead the build is running in a plain, visible `pwsh`/`powershell`
window, don't attach to it — a breakpoint or `Wait-Debugger` call already
turns that same window into its own debugger (an `Entering debug mode`
message and a `[DBG]: PS>>` prompt appear right there), and no external
debugger, including VS Code's, can take over a console that's already
running its own debug loop. Just type debugger commands directly into that
window.

**From the console**, find the PowerShell process with `Get-Process`, enter
it with `Enter-PSHostProcess`, and identify the build's runspace with
`Get-Runspace`:

```powershell
# Find the running PowerShell process
Get-Process pwsh, powershell -ErrorAction SilentlyContinue

# Enter the target process and identify the runspace running the build
Enter-PSHostProcess -Id <processId>
Get-Runspace
Debug-Runspace -Id <runspaceId>

# After detaching from the debugger, leave the target process
Exit-PSHostProcess

# Alternatively, debug a background job from the session that created it
Debug-Job -Id <jobId>
```

After attaching, execution pauses when the runspace reaches a breakpoint set
with `Set-PSBreakpoint` or `Wait-Debugger`. To break immediately — useful
for a background job that has no breakpoint set yet — use
`Debug-Runspace -Id <runspaceId> -BreakAll` (PowerShell 7.2 or later).

**From VS Code**, use the `attach` request type instead of `launch`:

```json
{
    "type": "PowerShell",
    "request": "attach",
    "name": "PowerShell Attach to Host Process",
    "processId": "${command:PickPSHostProcess}",
    "runspaceId": 1
}
```

Starting this configuration prompts you to pick a running PowerShell host
process (local or, via the config's `computerName` property, remote) and
attaches the debugger to it — the VS Code equivalent of `Debug-Runspace`,
useful when a long `Invoke-psake` run is already in progress and you want to
find out why it's stuck.

If nothing seems to happen after attaching, keep in mind:

- If the target process is a plain interactive console (not a background
  job or headless process), attaching won't do anything useful — that
  console already claimed its own debug loop, as explained above. Confirm
  you're targeting an actual background/headless runspace.
- `runspaceId: 1` assumes the build is running on the target process's
  default runspace, which isn't guaranteed for a background job (each job
  gets its own runspace). Use `Enter-PSHostProcess`/`Get-Runspace` from a
  second console to find the real runspace ID and update the configuration.
- Attaching enables PowerShell's `BreakAll` feature, which breaks at the
  *next command the runspace executes* rather than jumping straight to your
  `Wait-Debugger` call or breakpoint. You can land inside psake's own module
  code first — if so, press "Continue" (one or more times) until you reach
  the line you actually wanted.

### Debugging in CI/CD

```powershell
# Add CI-specific debugging
Properties {
    $IsCI = $env:CI -eq 'true'
}

Task Build {
    if ($IsCI) {
        # More verbose output in CI
        $VerbosePreference = 'Continue'
        $DebugPreference = 'Continue'

        # Dump environment
        Write-Host "=== Environment Variables ==="
        Get-ChildItem env: | Sort-Object Name | ForEach-Object {
            Write-Host "$($_.Name) = $($_.Value)"
        }
    }

    exec { dotnet build } -Verbose:$IsCI
}
```

### Creating Debug Snapshots

```powershell
Task CreateDebugSnapshot {
    $snapshotDir = Join-Path $PSScriptRoot 'debug-snapshot'
    New-Item -ItemType Directory -Path $snapshotDir -Force | Out-Null

    # Capture environment state
    @{
        PowerShellVersion = $PSVersionTable
        EnvironmentVariables = Get-ChildItem env: | ForEach-Object { @{$_.Name = $_.Value} }
        InstalledModules = Get-Module -ListAvailable | Select-Object Name, Version
        WorkingDirectory = $PWD
        Properties = @{
            Configuration = $Configuration
            BuildDir = $BuildDir
        }
        Timestamp = Get-Date
    } | ConvertTo-Json -Depth 10 | Set-Content "$snapshotDir/snapshot.json"

    # Copy relevant files
    Copy-Item .\psakefile.ps1 $snapshotDir
    Copy-Item .\*.log $snapshotDir -ErrorAction SilentlyContinue

    Write-Host "Debug snapshot saved to: $snapshotDir"
}
```

## See Also

- [Common Errors](/docs/troubleshooting/common-errors) - Solutions to frequent errors
- [FAQ](/docs/troubleshooting/faq) - Frequently asked questions
- [Debug Script](/docs/tutorial-advanced/debug-script) - Basic debugging tutorial
- [Logging Errors](/docs/tutorial-advanced/logging-errors) - Error logging strategies
- [Build Script Resilience](/docs/tutorial-advanced/build-script-resilience) - Writing robust builds
