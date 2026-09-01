# The Boot Image

Everything on this page is the `bootImage` block of `workspace.yaml`, and every
setting has both a command and a row on the console's **Windows PE** window.

```yaml
bootImage:
  name: HDTPE_x64
  architecture: amd64
  language: en-us
  scratchSpaceMB: 512
  drivers: boot-critical
  unattend: Unattend-PE.xml
  timeZone: Israel Standard Time
  rootCertificates:
    - Certs\contoso-root.cer
  clientCertificate: Certs\winpe.pfx
  optionalComponents:
    - WinPE-SecureStartup
  extraContent:
    - source: Tools\BGInfo
      destination: \Tools\BGInfo
  startCommand:
    - X:\Tools\BGInfo\bginfo64.exe /timer:0
```

## Building it

```powershell
Update-HDTBootImage -WorkspaceRoot 'D:\DeploymentShare'
Update-HDTBootImage -WorkspaceRoot 'D:\DeploymentShare' -SkipIso      # iterating on PXE
```

Seventeen steps, one mount, two artifacts. The ISO is built from **the exported
WIM copied into the media tree**, not from a second export — so
`Boot\HDTPE_x64.iso` and `Boot\HDTPE_x64.wim` carry identical bytes, and the
manifest records the hash so you can check it without the test suite.

A failure after the mount discards it. You never end up with a half-applied
image mounted and an artifact on the share.

## Optional components

`Get-HDTAdkComponent` lists what your ADK offers; six are applied to every image
whatever the document says, and the window shows them ticked and disabled rather
than hiding them — somebody looking for `WinPE-PowerShell` has to find it and see
it is already there.

```powershell
$line = Get-Content -LiteralPath 'D:\DeploymentShare\workspace.yaml'
$line = Add-HDTBootImageComponent -Line $line -Name 'WinPE-Dot3Svc'
Save-HDTWorkspaceDocument -Line $line -Path 'D:\DeploymentShare\workspace.yaml'
```

Every tick is megabytes in a WIM transferred to every machine that PXE boots,
which is why the window shows the running total.

## Drivers

`drivers:` names a **selection profile** — a set of folders under `Drivers\` on
the share, so one image can carry a Dell WinPE pack **and** an HP one, which a
single folder name never could.

A share written before profiles existed names a folder here instead, and still
works: the profile is tried first and the value falls back to being read as a
folder name. A value that is neither warns and injects nothing rather than taking
the build down.

These are the boot image's drivers: storage and network, so WinPE can see the
disk and reach the share. The deployed OS's drivers are a different question,
answered by the `ApplyDrivers` step — see [Drivers](Drivers).

See **[Drivers](Drivers)** for the store, importing a pack, and turning one
driver off.

## The answer file

WinPE reads its own `unattend.xml`, and it is not the deployed machine's.
`wpeinit` accepts a short fixed list — `Display`, `EnableFirewall`,
`EnableNetwork`, `LogPath`, `PageFile`, `Restart`, `RunSynchronous`,
`RunAsynchronous` — and ignores everything else silently.

The firewall is the one people come looking for: `wpeutil disablefirewall` is
something a technician types and it is gone next boot; an image built with an
answer file has the setting every time.

```powershell
New-HDTBootImageUnattend -Workspace 'D:\DeploymentShare'   # writes the shipped template
$line = Set-HDTBootImageUnattend -Line $line -Path 'Unattend-PE.xml'
```

On the window that pair is **Use template** and **Open** beside the box.

## The time zone

WinPE's answer file **cannot** set one: the windowsPE pass carries locale and
nothing else, and Microsoft's `TimeZone` belongs to the deployed OS's passes. So
an image runs on the hardware clock — UTC in practice — and stamps its logs hours
away from the machine it just built.

```powershell
Get-HDTTimeZone | Where-Object { $_.Display -like '*Jerusalem*' }
$line = Set-HDTBootImageTimeZone -Line $line -Name 'Israel Standard Time'
```

`startnet.cmd` then runs `tzutil /s "..."` after `wpeinit`, and the same choice
reaches the deployed machine as `HDTTimeZone` in the unattend's specialize pass —
because without it Windows derives the zone from the locale, and `en-US` means
Pacific Standard Time on every machine you build.

## Extra content and start commands

They are two halves of one job. Copying BGInfo or a VNC server into the image
starts nothing: the entry command is the deployment and it does not return.

```powershell
$line = Add-HDTBootImageContent -Line $line -Source 'Tools\BGInfo' -Destination '\Tools\BGInfo'
$line = Add-HDTBootImageStartCommand -Line $line -Command 'X:\Tools\BGInfo\bginfo64.exe /timer:0'
```

Start commands run **after `wpeinit`** so anything needing the network has one,
and **before the entry command**. A `.cmd` or `.bat` is emitted with `call`, or
cmd.exe would transfer control and the deployment would never start — a failure
that looks exactly like a hang.

## What ends up in the image

```
X:\HDT\
  Start-HDTDeployment.ps1      what startnet.cmd runs
  Start-HDTResume.ps1          staged onto the target for the full-OS leg
  Import-HDTBootCertificate.ps1
  bootstrap.json               where the content is, and how to authenticate
  Modules\Hephaestus, Modules\powershell-yaml
  UI\                          the wizard shell, theme, progress and failure windows
  Certs\                       if the image carries any
```
