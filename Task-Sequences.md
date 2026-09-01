# Task Sequences

A sequence is `TaskSequences\<Id>\sequence.yaml`: an ordered tree of groups and
steps, with MDT's phases, in a file you can read.

```powershell
New-HDTTaskSequence -Workspace 'D:\DeploymentShare' -Id 'WIN11' -Name 'Windows 11' -Template client
Get-HDTSequenceTemplate | Format-Table Id, Name, StepCount
```

## Templates are files

`Get-HDTSequenceTemplate` lists what the module ships; a shop with its own
standard build writes one more YAML file rather than a plugin. The template is a
real `sequence.yaml`, so it can be opened, diffed and edited before it is ever
used — and the comments you read in a new sequence are the comments somebody
wrote in the template.

A new sequence also gets an `unattend.xml` beside it, because a sequence whose
Apply Windows Settings step names a file nobody supplied is a sequence that fails
at the machine.

## The phases

The client template carries MDT's, and the order is load-bearing — a technician
arriving from Workbench knows which half of a deployment failed from the group it
stopped inside.

```yaml
- group: Initialization      # Gather
- group: Validation          # Validate: disk size, memory, TPM, firmware
- group: Preinstall          # Format and Partition Disk (UEFI) / (BIOS)
- group: Install             # Apply Operating System
- group: Postinstall         # Apply Windows Settings, Install Certificates,
                             # Configure Boot, Restart into Windows
- group: State Restore       # Install Applications
```

## Step types

Twenty, in roughly the order a deployment meets them. A step type's properties
are listed on its row in the task sequence editor, with the default and a hint.

| Type | What it does |
|---|---|
| `Gather` | re-reads the machine facts into the variables |
| `Validate` | refuses to continue — disk size, memory, TPM, firmware, and more you can add |
| `DiskPartition` | lays out the disk; the template ships a UEFI and a BIOS pair |
| `ApplyImage` | applies the WIM |
| `ApplyDrivers` | stages the matched driver packages onto the applied volume |
| `ApplyUnattend` | stages `unattend.xml` where Setup consumes it |
| `InstallCertificate` | carries the boot image's certificates into the applied OS |
| `ConfigureBoot` | bcdboot, the recovery image, and the firmware boot order |
| `Restart` | the handover from WinPE to Windows |
| `InstallApplications` | the application catalog, in dependency order |
| `InstallRoles` | Windows features and roles |
| `EnableBitLocker` | |
| `Tattoo` | stamps the registry with what built this machine |
| `Sysprep` | generalises a reference machine, and proves it generalised |
| `BootToWinPE` | stages a WinPE locally and arms exactly one boot into it |
| `CaptureImage` | reads the reference machine's volume into a WIM |
| `SetVariable`, `PowerShell`, `CommandLine`, `NoOp` | the general-purpose four |

The last three rows are the reference-image round trip; see
**[Reference Images](Reference-Images)**.

Step types are discovered **by name**: a function called `Invoke-HDT<Type>Step`
is a step type, so a third-party one dropped into the share's `Modules\` folder
is offered by the editor with no change to the engine.

## Where a step runs

`runIn:` says which leg of the deployment a step belongs to, and it is not
cosmetic — a `Sysprep` step is meaningless in WinPE and a `CaptureImage` step is
meaningless in the running OS it would be capturing.

```yaml
- name: Capture Image
  type: CaptureImage
  runIn: WinPE
```

`WinPE`, `FullOS` or `Any`, matched case-insensitively. A step with no `runIn:`
inherits its group's, and a group with none is `Any` — it runs in whichever leg
reaches it.

## Conditions

A step or a group can carry a condition. Two spellings, one meaning — use
whichever your hands produce:

```yaml
condition: "%HDTIsUEFI% == True"
condition: "$HDTIsUEFI == True"
```

Operators: `==` / `-eq`, `!=` / `-ne`, `-like`, `-notlike`. Comparison is
case-insensitive, and both sides are expanded first.

**An unresolved variable makes the condition false** — it does not throw, and the
token does not silently become an empty string. A condition that collapsed to
`"" == ""` is how MDT-era sequences ran the wrong branch on a typo. The name is
reported so the log says which one was missing.

An absent condition is true, so a step with none always runs.

## Reading a variable inside a step

Three mechanisms, and they are not interchangeable. Which one applies depends
entirely on the step type, so this is the section to read before writing a step
that needs to know something about the machine it is running on.

### In a step's own properties — `%Token%`

Every step property that carries text is expanded against the resolved variables
just before the step runs — every step type, including `CommandLine` and
`PowerShell` — so a sequence names a thing once and the steps that need it read
it:

```yaml
- name: Install Certificates
  type: InstallCertificate
  target: "%HDTOSVolume%"

- name: Apply Windows Settings
  type: ApplyUnattend
  template: unattend.xml
  target: "%HDTOSVolume%"
```

