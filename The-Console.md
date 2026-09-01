# The Console

```powershell
Start-HDTConsole -Detach 'D:\DeploymentShare'
Start-HDTConsole -Detach 'D:\DeploymentShare' '\\DEPLOY02\DeploymentShare' -Theme Dark
Start-HDTConsole -Detach          # the shares it was last closed on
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
| New Deployment Share | right-click **Deployment Shares** | creates the share and publishes it over SMB |
| New Task Sequence | right-click **Task Sequences** | creates a sequence from a template |
| Import Operating System | right-click **Operating Systems** | registers a `.wim` or `.ffu` |
| New Application | right-click **Applications** | copies a source folder and writes `app.yaml` |
| Depends On | right-click an application | which applications must install first |
| Detection | right-click an application | how the engine knows it is already installed |
| Import Drivers | right-click **Drivers** or a driver folder | expands a vendor pack into the store |
| Driver properties | double-click a row in the driver grid | `Control\driver-state.yaml` — the Enable tick box |
| Selection Profiles | right-click **Selection Profiles** | `Control\selection-profiles.yaml` — which folders a profile names |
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

Right-click does not select in a WPF tree, so a menu that opened everywhere
would act on whatever was last left-clicked — and these menus write files into a
share. The console selects the row under the pointer first, and **a row with
nothing to offer opens no menu at all**.

| Row | Offers |
|---|---|
| Deployment Shares | New Deployment Share, Open Deployment Share |
| a share | Close Deployment Share |
| Applications | New Application, New Folder |
| an application | Remove Application, Depends On, Detection, Move to Folder |
| Operating Systems | Import Operating System, New Folder |
| an operating system | Remove Operating System, Move to Folder |
| Task Sequences | New Task Sequence, New Folder |
| a task sequence | Remove Task Sequence, Move to Folder |
| Drivers | New Folder, Import Drivers |
| a driver folder | New Folder, Import Drivers, Delete Driver Folder |
| Selection Profiles | Selection Profiles |
| a monitored run | Clear Run |
| a folder | New Folder, Delete Folder |

**Clear Run is on the run, never on the Monitoring node.** Clearing one row and
clearing every run on the share are different actions, and an item that means
whichever row the mouse happened to be over is not a delete this console
offers.

## Shares are made, opened and closed here

**New Deployment Share** writes the folder tree, publishes it over SMB, and
derives the deploy root from the share name — `\\<server>\<share>$`. A machine
NAME rather than an address, because an address is a lease that moves and this
value is baked into the boot image; the box is filled in for you and stays
typeable, because a file server behind a namespace or a CNAME is reached by
something the dialog cannot work out.

Publishing needs elevation. The page says so before anything is typed, rather
than failing after the folder has been written — and **Create** still works
without it, leaving you a share to publish yourself.

A new share arrives with the **seven wizard pages** in `Scripts\UI\`, so it can
ask a technician for a computer name on its first deployment. A share with no
`wizard.yaml` asks nothing and waits for nobody — and an **existing** share is
never written over, so a page added to HDT later does not reach it. See
**[The Deployment Wizard](The-Deployment-Wizard)**.

**Open Deployment Share** adds one that already exists — a folder with no
`workspace.yaml` is refused by name, and so is one already open. **Close** takes
a share out of the window and touches not a byte of it, which is why it is not
called Remove: that word, on the other rows, deletes folders.

The open shares are remembered between sessions, beside the window size, so
`Start-HDTConsole` with no path comes back to them.

## Folders

Task sequences, operating systems and applications can each be filed into
folders, nested as deep as you like. **HDT's folders are labels on the
documents**, not real directories: the folder a sequence sat in would otherwise
be part of the path the engine resolves its id from, so moving one between
folders would break every rule, boot image and half-finished deployment naming
it. Nothing moves on disk, and the engine never sees them.

A folder with nothing in it is remembered in `workspace.yaml`, which is what
lets you make one before you have anything to put in it. Deleting one is refused
while anything is still filed there — the folder would be drawn again from the
documents, so the delete would appear to do nothing.

## Two fields that are picked rather than typed

An application's **Depends On** offers the applications on this share and
refuses any choice that would close a dependency loop, naming the loop. A
misspelled id is not caught until a deployment runs, and then
`Resolve-HDTApplicationOrder` refuses the whole plan rather than that one
application.

**Detection** asks which kind of rule — an MSI product code, a file, a registry
key, a script — and then only the keys that kind takes. "No rule" is a choice on
that list, not an empty box: an application with no detection installs every
time, which is a decision somebody makes.

## Monitoring

MDT's Monitoring node, without its web service and without its SQL. The engine
writes one small heartbeat per running deployment into `Logs\_active\` on the
share; the console tails that directory on a timer, so a machine appears within
seconds of starting and its row moves as it works. Nothing is installed for
this, and nothing listens on a port.

Every run carries a **Health**, and the states the engine can report are kept
apart rather than flattened into "done":

| Health | What it means |
|---|---|
| **Live** | running, and it spoke within the stale window |
| **Rebooting** | waiting to restart, and it will carry on afterwards |
| **Finished** | the sequence succeeded |
| **Failed** | it did not — the row is drawn as an error, like everything else that is wrong |
| **Stalled** | it claims to be working and has said nothing for 20 minutes |
| **Unreadable** | the heartbeat parsed but carried no timestamp anybody can read |

**A verdict is never aged; a claim always is.** Succeeded and Failed are final,
so they never decay into Stalled — a completed heartbeat is not a heartbeat that
stopped, and ageing one into a red row teaches a technician to ignore red.
Running and Rebooting both *claim* something is still happening, so silence past
the stale window means the claim is what went wrong. A machine that rebooted and
never came back is exactly the failure this node exists for.

**Last heartbeat is a time, not an age.** The age is already on the tree row;
the field carries local wall-clock time, because that is what gets written into
a ticket or lined up against a log.

Nothing syncs a clock in WinPE, so a machine can report a moment hours ahead of
the console. The **age** clamps to zero for that, deliberately — "in 8 hours"
helps nobody decide whether a machine is alive — but the **time** is shown
exactly as claimed. That disagreement with your own clock is the only thing on
this screen that makes the skew visible, and it has cost an afternoon before now.

### Clearing a run

Nothing ever removed a heartbeat, so a share that had built fifty machines drew
fifty rows with the live one somewhere among them. **Clear Run** takes one off.

It is the one deletable thing on a share that breaks nothing: no task sequence
reads a heartbeat, no boot image names one, no rule resolves from one. So the
dialog does not borrow the "this cannot be undone" sentence the real removals
carry — it says the deployment itself is unaffected, and that a run still in
progress reappears when the engine writes its next step.

```powershell
Remove-HDTMonitorRun -Root 'D:\DeploymentShare' -RunId 'run-20260827-191455'
```

A run id is a file name and nothing else. A separator, a `..`, a rooted path or
a wildcard is refused rather than normalised; the composed path is re-checked
against `Logs\_active` after normalisation; and one file is deleted — not
recursively, by a path the command built itself.
