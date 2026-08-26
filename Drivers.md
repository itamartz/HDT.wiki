# Drivers

MDT's Out-of-Box Drivers, kept: a folder tree under `Drivers\` on the share, a
**selection profile** naming a set of those folders, and a boot image pointing at
one profile.

```powershell
New-HDTDriverFolder -Root 'C:\HDTLab\Share' -Path 'WinPE\Dell WinPE 11 x64'
Import-HDTDriver    -Root 'C:\HDTLab\Share' -Path 'WinPE\Dell WinPE 11 x64' -Source 'D:\WinPE11.0-Drivers-A10-XCXDW.cab'
Get-HDTDriver       -Root 'C:\HDTLab\Share' -Path 'WinPE\Dell WinPE 11 x64'
```

## How to organise the folders

However you like — they are real directories and nothing parses their names. The
two shapes MDT people already use both work:

| Shape | Looks like | For |
|---|---|---|
| By vendor pack | `Drivers\WinPE\Dell WinPE 11 x64` | boot image drivers — storage and network |
| Total Control | `Drivers\Dell Inc.\Latitude 7450` | one folder per model, matched by `Make` and `Model` |

The second is MDT's "Total Control" layout, and the names are the values
`Get-HDTMachineFact` reports — so a rule can point a machine at its own folder.

## Import expands the pack

Vendors ship drivers three ways and HDT unpacks all three, because MDT never
asked you to sort it out either.

| Source | What happens |
|---|---|
| A folder | copied in whole |
| A Dell `.cab` | `expand.exe -F:* <cab> <dest>` |
| An HP SoftPaq `.exe` | the installer is run with `/s /e /f"<dest>"` — unpack, not install |
| A `.zip` | expanded by the file system |

**The `.inf` count is taken afterwards, from the files on disk.** A vendor
installer's exit code is not evidence: several return `0` having written nothing.
If the expansion produces no `.inf` at all, the folder is removed again and the
command refuses, naming the archive.

**The pack keeps its own internal layout.** Dell's WinPE cab expands to
`winpe\x64\network` and `winpe\x64\storage`, so that is what you will see under
the folder you imported into. That is Dell's structure, not HDT's, and DISM's
`-Recurse` walks it.

## The catalog is the `.inf` files

There is no index document. `Get-HDTDriver` reads each `.inf` as it goes —
name, class, provider, version, date and every hardware id, through decorated
`[Manufacturer]` sections, `%TOKEN%` indirection out of `[Strings]`, and
UTF-16LE files.

An index beside the drivers would be a second answer to the same question, and
the two would disagree the first time somebody copied a folder in by hand.

**A file that will not parse is still a row.** It comes back named and otherwise
empty rather than throwing, because one malformed `.inf` in a vendor pack must
not empty the grid.

Selecting a driver folder in the console shows the folder's contents:

![The driver store](https://raw.githubusercontent.com/itamartz/HDT/main/docs/images/console-drivers.png)

## One driver's properties

Double-click a row.

![A driver's properties](https://raw.githubusercontent.com/itamartz/HDT/main/docs/images/driver-properties.png)

One tab, not two. Workbench put a tick box and a comment on **General** and
everything a technician came to read on **Details**, so the ordinary question —
which machine is this driver for — was always one tab away from the answer.

**The PnP ids are the point of the window.** They are what says which machine a
driver is for, and what a PnP match will one day rank.

There is no **Signed** field. A `.cat` sitting beside the `.inf` is not proof of
a valid signature — checking one means verifying the catalog against the file
hashes — and a field reading `yes` without doing that is worse than no field.

## Turning one driver off

**Enable this driver** leaves the driver on the share and takes it out of every
injection. That is the answer to one bad driver in a pack of ninety: you do not
have to split the pack, and you do not lose it.

```powershell
Set-HDTDriverState -Root 'C:\HDTLab\Share' -Path 'WinPE\Dell WinPE 11 x64\winpe\x64\network\e1d68x64.inf' -Enabled $false
```

`Control\driver-state.yaml` records **only the disabled ones**, and the document
is deleted when the last one is enabled again. A share with nothing turned off
carries no file, which is what makes "enabled" the state you get for free.

**It changes how DISM is called.** `Add-WindowsDriver -Recurse` takes a whole
folder and has no "except that one", so:

| The folder | What the build does |
|---|---|
| nothing disabled | one call, the folder whole, `-Recurse` |
| something disabled | one call per remaining `.inf` |
| everything disabled | no call at all |

Save on the properties window opens grey, lights when the box stops agreeing
with the share, and goes grey again with **Saved** beside it once the write
comes back.

## Selection profiles

A **selection profile** is a named set of share-relative folders, kept in
`Control\selection-profiles.yaml`.

It exists because one folder name cannot say *the Dell WinPE pack **and** the HP
one*, and a mixed floor needs both in the same boot image.

![Selection profiles](https://raw.githubusercontent.com/itamartz/HDT/main/docs/images/selection-profiles.png)

```yaml
schemaVersion: 1
profiles:
  - id: boot-critical
    name: Boot critical - Dell and HP
    include:
      - Drivers\WinPE\Dell WinPE 11 x64
      - Drivers\WinPE\HP WinPE 11 x64
```

Two profiles are **built in** and need no document at all:

| Id | Includes |
|---|---|
| `all-drivers` | `Drivers\` |
| `everything` | every content folder on the share |

So a share nobody has authored on still builds. `New`, `Rename` and `Delete` on
the window splice lines into the document rather than re-serialising it — your
comments about which HP pack is the G11 one survive a Save.

The tick-box tree is **tri-state**: a filled square means *some* of what is under
this folder is ticked. "Some of Drivers" and "all of Drivers" are a hundred
`.inf` files apart, and a two-state box could not tell you which you had.

**A profile can only include a folder that exists.** The tree is built from the
share, so there is nothing to tick that is not there.

## What the boot image uses

`bootImage.drivers:` names a **profile id**:

```yaml
bootImage:
  drivers: boot-critical
```

A share written before profiles existed names a folder instead, and still works
— `Resolve-HDTBootImageDriverPath` tries the profile first and falls back to
treating the value as a folder name. A value that is neither warns and injects
nothing; it never takes the build down.

These are the **boot image's** drivers: storage and network, so WinPE can see the
disk and reach the share. See [The Boot Image](The-Boot-Image).

## The right-click

| Row | Offers |
|---|---|
| **Drivers** | New Folder, Import Drivers |
| a driver folder | New Folder, Import Drivers, Delete Driver Folder |
| **Selection Profiles** | Selection Profiles |

**Delete Driver Folder** takes every driver under it and the `.sys` and `.cat`
files beside each one. It asks first, and it refuses the store itself — nothing
in the console can empty `Drivers\`.

## What is not built yet

* **`ApplyDrivers`** — nothing injects drivers into the **deployed OS** yet. This
  is boot-image only.
* **PnP match fallback** — the hardware ids are read; what is missing is ranking
  them for a machine that matches no folder.
* **The class filter** — MDT's "network and mass storage only" tick box. `Class=`
  is read out of every `.inf` already, but no control is drawn for it, because
  there is no command behind it and the console may not do anything the cmdlets
  cannot.

## Commands

| Command | Does |
|---|---|
| `New-HDTDriverFolder` | makes a folder, nested, in one call |
| `Import-HDTDriver` | copies or expands a vendor pack into one |
| `Remove-HDTDriverFolder` | removes a folder and everything under it |
| `Get-HDTDriver` | the drivers in the store, read out of the `.inf` files |
| `Set-HDTDriverState` | turns one driver on or off |
| `Get-HDTSelectionProfile` | the profiles on a share, built-ins included |
| `Expand-HDTSelectionProfile` | a profile id to the folders it names |
| `New-` / `Set-` / `Remove-HDTSelectionProfile` | author one |
| `Show-HDTSelectionProfileWindow` | the profiles window, without the console |
| `Show-HDTDriverWindow` | one driver's properties, without the console |
