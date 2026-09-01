# Reference Images

MDT's "build and capture", rebuilt. One task sequence deploys a clean OS onto a
machine, installs the applications every machine gets, generalises it, boots it
back into WinPE and reads it into a WIM. A second sequence deploys that WIM.

The reason is MDT's too: an application installed once into an image is an
application not installed four hundred times onto four hundred machines, and a
thick image is the difference between a twenty-minute deployment and an
hour-long one.

```powershell
New-HDTTaskSequence -Workspace 'D:\DeploymentShare' -Id 'REF-BUILD' `
    -Name 'Reference image' -Template reference
```

`reference` is one of the two templates the module ships — `Get-HDTSequenceTemplate`
lists them — and it is a real `sequence.yaml` you can open, diff and edit before
you use it.

## The round trip

| | Where | What happens |
|---|---|---|
| 1 | WinPE | partition, `ApplyImage`, `ApplyUnattend`, `ConfigureBoot`, `Restart` |
| 2 | Full OS | `InstallApplications` — everything the image should carry |
| 3 | Full OS | `BootToWinPE action: stage`, then `action: arm` |
| 4 | Full OS | the pre-seal cleanup, then `Sysprep`, then `Restart` |
| 5 | WinPE | `BootToWinPE action: remove`, then `CaptureImage` |
| 6 | — | `Import-HDTOperatingSystem` promotes the WIM into the catalog |
| 7 | — | a second, ordinary sequence deploys it |

Steps 1 and 2 are an ordinary client deployment. Steps 3 to 5 are what this page
is about.

## Getting back into WinPE — `BootToWinPE`

A sysprepped machine has to reach WinPE to be captured, and **it must not reach
Windows on the way**. That is the whole problem, and the firmware boot order
cannot solve it: one switch cannot serve two restarts that want opposite things.

`BootToWinPE` does it with a local WinPE and a one-shot BCD entry, in three
actions:

```yaml
- name: Stage WinPE
  type: BootToWinPE
  runIn: FullOS
  action: stage

- name: Arm the next boot
  type: BootToWinPE
  runIn: FullOS
  action: arm

# ... the cleanup, Sysprep, Restart ...

- name: Disarm
  type: BootToWinPE
  runIn: WinPE
  action: remove
```

| Action | Runs in | Does |
|---|---|---|
| `stage` | Full OS | copies `Boot\<bootImage>.wim` off the share and the machine's own `boot.sdi` into `<volume>\HDT\Boot` |
| `arm` | Full OS | creates a ramdisk boot entry and sets `bcdedit /bootsequence` |
| `remove` | WinPE | deletes the entry and the two staged files |

**`/bootsequence`, and nothing else.** It is consumed by the boot it causes, so
one restart lands in WinPE and every restart after that is Windows again.
`{default}` is deliberately left naming Windows, so a machine that never comes
back to be torn down boots normally rather than being stranded in WinPE —
unlike MDT's equivalent, whose "boot into WinPE once" is permanent until
something takes it back out.

`bootImage:` defaults to `HDTPE_x64`, the image `Update-HDTBootImage` builds.

**`stage` and `arm` fail the sequence; `remove` only warns.** The first two run
before the seal, and a sealed machine that cannot reach WinPE is stranded with no
leg left to fix it. `remove` runs after the capture boot, where failing would
cost the build the capture it exists to produce.

**The arm is verified by reading the entry back**, not by trusting an exit code.
`bcdedit` has returned `0` for a create whose object was not in the store
afterwards; four reference builds were generalised on that success, and every one
of them was stranded.

Nothing here replaces the machine's boot manager, which is what MDT does. The
ADK's is older than the Secure Boot revocation floor current firmware enforces,
so copying MDT faithfully would downgrade the machine.

## Sealing it — `Sysprep`

```yaml
- name: Sysprep
  type: Sysprep
  runIn: FullOS
  unattend: unattend-sysprep.xml
  timeoutMinutes: 60
