# Applications

MDT's application catalog, kept: a folder per application under `Applications\`,
an `app.yaml` describing it, and an `InstallApplications` step that installs a
selection in dependency order.

```powershell
Import-HDTApplication -WorkspaceRoot 'D:\DeploymentShare' `
    -Publisher 'Igor Pavlov' -Name '7-Zip' -Version '24.09' `
    -SourcePath 'C:\Sources\7zip' -Install '7z.msi /qn'

Get-HDTApplication -WorkspaceRoot 'D:\DeploymentShare' | Format-Table Id, Name, Version
```

**The source folder's contents are copied, not the folder itself.** A
`-SourcePath` of `C:\Sources\7zip` puts `7z.msi` at
`Applications\<id>\source\7z.msi`, so `install:` stays relative to `source\` and
does not carry the name of whatever directory the files happened to be in when
you imported them.

Omitting `-Id` composes one from the publisher, name and version —
`Igor-Pavlov-7-Zip-24.09`. Importing over an id that already exists is refused
outright; there is no `-Force`, because changing an application is
`Set-HDTApplication`'s job and overwriting one silently is how a share ends up
with a name that no longer describes its contents.

## `app.yaml`

```yaml
schemaVersion: 1
id: Contoso-Suite-2.4.0
name: Contoso Suite
publisher: Contoso
version: 2.4.0
description: The line-of-business client
install: msiexec /i source\ContosoSuite.msi /qn
uninstall: msiexec /x {23170F69-40C1-2702-2409-000001000000} /qn
successCodes: [0, 1641]
rebootCodes: [3010]
runIn: FullOS
dependencies:
  - Microsoft-VCRedist-14.40
detect:
  type: msiProduct
  productCode: '{23170F69-40C1-2702-2409-000001000000}'
```

| Key | Required | What it is |
|---|---|---|
| `schemaVersion` | **yes** | `1`. A newer number is refused rather than half-read |
| `id` | **yes** | the folder under `Applications\`, and what a sequence names |
| `name` | **yes** | what the console and the wizard show |
| `install` | **yes** | the command line, run from `source\` |
| `uninstall` | no | present-but-empty is refused; omit it instead |
| `description`, `publisher`, `version` | no | text a technician reads. `version` is **not** compared to anything |
| `folder` | no | a label for the console tree; the engine ignores it |
| `successCodes` | no | defaults to `[0, 3010]` |
| `rebootCodes` | no | defaults to `[3010]` |
| `runIn` | no | `WinPE`, `FullOS` or `Any`; defaults to `FullOS` |
| `dependencies` | no | ids that must install first |
| `detect` | no | how the engine knows it is already there |

Exit codes are compared as **integers**. A quoted `'0'` matches nothing, which is
why the validator refuses one.

## Dependencies

```yaml
dependencies:
  - Microsoft-VCRedist-14.40
  - Contoso-Prerequisites-1.2
```

The plan is the selection **plus its transitive dependencies**, and nothing else.
Selecting an application twice, or selecting two that share a prerequisite,
installs each thing once.

The order is a topological sort with a **deterministic tiebreak**: where two
applications are both ready, the smaller id goes first. Reversing the catalog or
reversing the selection produces the same install order, so a plan that worked
this morning is the plan that runs tonight.

Three refusals, all of the whole plan rather than of one application — an
application list that installed most of itself and then stopped is a machine
somebody has to work out by hand:

* **a cycle**, with every member named: *"these applications depend on each other
  in a cycle and cannot be ordered … A dependency chain has to end somewhere."*
  A self-dependency never gets that far; it is refused when the document is read.
* **a dependency on something that is not on the share**, naming both ends — the
  application that asked and the id that is missing.
* **a selected id that is not in the catalog.**

The console's **Depends On** window offers the applications on this share and
refuses a choice that would close a loop, naming it. A misspelled id typed into
the YAML is not caught until a deployment runs.

```powershell
Resolve-HDTApplicationOrder `
    -Application (Get-HDTApplication -WorkspaceRoot 'D:\DeploymentShare') `
    -Id 'Contoso-Suite-2.4.0'
```

## Detection

`detect:` is how the engine knows an application is already on the machine.
**It is optional, and an application with no `detect:` installs every time.**
That is a decision somebody makes rather than a gap — the engine never infers a
rule, because a wrong guess about what "installed" means is worse than
installing twice.

Four kinds, and no fifth.

**An MSI product code**

```yaml
detect:
  type: msiProduct
  productCode: '{23170F69-40C1-2702-2409-000001000000}'
```

Looked for under `CurrentVersion\Uninstall`, in **both** the native view and
`WOW6432Node`. Deliberately not `Win32_Product`: querying that class triggers a
consistency check that can silently reconfigure every MSI on the machine.

**A file**

```yaml
detect:
  type: file
  path: 'C:\Program Files\Contoso\Suite\client.exe'
  version: '2.4.0'          # optional — "at least this"
```

A rule that states no `version` does not read one.

**A registry key**

```yaml
detect:
  type: registry
  key: 'HKLM:\SOFTWARE\Contoso\Suite'
  value: InstalledVersion   # optional
  data: '2.4.0'             # optional
```

Each level narrows the one above it, and "the key exists" is a legitimate whole
rule.

**A script**

```yaml
detect:
  type: script
  path: Scripts\Test-ContosoSuite.ps1
```

Truthy output means installed. **A script that throws reports *not* installed**
rather than failing the deployment — a broken detection script must not be able
to stop a build.

`%Token%` in a path or a key is expanded against the resolved variables.

## The step

```yaml
- name: Install Applications
  type: InstallApplications
  selection: "%HDTApplications%"
```

`selection:` takes a `%Token%` naming a list, a fixed YAML list, or nothing at
all — in which case `HDTApplications` is read directly. All three go through the
same resolver, so the wizard's tick boxes and a hard-coded list order themselves
identically.

**The plan is logged before anything runs**, so a log says what was going to
happen as well as what did.

An application that detection found is **skipped, not failed** — and the step
keeps the two kinds of skip apart rather than flattening them into one number:

| | Means |
|---|---|
| `skippedAlreadyPresent` | a `detect:` rule found it on the machine — it was there before HDT arrived |
| `skippedEarlierLeg` | this run installed it, before a reboot |

An exit code in `rebootCodes` checkpoints that application as **installed**,
restarts, and resumes at the **next** one. A code in neither list **stops the
list** — `continueOnError` on the step is how a sequence says otherwise.

Install commands run through `%ComSpec% /c` with the working directory set to the
application's own `source\` folder.
