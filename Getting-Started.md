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

From the console — right-click **Deployment Shares**, then *New Deployment
Share* — or from a prompt:

```powershell
New-HDTWorkspace -Path 'D:\DeploymentShare' -Id 'CONTOSO' -Name 'Contoso deployment share' `
    -DeployRoot '\\DEPLOY01\DeploymentShare'

# and publish it, which needs an elevated session
New-HDTWorkspaceShare -Path 'D:\DeploymentShare' -ShareName 'DeploymentShare$' `
    -Account 'DEPLOY01\svc-hdt-deploy'
```

That writes the folder tree, a commented `workspace.yaml`, a commented
`rules.yaml`, and the **seven wizard pages** in `Scripts\UI\` — so the share
can ask a technician for a computer name on its first deployment. See
**[The Deployment Wizard](The-Deployment-Wizard)** for what each page asks and
how to turn them off.

`New-HDTWorkspaceShare` publishes the folder and answers with the deploy root
that reaches it: `\\<server>\<share>$`, built from the machine's NAME rather
than its address, because an address is a lease that moves and this value is
baked into the boot image. The `$` keeps the share out of network browsing,
which matters here — `Control\share-credential.json` is obfuscated, not
encrypted.

Give the deployment account **read** on everything except `Logs\` and
`Captures\`; `-Account` grants that one account read and nobody else anything.

`deployRoot` has three legal forms and the third is not decoration:

| Form | When |
|---|---|
| `\\server\HDTShare` | the ordinary case — reached over SMB |
| `D:\DeploymentShare` | correct on a build host, wrong inside a boot image |
| `\Share` | volume-relative, for standalone media whose drive letter cannot be known at build time |

## 3. Store the deployment account

```powershell
Set-HDTShareCredential -WorkspaceRoot 'D:\DeploymentShare' -Credential (Get-Credential)
```

This writes `Control\share-credential.json`. It is **obfuscated, not encrypted**,
and the file says so itself: the key is a constant in the module, the module is
in the boot image, and the boot image is handed to whatever PXE boots. Keep that
account least-privileged and treat the boot media as a credential.

Never put a password in `workspace.yaml` — the validator refuses it, because that
file is the one you commit.

## 4. Import an operating system

```powershell
# -SourcePath takes a mounted ISO, an extracted source, or a single .wim
Import-HDTOperatingSystem -WorkspaceRoot 'D:\DeploymentShare' -Id 'WIN11-LTSC' `
    -SourcePath 'E:\' `
    -ImageService (New-HDTImageService) -Clock (New-HDTClock)
```

The image indexes are read out of the file itself and never typed by hand, which
is why `-ImageService` is not optional. `-Copy` brings the source onto the share;
without it the tree is registered where it stands.

Each import gets `OperatingSystems\<Id>\os.yaml` naming the WIM and its indexes.
Omit `-Id` on `Get-HDTOperatingSystem` to see what a share already holds:

```powershell
Get-HDTOperatingSystem -WorkspaceRoot 'D:\DeploymentShare' -FileSystem (New-HDTFileSystem) |
    Select-Object Id, Name, Type
```

## 5. Import applications (optional)

```powershell
Import-HDTApplication -WorkspaceRoot 'D:\DeploymentShare' -Id '7ZIP' `
    -SourcePath 'C:\Sources\7zip' -Install '7z.msi /qn'
```

## 6. Create a task sequence

```powershell
New-HDTTaskSequence -Workspace 'D:\DeploymentShare' -Id 'WIN11' -Name 'Windows 11' `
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
Update-HDTBootImage -WorkspaceRoot 'D:\DeploymentShare'
```

One mount produces **two artifacts** — `Boot\HDTPE_x64.wim` and
`Boot\HDTPE_x64.iso` — from the same export, so the ISO you debug with is
byte-for-byte the WinPE you PXE boot. It takes minutes; it is not `Save`.

Configure what goes in it first: see **[The Boot Image](The-Boot-Image)**.

## 8. Boot a machine

**By ISO** — attach `Boot\HDTPE_x64.iso` to a VM and start it.

**By PXE**, if you run WDS:

```powershell
Import-HDTBootImageToWds -Path 'D:\DeploymentShare\Boot\HDTPE_x64.wim'
```

There is also `New-HDTPxePayload` for a plain TFTP root, which copies every file
a PXE boot needs and verifies each by hash.

## 9. Watch it

`startnet.cmd` runs the engine, which reads `bootstrap.json`, finds the share,
resolves the rules, picks the sequence and runs it — writing to `Logs\` on the
share as it goes. The console's monitoring view tails those logs.

**A share this new asks.** `New-HDTWorkspace` seeded seven wizard pages into
`Scripts\UI\`, so the machine stops and waits for a technician. To deploy with
nobody present, set the answers **and the skips** in `rules.yaml` — the wizard's
own Summary page hands you that block, ready to paste. A skip is what hides a
page; supplying the value is not. See
**[The Deployment Wizard](The-Deployment-Wizard)**.

If the machine cannot reach the share it shows the Welcome screen instead of
failing silently, and a static address typed there is applied and retried.

## What to read next

* **[Rules](Rules)** — so a machine gets the right name, sequence and settings.
* **[The Deployment Wizard](The-Deployment-Wizard)** — what the machine asks a
  technician, and how to stop it asking.
* **[Certificates](Certificates)** — if your network authenticates machines
  before it gives them an address.
* **[Troubleshooting](Troubleshooting)** — when the answer is not on the screen.