```

It runs `sysprep /quiet /generalize /oobe /quit` and then **proves** the machine
generalised, by reading `ImageState` back out of the registry.

**An exit code of zero is not evidence.** sysprep returns `0` having declined to
generalise, leaving the machine `IMAGE_STATE_UNDEPLOYABLE` with nothing in the
run saying so. The step fails unless `ImageState` reads
`IMAGE_STATE_GENERALIZE_RESEAL_TO_OOBE`, and every failure message names
`%SystemRoot%\system32\sysprep\panther\setupact.log`, where the real reason is.

**`/quit`, never `/shutdown`.** `/shutdown` cuts the power inside the call, so
the step never returns, checks nothing, and bypasses the checkpoint the WinPE leg
resumes from. The restart is a separate `Restart` step, on purpose.

Four things it settles before it seals anything:

* **a domain member is refused up front**, read from `DomainRole` — not at the
  end of an hour-long reference build;
* **`Captures\` is proved writable first**, with the same check the capture step
  makes later, so the early answer and the late one cannot disagree;
* **a pending file rename forces one restart, and exactly one.** The second time
  it is a failure naming the queue rather than another restart;
* **HDT's own resume hook is stripped before generalising.** An image that kept
  the autologon values and the LSA secret would log itself in and re-enter a
  finished deployment on every machine ever built from it.

`unattend:` is the **generalize-pass** answer file, which is not the deployment's
`unattend.xml`. It is staged where sysprep looks for it and deleted again in a
`finally`, because one left behind travels inside the image and answers Setup on
every machine built from it.

### The pre-seal cleanup, which you have to write

**This is the trap that costs a reference build, and HDT does not fix it for
you.** The shipped `reference` template carries no cleanup step; adding one is
the author's job.

`sysprep /generalize` walks every provisioned Appx package and deletes the
per-user registration under each profile it finds. A package installed **for a
user** but not provisioned **for all users** has a per-user record with nothing
behind it, and the walk fails on it:

```
SYSPRP Failed while deleting per user keys under
  ...\Appx\AppxAllUserStore\: 0x800703fa
SYSPRP AppxSysprep.dll dwRet = 0x3fa
```

sysprep then **exits 0** and leaves the machine `IMAGE_STATE_UNDEPLOYABLE`. HDT
catches it, because it reads `ImageState` rather than the exit code — but the
build is lost either way, and the machine cannot even be logged into afterwards:
it runs `sysprep /respecialize` at next boot, fails, and stops accepting the
Administrator's password.

It is a **class of problem, not one vendor's bug.** Any installer that registers
an Appx package for the installing user does this — and on a reference machine
the installing user is the built-in Administrator, because that is the account
the full-OS leg runs under.

Put a `PowerShell` step immediately before `Sysprep`:

```yaml
- name: Pre-sysprep cleanup
  type: PowerShell
  runIn: FullOS
  script: TaskSequences\REF-BUILD\Clear-PreSysprepState.ps1
```

```powershell
param([System.Collections.IDictionary] $Variable)

# -AllUsers is the point. Without it the current user's registration goes and
# the all-user record generalize walks stays, so the failure survives the fix.
foreach ($package in @(Get-AppxPackage -AllUsers -Name 'ContosoReaderCoreApp' -ErrorAction SilentlyContinue)) {
    Write-Host "removing Appx $($package.PackageFullName)"
    Remove-AppxPackage -Package $package.PackageFullName -AllUsers
}
```

Write it as a **list of entries** rather than one block, and log a failure rather
than throwing: a cleanup that could not run is not a reason to lose an hour of
installing, and `Sysprep` is the step that gets to say whether the machine is
sealable. The same step is the right home for anything else that must not be
baked in — one technician's application settings, a cached profile, a licence
activated to this machine.

## Reading it — `CaptureImage`

```yaml
- name: Capture Image
  type: CaptureImage
  runIn: WinPE
  image: '%HDTTaskSequenceID%.wim'
  name: Contoso reference image
  description: Windows 11 with the standard application set
  compress: max