Expansion is **recursive** — a variable whose value itself holds a token is
expanded too — and **cycle-safe**: `%A%` referring to `%B%` referring back to
`%A%` is a configuration error naming the whole cycle, not a hang.

**A token nobody set is left standing, not blanked.** `%HDTNoSuchThing%` reaches
the step as those sixteen characters. That is deliberate and it is the same rule
conditions follow: a token that silently became an empty string is how a machine
ends up named `PC-`, or how a path becomes `W:\` and formats the wrong thing. A
step that receives a literal `%HDTOSImage%` can say which variable was missing,
by name.

`%%` is a literal per cent sign, and a token must start with a letter or an
underscore — so a batch file's `%1` and a "50% done" message pass through
untouched.

The value can also be run through one of MDT's `#Function(...)#` expressions
before the step sees it; see [Rules](Rules#expressions).

### In a `PowerShell` step — the `$Variable` dictionary

```yaml
- name: Set the corporate baseline
  type: PowerShell
  script: Scripts\Set-CorpBaseline.ps1
  log: Baseline.log
```

The engine invokes the script as `& <script> -Variable $Variable`, so the script
declares that parameter and indexes it by name:

```powershell
param([System.Collections.IDictionary] $Variable)

$volume = $Variable['HDTOSVolume']
$model  = $Variable['HDTModel']

Write-Host "sealing $model on $volume"

$Variable['HDTBaselineApplied'] = 'yes'
```

**It is the live dictionary, not a copy.** Two things follow, and both are the
point:

* a read sees everything the steps before it resolved or assigned — the rules,
  the wizard, `Gather`, and any earlier `SetVariable`;
* **an assignment into it changes the run**, so `HDTBaselineApplied` above is
  readable by every step after this one, in a `%Token%` and in a condition.

That is the supported way for a step to publish something the rest of the
sequence needs. `SetVariable` says what you can write down; a script says what
has to be worked out.

Names are matched **case-insensitively**, as everywhere else in HDT, so
`$Variable['hdtmodel']` and `$Variable['HDTModel']` are one variable.

Three more things the step does for you:

* **everything the script wrote is logged** — `Write-Host`, `Write-Verbose`,
  `Write-Warning` and the error stream all land in `HDT.log`, `HDT.jsonl` and the
  step's own log. Existing scripts that trace with `Write-Host` need no editing;
* **the last object the script emitted becomes the step's result data**, so a
  script can return something as well as assign;
* **a script that threw is a failed step, not a failed run.** The exception is
  caught and logged, and `continueOnError` and the retry policy then decide what
  it means — which they could not do about an exception that flew past them.

A script with no `param` block still runs; the arguments land in `$args`.

### In a `CommandLine` step — `%Token%`, then the environment

```yaml
- name: Install the agent
  type: CommandLine
  file: setup.exe
  arguments: /q /norestart
  workingDirectory: C:\Deploy\Applications
  successCodes: [0, 1641]
  rebootCodes: [3010]
  timeoutMinutes: 30
```

`command:`, `file:`, `arguments:` and `workingDirectory:` are expanded against
the deployment variables before the process starts, exactly as every other step
type's properties are — so `command: echo %HDTOSVolume%` reaches the shell as
`echo W:`, and `file: %HDTApplicationRoot%\setup.exe` starts the executable the
rules resolved.

`file:` and `arguments:` then start a process **directly**: there is no shell, so
nothing further happens to them. `command:` is different — it is run through
`%ComSpec% /c`, which gives **cmd.exe** a second pass at whatever HDT left
standing. That is how `%SystemRoot%` still works: it is not a deployment
variable, so HDT passes it through untouched and the shell resolves it from the
*process environment*. HDT does not publish its own variables into that
environment, so the two passes never overlap.

Exit codes are classified as data rather than guessed:

| Code is in | Result |
|---|---|
| `rebootCodes` (default `3010`) | RebootRequested |
| `successCodes` (default `0`) | Completed |
| anything else | Failed, naming the code |

`rebootCodes` wins a tie. An installer that reports `3010` and is also listed as
successful is a real configuration, and calling it success would drop the restart
the installer asked for.

A timeout is a **failure**, not a success with no output: the process is killed
and the step says so.

The full command line is logged at **Debug** only. Arguments routinely carry
licence keys and credentials, and a log that leaked them by default would be
worse than no log.

## Checking one before you deploy it

```powershell
Test-HDTTaskSequence -Sequence (Import-HDTSequenceDocument `
    -Path 'D:\DeploymentShare\TaskSequences\WIN11\sequence.yaml')
```

It reads the document the way the engine does and reports what it cannot resolve
— including a variable nothing supplies, which is the one that costs you a
machine.
