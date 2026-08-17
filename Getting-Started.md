# Getting Started

An empty folder to a machine that deploys itself. Every command below is real —
run `Get-Help <command> -Full` for the reasoning behind any of them.

## 1. Install the prerequisites

```powershell
# The ADK and the WinPE add-on, matching your Windows build.
# Then, once, from an elevated prompt:
Install-Module -Name powershell-yaml -Scope AllUsers
```

Check the ADK is where HDT expects:

```powershell
Import-Module .\src\Hephaestus\Hephaestus.psd1
Get-HDTAdkPath -Asset WinPeWim
```

A refusal here names what is missing. HDT resolves ADK paths at runtime because
the layout has moved between ADK releases.

## 2. Create the deployment share

```powershell
New-HDTWorkspace -Path 'C:\HDTLab\Share' -Id 'HDT-LAB' -Name 'Lab share' `
    -DeployRoot '\\HDT-HOST\HDTShare'
```

That writes the folder tree, a commented `workspace.yaml` and a commented
`rules.yaml`. Share the folder and give the deployment account **read** on
everything except `Logs\` and `Captures\`.

`deployRoot` has three legal forms and the third is not decoration:

| Form | When |
|---|---|
| `\\server\HDTShare` | the ordinary case — reached over SMB |
| `C:\HDTLab\Share` | correct on a build host, wrong inside a boot image |
| `\Share` | volume-relative, for standalone media whose drive letter cannot be known at build time |

## 3. Store the deployment account

```powershell
Set-HDTShareCredential -WorkspaceRoot 'C:\HDTLab\Share' -Credential (Get-Credential)
```

This writes `Control\share-credential.json`. It is **obfuscated, not encrypted**,
and the file says so itself: the key is a constant in the module, the module is
in the boot image, and the boot image is handed to whatever PXE boots. Keep that
account least-privileged and treat the boot media as a credential.

Never put a password in `workspace.yaml` — the validator refuses it, because that
file is the one you commit.

## 4. Import an operating system

```powershell
Import-HDTOperatingSystem -WorkspaceRoot 'C:\HDTLab\Share' -Id 'WIN11-LTSC' `
    -SourcePath 'D:\'          # the mounted ISO, or an extracted source
```

Each import gets `OperatingSystems\<Id>\os.yaml` naming the WIM and its indexes.

## 5. Import applications (optional)

```powershell
Import-HDTApplication -WorkspaceRoot 'C:\HDTLab\Share' -Id '7ZIP' `
    -SourcePath 'C:\Sources\7zip' -Install '7z.msi /qn'
```

## 6. Create a task sequence

```powershell
New-HDTTaskSequence -Workspace 'C:\HDTLab\Share' -Id 'WIN11' -Name 'Windows 11' `
    -Template client
```

You get `TaskSequences\WIN11\sequence.yaml` — the standard client sequence, with
MDT's phases — and an `unattend.xml` beside it. See
**[Task Sequences](Task-Sequences)**.

The console does the same thing from a right-click on **Task Sequences**, with a
wizard that also asks for the full name, the organisation and the local
administrator password.

## 7. Build the boot image

Open the console, or run it directly:

```powershell
Update-HDTBootImage -WorkspaceRoot 'C:\HDTLab\Share'
```

One mount produces **two artifacts** — `Boot\HDTPE_x64.wim` and
`Boot\HDTPE_x64.iso` — from the same export, so the ISO you debug with is
byte-for-byte the WinPE you PXE boot. It takes minutes; it is not `Save`.

Configure what goes in it first: see **[The Boot Image](The-Boot-Image)**.

## 8. Boot a machine

**By ISO** — attach `Boot\HDTPE_x64.iso` to a VM and start it.

**By PXE**, if you run WDS:

```powershell
Import-HDTBootImageToWds -Path 'C:\HDTLab\Share\Boot\HDTPE_x64.wim'
```

There is also `New-HDTPxePayload` for a plain TFTP root, which copies every file
a PXE boot needs and verifies each by hash.

## 9. Watch it

Nobody types anything. `startnet.cmd` runs the engine, which reads
`bootstrap.json`, finds the share, resolves the rules, picks the sequence and
runs it — writing to `Logs\` on the share as it goes. The console's monitoring
view tails those logs.

If the machine cannot reach the share it shows the Welcome screen instead of
failing silently, and a static address typed there is applied and retried.

## What to read next

* **[Rules](Rules)** — so a machine gets the right name, sequence and settings.
* **[Certificates](Certificates)** — if your network authenticates machines
  before it gives them an address.
* **[Troubleshooting](Troubleshooting)** — when the answer is not on the screen.
