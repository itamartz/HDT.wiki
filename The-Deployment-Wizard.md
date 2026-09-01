# The Deployment Wizard

The screens a technician sees in WinPE, before the task sequence starts. MDT's
LiteTouch wizard, rebuilt: MDT held its panes in
`DeployWiz_Definition_ENU.xml`, one `<Pane id= reference= />` per screen with a
`<Condition>` deciding whether it appeared. HDT holds the same list in
`Scripts\UI\wizard.yaml` on the share, with the condition narrowed to the thing
every MDT condition actually tested — a `Skip` variable.

**It lives on the share, not in the toolkit.** A page is markup you can edit,
beside a definition file you can reorder, and neither is inside the module. That
is deliberate: an administrator changes a screen without touching HDT.

## Where it runs, and when

`startnet.cmd` starts the engine, which does its work in MDT's order — connect
to the share, gather the machine's facts, resolve the rules, **then** ask:

| | |
|---|---|
| 1 | the **Welcome screen**, if this boot image was built to show it — network, share, credentials. A different thing; see [below](#the-welcome-screen-is-not-this-wizard). |
| 2 | connect to the share, gather, resolve `rules.yaml` |
| 3 | **this wizard**, if the share declares pages and any are left to ask |
| 4 | resolve again, with the technician's answers as a source |
| 5 | the task sequence runs |

The wizard exists to collect what the rules could not supply, so it runs after
them — and its answers **outrank** them, because a technician standing at the
machine outranks a guess. In the precedence list on **[Rules](Rules)** the
wizard is source 3, above `rules.yaml` at 4.

The answers are not patched into the resolved set. They go back through the
resolver as the `Wizard` source, so a typed name beats the rule that guessed
one, a rule still wins where a box was left empty, and provenance says which
happened for every variable. That is what the sequence then reads:
`%HDTComputerName%` in a step is the technician's answer or the rule's, and
`HDT.jsonl` says which.

**A resumed leg asks nobody anything.** After the reboot into the full OS the
answers are already in the state document, and asking again would overwrite a
technician's answers with a second set — or, on the capture boot of a reference
build, stop the machine at a screen waiting for somebody who went home.

## The pages that ship

Seven, in this order. Each is one `.xaml` file in `Scripts\UI\` named by
`wizard.yaml`.

| Page | Asks | Sets | Skip variable |
|---|---|---|---|
| **Task sequence** | which sequence this machine gets, listed from `TaskSequences\` on the share | `HDTTaskSequenceID` | `HDTSkipTaskSequence` |
| **Computer details** | the name, and whether it joins a domain or a workgroup | `HDTComputerName`, `HDTJoinDomain`, `HDTMachineObjectOU`, `HDTJoinWorkgroup`, `HDTDomainAdmin`, `HDTDomainAdminDomain`, `HDTDomainAdminPassword` | `HDTSkipComputerName` |
| **Locale and time** | what the deployed machine speaks, types and reads the clock in | `HDTUILanguage`, `HDTUserLocale`, `HDTKeyboardLocale`, `HDTTimeZone` | `HDTSkipLocaleSelection` |
| **Applications** | which applications to install, ticked from the catalog published on the share | `HDTApplications` | `HDTSkipApplications` |
| **BitLocker** | whether the disk is encrypted, how it unlocks, where the recovery key goes | `HDTEnableBitLocker`, `HDTBitLockerProtector`, `HDTBitLockerEscrow`, `HDTBitLockerPin`, `HDTBitLockerStartupKey` | `HDTSkipBitLocker` |
| **Administrator password** | the local Administrator password for the machine being built | `HDTAdminPassword` | `HDTSkipAdminPassword` |
| **Summary** | nothing — it confirms, and it teaches | — | `HDTSkipSummary` |

Four of them are filled in before the technician types anything:

* **Task sequence** lists the folders under `TaskSequences\` that actually hold
  a `sequence.yaml` — never a hand-typed list. A document that will not parse is
  left out **and named in the log**, because dropping it in silence leaves "why
  is mine not in the list?" with no answer anywhere. **Nothing is preselected**
  unless a rule chose it, and the page will not move on until something is
  picked. That is MDT's Task Sequence pane, and it is not a style choice: the
  picker used to open on its first row, the host recorded that as a seed, and a
  technician who accepted the highlighted row answered nothing at all.
* **Computer details** shows what `rules.yaml`'s naming convention resolved to,
  falling back to the serial and then to the machine's current name. The
  15-character NetBIOS verdict is logged, so a rule that builds a 16-character
  name is a rule somebody can find and fix.
* **Applications** reads the share's `Applications\` catalog and preticks
  whatever `HDTApplications` already resolved to.
* **Every other box** is seeded from the resolved variables, so a share whose
  `rules.yaml` has already answered a question does not show a blank box asking
  it again.

Seeding does not cost the provenance. The host remembers what it put in a box,
and a value that comes back untouched is dropped — so a rule shown to the
technician stays a rule in the report rather than becoming an answer nobody
typed.

**One unreadable document never costs the technician the whole screen.** A
sequence that will not parse, an `HDTTaskSequenceID` naming something the share
does not carry, an `app.yaml` that is broken — each is a warning in the log and
the wizard still opens.

### The Summary page teaches

It carries four facts per row rather than one — what the page asked, what was
chosen, **which variable holds it**, and **which variable hides that page** —
and then renders those rows as a `rules.yaml` block ready to paste:

```yaml
# Paste into rules.yaml on the deployment share.
#
# This hides every wizard page. The WELCOME screen is not here:
# it runs before the share is reachable, so it is set instead in
# bootstrap.json inside the boot image (HDTSkipWelcome, or build
# with a credential and without -PromptForCredential).
schemaVersion: 1
rules:
  - name: Unattended
    set:
      HDTComputerName: WS-0001
      HDTTaskSequenceID: WIN11
      HDTSkipWizard: true
      HDTSkipTaskSequence: true
      HDTSkipComputerName: true
```

Drive the wizard by hand once and you leave with the file that means you never
have to again. A value nobody chose is **omitted rather than written empty** — a
rule that sets a variable to nothing still *resolves* it, so every later rule
that would have supplied a real value is skipped. Secrets are never in the
snippet; they are listed above it as values collected at deployment time.

## `wizard.yaml`

Validated against `schemas/wizard.schema.json` and `Assert-HDTWizardDocument`.
Both refuse unknown keys, so a key neither knows about is a typo you find at
import rather than a page that silently does nothing.

```yaml
schemaVersion: 1
title: Hephaestus Deployment Toolkit

pages:
  - id: ComputerDetail
    title: Computer details            # what the rail shows; the id if omitted
    heading: Name this computer
    subheading: The name it will carry after deployment, and what it joins.
    reference: ComputerDetail.xaml     # relative to Scripts\UI, always .xaml
    skip: HDTSkipComputerName
    validate:
      control: HDTComputerNameBox
      rule: ComputerName
    collect:
      - control: HDTComputerNameBox
        variable: HDTComputerName
      - control: HDTJoinWorkgroupBox
        variable: HDTJoinWorkgroup
        optional: true
```

| Key | What it does |
|---|---|
| `id` | stable, and what the skip variable is named after — MDT's `Pane id=` |
| `reference` | the page's markup, **relative to `Scripts\UI`**. Never rooted, never containing `..`, always `.xaml` — a definition file is authored content on a share and must not be able to name a path outside it |
| `skip` | the variable that hides this page. Omitted, the page can only be hidden by `HDTSkipWizard` |
| `validate` | a control judged as it is typed. `rule` is one of `ComputerName`, `AdminPassword`, `TaskSequence` — a name the engine does not implement is **refused, not ignored**, because a control that silently never validates looks like a wizard that accepts anything |
| `collect` | one entry per variable the page fills |
| `summary` | marks the summary page and names the control the snippet is rendered into |

Inside a `collect` entry:

| Key | What it does |
|---|---|
| `control` | the `x:Name` on the page |
| `variable` | where the value goes. Always `HDT`-prefixed — a document on a share must not be able to set anything else |
| `property` | `Text` (default), `SelectedValue`, `Password` or `IsChecked` |
| `optional` | the skip check does not demand this one — for a page with two mutually exclusive halves, like a domain **or** a workgroup |
| `isSecret` | never shown on the summary, never written into the snippet |
| `select` | `one` (default) reads the named property. `many` reads every row of a list and joins the ticked ids, which is what the Applications page needs |
| `split` / `splitVariable` / `splitDefaultFrom` | turns one typed value into two — `CORP\svc-hdt-join` becomes an account and its domain, and a bare account belongs to the domain being joined |

**A share with no `wizard.yaml` has no wizard.** That is not a failure mode, it
is the property the design hangs off: every image built before the wizard existed
deploys with nobody present, exactly as it did. An empty `pages:` list means the
same. A site turns the wizard **on** by authoring pages — never by remembering to
turn it off.

## How a page is rendered and read

One window, opened once, with the page inside it swapped in place — not a dialog
per page, which would flicker and lose wherever the technician dragged it. A rail
down the left, the current page to the right, **Back / Next / Cancel / Open CMD**
along the bottom. On the last page Next says **Deploy**.

| Command | Owns |
|---|---|
| `Import-HDTWizardDocument` | reads `Scripts\UI\wizard.yaml` off the share and validates it |
| `Get-HDTWizardPage` | which pages are still to be asked, given the resolved variables |
| `Get-HDTWizardSeed` | what the rules already answered, put in the boxes before anybody types |
| `Get-HDTWizardSequence` | the task sequence picker's rows, read from `TaskSequences\` |
| `Get-HDTWizardComputerName` | what the name box says, and whether that name can be used |
| `Get-HDTWizardApplication` | the catalog rows the Applications page ticks |
| `Get-HDTWizardSelection` | what a column of tick boxes answers with |
| `Get-HDTWizardFocus` | which control the cursor belongs in when a page opens |
| `Show-HDTWizardShell` | shows the shell and drives it across every page; refuses a missing or half-written page **before the first one is shown** |
| `Step-HDTWizardPage` | the navigator — which page is current, what the rail shows, whether Back is available, what Next says |
| `Test-HDTWizardAnswerChanged` | whether what came out of a box is an answer or a rule being shown back |
| `Get-HDTWizardSummary` | the summary rows and the paste-ready snippet |
| `Start-HDTWizardDeployment` | turns the answer into the variable set the engine runs on, or into a refusal |
| `New-HDTWizardHost` | the WPF adapter — loads the markup, applies fields by name, wires the buttons, shows the window |

The split is the point. Everything decidable is in a command Pester can reach
with no display and no boot image; the host is plumbing. That rule was learned
the hard way — the host once read the network, decided what belonged in each
box and swallowed every failure, and the first time it was really executed it
crashed, in WinPE, on a bench, with a technician watching.

**Every page is checked before the first one is shown.** A missing `.xaml`, or
one that will not parse, is refused by name while somebody can still read the
message — not two clicks into a deployment on a machine whose console has been
hidden to put this window on screen.

**A dismissed window is a Cancel**, and so is anything that is not exactly
`Next`, `Cancel` or `CommandPrompt`. Next leads to a task sequence that
partitions a disk, and the allow-list is held twice — once in the shell and once
in `Start-HDTWizardDeployment` — because that is the last gate before a disk is
wiped.

### F8

**F8 opens a command prompt on top of the wizard, and the wizard stays up.**
That is MDT's "Enable command support (testing only)", which nothing in WinPE
provides on its own. The technician closes the prompt and is still on the same
page with everything they had typed — a key that ended the deployment would be a
trap.

The **Open CMD** button is the other thing: the window closes, the deployment
does not start, and the technician is left at a prompt.

F8 is wired the same way on the progress and failure windows, so it works
wherever a deployment has got to. It is on `PreviewKeyDown` on the window rather
than on a control, because a technician who needs a prompt is usually halfway
through typing in a box.

## Skips — the part worth getting right

**A skip variable hides a page. A value does not.**

This is the thing to read twice, because the obvious guess is wrong. Setting
`HDTComputerName` in `rules.yaml` does **not** hide the Computer details page.
`HDTSkipComputerName` does. A prefilled page a technician *confirms* is a real
workflow, and a guessed name is precisely the one worth confirming. MDT decides
the same way, from `SkipComputerName`.

So a fully-populated `rules.yaml` still shows every page — filled in. To get no
wizard at all you set the skips as well, which is exactly what the Summary
page's snippet gives you.

| To hide | Set |
|---|---|
| everything | `HDTSkipWizard: true` |
| one page | that page's `skip:` variable — `HDTSkipTaskSequence`, `HDTSkipComputerName`, `HDTSkipLocaleSelection`, `HDTSkipApplications`, `HDTSkipBitLocker`, `HDTSkipAdminPassword`, `HDTSkipSummary` |

Truth is read loosely on purpose: a real boolean from `rules.yaml`, or `true`,
`yes`, `1` or `on` as text from a command line, a machine override or a
hand-edited file. A skip that silently failed to apply because it arrived as
text is a wizard appearing on a machine nobody is standing at.

Skips are ordinary variables, so they resolve from any of the five sources —
including `Control\machines\<UUID>.yaml`, which is how one awkward model keeps a
page the rest of the estate skips.

### A skipped page whose value is missing is an error, not a prompt

If you hide a page and nothing supplies what it would have collected, the
deployment **refuses to start**, naming both the variable and the rule that
skipped the page:

```
the wizard page 'ComputerDetail' is skipped by HDTSkipWizard, but nothing
supplies HDTComputerName. A skipped page whose value is still missing is an
error rather than a prompt (DESIGN 11.2) - set HDTComputerName in rules.yaml,
or in Control\machines\<UUID>.yaml for this machine, or stop skipping the page.
```

Showing the page anyway would produce a deployment nobody can reproduce;
inventing a value would produce a machine nobody named. `HDTSkipWizard` is the
blunt instrument and so the commonest way to hit this — it hides pages you may
not have realised collected anything.

Three things are exempt, and each for a reason:

| Exempt | Why |
|---|---|
| an `isSecret` value | `HDTDomainAdminPassword` is deliberately never written into `rules.yaml`, so demanding it would make that page impossible to skip |
| an `optional` value | a page with two mutually exclusive halves needs only the half the machine is getting — a workgroup machine must not be made to supply a domain, an OU and a join account it will never use |
| a `select: many` value | for a list, **present-but-empty is an answer**. `HDTApplications: []` — the correct, explicit "install nothing" — is a decision somebody made |

### The Welcome screen is not this wizard

`Get-HDTWizardSkip` has a similar name and governs something else: the screen
that appears **before** the share is reachable, which configures the network and
collects the credential.

Its four skips cannot live in `rules.yaml`, because `rules.yaml` is on the
share, and a rule on the share cannot be read until after the screen meant to
skip it has already done its job. They live in `bootstrap.json` inside the boot
image, set from `skip:` in `workspace.yaml` before you build it:

| Setting | Default | |
|---|---|---|
| `welcome` | **skipped**, unless the image was built with `-PromptForCredential` | the unattended path is the default, not the exception |
| `staticIp` | shown | a machine whose network is wrong is the commonest reason a technician is looking at this screen |
| `deployRoot` | shown, prefilled | inferring it away is fine right up until the prefilled share is the unreachable one |
| `credential` | shown | which account this machine deploys as is the fact a technician most wants to confirm before pressing Next |

MDT split these the same way — `SkipBDDWelcome` in `Bootstrap.ini` inside the
boot image, every other `Skip*` in `CustomSettings.ini` on the share.

**A boot with no bootstrap document skips the Welcome screen**, because failing
towards the unattended path is the safe direction: the deployment either
proceeds or fails loudly, rather than sitting on a screen in a room nobody is
in.

## Seeding a share — and the trap in it

`New-HDTWorkspace` copies **the whole `Templates\Wizard\` directory** out of the
module into the new share's `Scripts\UI\`. Not a list of filenames written down
somewhere — the directory, so a page added to the product reaches every share
created afterwards without anyone maintaining a list.

The return value says what it wrote:

```powershell
$share = New-HDTWorkspace -Path 'D:\DeploymentShare' -Id 'CONTOSO' `
    -Name 'Contoso deployment share' -DeployRoot '\\DEPLOY01\DeploymentShare'

$share.WizardPage
```

### An existing share is never written over — and that is the trap

**A file that is already in `Scripts\UI\` is skipped.** Deliberately: those files
are somebody's edits, and DESIGN 11.2 puts the wizard on the share precisely so
they can be edited.

The consequence catches people out:

> **A page added to HDT after your share was created does not reach it — and
> rebuilding the boot image does not fix that.** The pages live on the share.
> The boot image carries the shell, the theme and the engine; it carries no
> pages. So a share created before the BitLocker page existed goes on deploying
> without one, against a toolkit that has shipped it for months, and nothing
> anywhere says so.

The same is true of `wizard.yaml` itself. Your share keeps its own copy, so a
page HDT added is not in your list even if the `.xaml` is sitting beside it.

**What to do about it.** Compare, then splice:

```powershell
# What this version of HDT ships
$template = Join-Path (Split-Path (Get-Module Hephaestus).Path) 'Templates\Wizard'
Get-ChildItem $template -File | Select-Object -ExpandProperty Name

# What your share has
Get-ChildItem 'D:\DeploymentShare\Scripts\UI' -File | Select-Object -ExpandProperty Name
```

Copy across any `.xaml` your share is missing. Then open **both** `wizard.yaml`
files and **add the missing `pages:` entry to yours by hand** — do not replace
the file. The rest of it is your edits: your page order, your headings, any page
you removed on purpose. Replacing it to gain one page silently reverts all of
that.

Put the new page where it belongs in the order rather than at the end. The rail
is the deployment's order, and Administrator password is last before the Summary
on purpose — it is the answer to give with the machine already decided, not the
first thing a technician meets.

## Editing a page

The markup is ordinary WPF. What the engine needs from it is only that the
`x:Name` on a control matches the `control:` in `wizard.yaml` — a name that does
not match is a box that silently stays empty, and the shipped names are asserted
against the shipped markup by the test suite.

`HDTTheme.xaml` supplies the styles, so a page you add inherits the look without
declaring one.

Two things to know before you change a page:

* **A control the definition does not name is decoration.** Adding a text box
  does not collect it; add a `collect:` entry too.
* **The password boxes have a reveal eye**, wired by the host from the naming
  convention — `HDTAdminPasswordBox`, `HDTAdminPasswordRevealBox` and
  `HDTAdminPasswordRevealToggle`. Follow the same three names and it works with
  no engine change.

## What it does not do yet

Named here rather than discovered on a bench:

* **The domain page now feeds a step, and there is one thing to know about it.**
  All six variables the Computer details page collects are read by the
  `JoinDomain` step, which the shipped client sequence runs in State Restore.
  The catch is the password: a secret is redacted out of the checkpoint, and the
  leg after the restart into Windows rehydrates its variables from that
  checkpoint — so by the time the step runs, a password typed into the wizard
  has become `(set, not shown)`. **The step refuses rather than trying it**, and
  it is right to: one wrong-password attempt per machine would lock out the
  account that joins every machine you own. An unattended domain join therefore
  needs `HDTDomainAdminPassword` set in the leg that runs the step — a
  `SetVariable` step in the same group is the way to do it today. The durable
  answer is a secret store that survives a reboot, which is designed and not
  built.
* **Domain join has never been tried against a real domain controller.** There
  is none in the lab HDT is built in, so the step is verified against a fake
  only. The same caveat is on **[Home](Home)**.
* **The seven-page shell has no end-to-end proof on real hardware.** The wizard
  E2E covers the **Welcome screen** on two boot images — the technician path and
  the unattended one — because the unattended default is the regression worth
  guarding. The pages themselves are covered by unit and contract tests against
  fakes, and have been driven in WinPE by hand, but "a fully-skipped wizard
  deploys with nobody present" is proven for a share that declares **no**
  `wizard.yaml`, not for one that declares pages and skips them all. If you are
  moving a site to fully unattended, prove it on a machine you can afford to
  rebuild.
* **No per-page condition beyond the skip variable.** MDT's `<Condition>` could
  hold an expression; `skip:` is one variable name, tested for truth.
* **The Summary page has no table.** It is the snippet; `summary.rowControl` is
  still accepted so an older share validates, and a site that wants a table back
  can declare the control and bind it without the engine changing.

## See also

* **[Rules](Rules)** — where the variables the wizard prefills come from, and
  where the skips go
* **[Task Sequences](Task-Sequences)** — what the sequence does with the answers
* **[The Boot Image](The-Boot-Image)** — the shell, the theme and the Welcome
  screen's skips, which are baked in rather than read from the share
* **[Troubleshooting](Troubleshooting)** — when the wizard is not the screen you
  expected
