# Task Sequences

A sequence is `TaskSequences\<Id>\sequence.yaml`: an ordered tree of groups and
steps, with MDT's phases, in a file you can read.

```powershell
New-HDTTaskSequence -Workspace 'C:\HDTLab\Share' -Id 'WIN11' -Name 'Windows 11' -Template client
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

| Type | What it does |
|---|---|
| `Gather` | re-reads the machine facts into the variables |
| `Validate` | refuses to continue — disk size, memory, TPM, firmware, and more you can add |
| `DiskPartition` | lays out the disk; the template ships a UEFI and a BIOS pair |
| `ApplyImage` | applies the WIM |
| `ApplyUnattend` | stages `unattend.xml` where Setup consumes it |
| `InstallCertificate` | carries the boot image's certificates into the applied OS |
| `ConfigureBoot` | bcdboot, the recovery image, and the firmware boot order |
| `Restart` | the handover from WinPE to Windows |
| `InstallApplications` | the application catalog, in dependency order |
| `InstallRoles` | Windows features and roles |
| `EnableBitLocker` | |
| `SetVariable`, `PowerShell`, `CommandLine`, `NoOp` | the general-purpose four |

Step types are discovered **by name**: a function called `Invoke-HDT<Type>Step`
is a step type, so a third-party one dropped into the share's `Modules\` folder
is offered by the editor with no change to the engine.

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

## Checking one before you deploy it

```powershell
Test-HDTTaskSequence -Workspace 'C:\HDTLab\Share' -Id 'WIN11'
```

It reads the document the way the engine does and reports what it cannot resolve
— including a variable nothing supplies, which is the one that costs you a
machine.
