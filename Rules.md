# Rules

`rules.yaml` at the root of the share is HDT's `CustomSettings.ini`.

```yaml
schemaVersion: 1
rules:
  - name: Lab subnet
    when: { HDTDefaultGateway: "10.20.30.1" }
    set:
      HDTJoinDomain: lab.contoso.com
      HDTTaskSequenceID: LAB-CLIENT

  - name: Latitude naming
    when: { HDTModel: "Latitude*", HDTIsLaptop: true }
    set:
      HDTComputerName: "LT-%HDTSerialNumber%"

  - name: Scripted name for laptops
    when: { HDTIsLaptop: true }
    setFrom: Scripts\Get-ComputerName.ps1

  - name: Fallback                     # MDT's [Default]
    set:
      HDTComputerName: "PC-%HDTSerialNumber%"
      HDTTimeZone: "Israel Standard Time"
```

## Coming from CustomSettings.ini

| MDT | HDT |
|---|---|
| `[Settings] Priority=ByModel,Default` | rule **order** — the file is walked top to bottom |
| `[LabSubnet]`, `[Default]` sections | `- name:` rules, each with an optional `when:` |
| `Subsection=`, `%Model%` matching | `when: { HDTModel: "Latitude*", HDTIsLaptop: true }` — multi-key, wildcards, typed |
| `UserExit=` | `setFrom: Scripts\Get-ComputerName.ps1` |
| `#Left(...)#` and VBScript between hashes | the same hashes, six functions and no evaluator — see [Expressions](#expressions) |
| `[Default]` at the end | the last rule, with no `when:` |
| database rules | not built |

**First match wins per variable.** A `set:` only applies if that variable is not
already resolved, so the rules below act as fallbacks for the ones above — MDT's
Priority semantics without a separate Priority line to keep in sync.

## Writing a rule

* `when:` is optional; a rule without one always matches. Put those at the
  **bottom**, or they win over every specific rule beneath them.
* Exactly one of `set:` or `setFrom:` is required — a rule that decides nothing
  is refused rather than ignored.
* Values are scalars or lists. A nested mapping is not a condition language, and
  HDT deliberately has not got one.

## Expressions

A value may call a function between hashes, and the call is replaced by its
result:

```yaml
set:
  HDTComputerName: '#Left(PC-%HDTSerialNumber%, 15)#'
```

The hashes and the names are CustomSettings.ini's, so a line carried over from an
existing deployment reads the same. Six functions, and no seventh:

| | Takes | Does |
|---|---|---|
| `#Left(text, n)#` | 2 | the first *n* characters |
| `#Right(text, n)#` | 2 | the last *n* |
| `#Mid(text, start, n)#` | 3 | *n* characters from *start* |
| `#UCase(text)#` | 1 | upper case |
| `#LCase(text)#` | 1 | lower case |
| `#Trim(text)#` | 1 | leading and trailing whitespace off |

`Left` is the one that earns its place. **Windows Setup silently ignores a
`ComputerName` longer than fifteen characters** and names the machine itself, and
a serial number is routinely longer than that. HDT refuses such a name loudly,
which is better — but refusing without offering a way to shorten one left an
administrator writing a script to take a substring.

**They run after `%Var%`**, so what `Left` receives is the expanded text and
`#Left(PC-%HDTSerialNumber%, 15)#` does what somebody moving from
CustomSettings.ini expects.

**This is a closed set, not an evaluator.** MDT runs VBScript between those
hashes; HDT runs six functions. A rules file is a document somebody is *handed* —
by a colleague, by a vendor, in a support ticket — and one that can run arbitrary
code can do anything the deployment account can. Real logic already has a home:
`setFrom:` names a script.

**Nothing is ever silently emptied.** An unknown function, the wrong number of
arguments, a length that is not a number — each is a refusal naming what was
written and what is available. A hash on its own is left alone, so `#3` in a bay
number and a colour in a template pass through untouched.

## Variable names

Any name matching `HDT[A-Za-z0-9_]*` — you are not limited to the ones HDT
knows:

```yaml
set:
  HDTCostCentre: "FIN-4021"
  HDTAppList: [ Office, Reader, VpnClient ]
```

Two refusals, both at import so you find them in the editor:

* **`_HDT*` is engine-owned** — `_HDTRunId`, `_HDTPhase`, `_HDTStepName` and
  friends are set by the engine and cannot be assigned.
* **No `HDT` prefix, no variable.** `CostCentre: FIN-4021` is refused by name.
  MDT let a mistyped `Priority` look meaningful while doing nothing.

## Where a value can come from

Five sources, highest first:

1. the command line (`-SequenceId`)
2. the per-machine override in `Control\machines\`
3. the deployment wizard, if the share declares pages
4. `rules.yaml`
5. the sequence's own `variables:` block

Every value records **provenance** — which source and which rule set it — so
"why is this machine called that" has an answer:

The engine writes one `var.resolve` record per variable into the run's
`HDT.jsonl`, carrying the source and the rule that set it. That is what the
console's monitoring view and `ConvertTo-HDTReport` both read.

```powershell
Get-HDTVariableMap | Format-Table HDTName, MdtName, Origin
```

`Get-HDTVariableMap` is also the MDT translation table: `Model` → `HDTModel`,
`TimeZoneName` → `HDTTimeZone`, `OSDComputerName` → `HDTComputerName`, and so on.

## The facts a machine reports

`Gather` publishes twenty, read from CIM, the environment and the registry:

`HDTMake` `HDTModel` `HDTProduct` `HDTSerialNumber` `HDTUUID` `HDTSystemSKU`
`HDTMemory` `HDTArchitecture` `HDTTPMVersion` `HDTIsDesktop` `HDTIsLaptop`
`HDTIsServer` `HDTIsVM` `HDTMacAddress` `HDTIPAddress` `HDTDefaultGateway`
`HDTIsUEFI` `HDTSecureBootEnabled` `HDTDeploymentType` `HDTDeploymentStart`

```powershell
Get-HDTMachineFact -CimProvider (New-HDTCimProvider) `
    -RegistryService (New-HDTRegistryService) `
    -EnvironmentProvider (New-HDTEnvironmentProvider)
```

The three services are handed in rather than reached for. Engine code never
touches hardware directly — which is what lets the whole of it run under test
against hand-written fakes.
