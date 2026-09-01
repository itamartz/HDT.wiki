# Hephaestus Deployment Toolkit

A replacement for the Microsoft Deployment Toolkit, which has been in
maintenance mode since 2019. The same operational model — deployment share, task
sequences, driver store, application catalog — rebuilt on PowerShell instead of
VBScript and WSH.

If you have run MDT, you already know how this works. The words are the same on
purpose: a **deployment share** holds everything, a **task sequence** is an
ordered list of steps, **rules** decide what a machine gets, and a **boot image**
is what the machine PXE boots into.

## Start here

* **[Getting Started](Getting-Started)** — an empty folder to a deployed machine,
  in nine steps.
* **[The Console](The-Console)** — the window, what each part of it edits, and
  the **Monitoring** node that watches a deployment while it runs.
* **[Task Sequences](Task-Sequences)** — templates, step types, conditions.
* **[Rules](Rules)** — `rules.yaml`, the variables, and who wins.
* **[The Deployment Wizard](The-Deployment-Wizard)** — the screens a technician
  sees in WinPE, the variables they set, and how to turn them off.
* **[Applications](Applications)** — `app.yaml`, dependencies, and how the engine
  knows something is already installed.
* **[Drivers](Drivers)** — the store, importing a vendor pack, selection
  profiles, and turning one driver off.
* **[Reference Images](Reference-Images)** — build, install, sysprep, capture,
  and deploy the result.
* **[The Boot Image](The-Boot-Image)** — components, drivers, the answer file,
  the time zone.
* **[Certificates](Certificates)** — an internal CA and 802.1X, in WinPE and in
  the deployed OS.
* **[Troubleshooting](Troubleshooting)** — where the logs are and what the
  refusals mean.

## What it needs

| | |
|---|---|
| Windows PowerShell | **5.1** — the engine runs inside WinPE, which has no `pwsh` |
| Windows ADK + WinPE add-on | for DISM, `oscdimg` and the WinPE optional components |
| powershell-yaml | every document HDT reads is YAML |
| WDS | optional — only if you PXE boot rather than boot the ISO |

MDT itself is **not** required and must not be installed for HDT's sake. A
replacement that needs the thing it replaces is not a replacement.

## What it does not do yet

Named here rather than discovered on a bench:

* **domain join has never been tried against a real domain.** There is a
  `JoinDomain` step and the shipped client sequence runs it, but there is no
  domain controller in the lab this is built in, so every assertion about it is
  made against a hand-written fake. The logic is tested; the wire is not. There
  is also one thing to know before you rely on it — a password typed into the
  wizard does **not** survive the restart into Windows, so an unattended join
  needs `HDTDomainAdminPassword` set in the leg that runs the step. See
  **[The Deployment Wizard](The-Deployment-Wizard)**;
* no Windows Update pass, and no USMT;
* **no standalone offline media** — `New-HDTMedia` is deferred, so a deployment
  comes from a share. `New-HDTBootIso` still builds a bootable WinPE ISO;
* **PXE is not proven over the wire.** `Import-HDTBootImageToWds` and
  `New-HDTPxePayload` ship and are tested, but nothing has yet booted a machine
  across a real network.

## The shape of a share

```
D:\DeploymentShare\
  workspace.yaml         the share's identity, and the boot image's settings
  rules.yaml             which machine gets what
  TaskSequences\         one folder per sequence: sequence.yaml, unattend.xml
  OperatingSystems\      imported WIMs, each with an os.yaml
  Applications\          imported installers, each with an app.yaml
  Drivers\               one folder per driver group
  Boot\                  the .wim and .iso this share builds
  Control\               secrets and per-machine overrides
  Logs\                  what the machines wrote back
    _active\             one heartbeat per running deployment - the console's
                         Monitoring node tails this, and nothing else reads it
  Captures\
  Scripts\
    UI\                       wizard.yaml and the pages this share asks with
  Modules\
```