```

| Property | Default | What it is |
|---|---|---|
| `image` | — **required** | the WIM this writes, under `Captures\`. A name with no extension gets `.wim`; a rooted path is taken as written |
| `name` | the file's own name | the name stored **inside** the WIM, which is what an `ApplyImage` step asks for |
| `description` | — | stored beside it. This is what tells somebody in six months what this build was |
| `compress` | `max` | `max`, `fast` or `none`. `max` is right for an image kept for years |
| `source` | `%HDTOSVolume%` | the volume to read |
| `configFile` | — | the exclusion list; see below |

**The source is the applied volume's root**, not a folder containing an OS tree.
Capture the wrong directory and you get a WIM that applies and does not boot,
with nothing in the run saying so. A source that resolved to nothing is a
refusal naming the variable, **never a guess at `C:`** — in WinPE, `C:` is the
boot media or nothing at all.

The step publishes `HDTCapturePath`, so the promotion afterwards does not have to
be told twice where the WIM went.

### The exclusion list

**No capture runs without one.** A named list that is not on disk is a refusal —
because DISM merely *warns* about a missing config file and then captures
everything at exit 0, which is a wrong image on a green run.

It is resolved in three places, first hit wins:

1. the step's `configFile:`;
2. the share's `Control\wimscript.ini`;
3. the list the module ships.

It excludes `pagefile.sys`, `hiberfil.sys`, `swapfile.sys`, `$Recycle.Bin`,
`System Volume Information`, `\Windows.old` and their kind — and **`\HDT`**,
which is the one that matters.

`\HDT` on the applied volume is *this* machine's deployment state: its resume
agent, its `state.json`, its log. An image carrying it would carry one machine's
run onto every machine ever built from that image, which is a deployment
resuming somebody else's run, and it looks like nothing at all until it does.

That cuts both ways for an author: **anything a step writes under `\HDT` will not
be in the image.** A marker file that identifies the build belongs at the volume
root under its own folder, or it is excluded from the very image it identifies —
and the capture is still green.

## Promoting the capture

```powershell
Import-HDTOperatingSystem -WorkspaceRoot 'D:\DeploymentShare' -Id 'REF-BUILD' `
    -SourcePath 'D:\DeploymentShare\Captures\REF-BUILD.wim' `
    -Name 'Contoso reference image' `
    -ImageService (New-HDTImageService) -Clock (New-HDTClock)
```

It takes a single `.wim` as happily as a mounted source tree, writes
`OperatingSystems\<Id>\os.yaml`, and reads the image indexes out of the file
itself — they are never typed by hand, and a WIM with no indexes is refused.

**Do not reach for `-Copy` here.** It copies the *directory holding the image*,
which for a lone capture means the whole of `Captures\`. Without it the WIM is
registered where it stands, which is what you want for something the share
produced itself.

## Deploying it

An ordinary sequence from the `client` template, naming the imported id:

```yaml
variables:
  HDTOSImage: REF-BUILD
  HDTOSImageIndex: 1
```

**With no `InstallApplications` step** — its absence is the proof that the
applications came from inside the WIM. Drivers still go on per machine, because a
reference image is deliberately hardware-independent:

```yaml
- name: Inject Drivers
  type: ApplyDrivers
  runIn: WinPE
  group: 'Win11\%HDTMake%\%HDTModel%'
  mode: all
```

## Do not let it boot Windows again

Between `Sysprep` and the capture there is **exactly one legal next boot**, and
it is into WinPE. Booting the generalised installation instead runs OOBE,
consumes one of the three rearms, and leaves an image that is no longer in the
state it was sealed into — and nothing about it looks wrong afterwards.

So a reference sequence shuts the machine down at the end rather than restarting
it:

```yaml
variables:
  HDTFinishAction: SHUTDOWN
```

A restart there would boot the sealed OS into OOBE and spend the rearm the
capture was taken to preserve.

## What is proven, and what is not

Said plainly, because a reference build costs an hour before it tells you
anything:

* the round trip **has** run end to end — deploy, install, seal, one-shot boot,
  capture — on a hand-authored sequence with the pre-seal cleanup in place;
* the **shipped `reference` template has not** yet been proven end to end
  unattended, and its own header says so;
* nobody has yet run `sysprep /generalize` on a machine with an armed
  `/bootsequence` and watched what happens. If sysprep objects, the fix is to
  move the `action: arm` step to sit *after* `Sysprep` — which is why the action
  is a property rather than three separate step types;
* **standalone media is not built.** `New-HDTMedia` is deferred, so a capture is
  promoted into a share and deployed from a share.
