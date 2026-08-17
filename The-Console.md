# The Console

```powershell
.\src\Hephaestus\Start-HDTConsole.ps1 'C:\HDTLab\Share'
.\src\Hephaestus\Start-HDTConsole.ps1 'C:\HDTLab\Share' '\\OTHER\HDTShare' -Theme Dark
```

Deployment Workbench, by another name: a tree of shares on the left, the thing
you selected on the right.

## The rule the console is built to

**The window may not do anything the cmdlets cannot.** A control with nothing
behind it is absent rather than greyed out, and a contract test fails the build
if a named button exists that no engine code mentions.

That has a visible consequence: the Welcome-screen **Skip** settings are in
`workspace.yaml` and not on any window, because no command sets them. When a
command arrives, the control does.

The other half of the rule is that **every row shows the call it would run**. The
box along the bottom is not decoration — it prints the exact command, so you
learn the automation surface by clicking, and you can paste it into a script.

## The windows

| Window | Opens on | Edits |
|---|---|---|
| Console | the share | the tree — shares, sequences, images, applications, drivers, monitoring |
| Windows PE | the boot image node | `workspace.yaml`'s `bootImage` block |
| Task sequence editor | a sequence | `sequence.yaml` — steps, groups, conditions, properties |
| New Task Sequence | right-click **Task Sequences** | creates a sequence from a template |
| Partition properties | a partition row in a DiskPartition step | that partition |
| Build progress | **Update Boot Image** | nothing — it watches |

## Save is not Update

**Save** writes `workspace.yaml` and is instant. **Update Boot Image** runs
`Update-HDTBootImage`, which mounts a WIM, injects, exports and builds an ISO,
and takes minutes. MDT splits them the same way, and for the same reason: fixing
a typo in the image name should not cost two and a half minutes.

## Editing YAML by hand is fine

Every window edits the same documents you would edit in an editor, and it
**splices lines** rather than re-serialising — so your comments survive a Save.
That is deliberate: `sequence.yaml` and `rules.yaml` are meant to be read,
commented, diffed and committed.

## The right-click

Only one row has a context menu: **Task Sequences**, which offers *New Task
Sequence*. Right-click does not select in a WPF tree, so a menu on every row
would act on whatever was last left-clicked — and this one writes a file into a
share.
