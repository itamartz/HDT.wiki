# Troubleshooting

## Where the evidence is

| File | What it holds |
|---|---|
| `Logs\<run>\HDT.log` | the human-readable master log |
| `Logs\<run>\HDT.jsonl` | the same run as structured records — one JSON object per line |
| `Logs\<run>\RESULT.json` | how the run ended, written **before** the machine powers off |
| `X:\HDT\RESULT.json` | the fallback copy, on a RAM disk that is about to disappear |

The share's copy is the record. `X:` is not — it is gone the moment the machine
ends.

```powershell
ConvertTo-HDTReport -JsonlPath 'D:\DeploymentShare\Logs\<run>\HDT.jsonl' -Path .\run.html
```

Running deployments are a directory of their own: one small heartbeat per machine
under `Logs\_active\`. The console's **Monitoring** node tails it; nothing else
reads it, and nothing listens on a port.

The console's monitoring view tails the same files and marks a run stale when
nothing has been written for a while — which is what a machine that died mid-step
looks like from here.

## The machine boots and shows the Welcome screen

It has no usable address. That screen is deliberate: a static address typed there
is applied through WMI and the deployment retried, rather than the run failing
with nobody able to intervene.

If it should have had one, check the boot image carries the NIC driver:
`bootImage.drivers` names a folder under `Drivers\`, and a *typed* group name
that does not exist builds an image with **no** drivers in it — warned about at
build time and discovered on a bench.

## The machine gets no address at all on an 802.1X port

That is what [Certificates](Certificates) is for. Symptom and cause look
identical to a broken share until you know.

## "the WinPE answer file ... is named in workspace.yaml and is not at ..."

`Update-HDTBootImage` refuses missing files **before it mounts**, because failing
after the mount costs a mount, a discard and the minutes both take to say
something that was knowable beforehand. The same is true of a named certificate
and of a `.pfx` with no stored password.

## A step ran that should not have, or did not run that should have

Conditions treat an unresolved variable as **false** and report the name. Read
the log for the variable that was missing, then:

```powershell
Test-HDTTaskSequence -Sequence (Import-HDTSequenceDocument `
    -Path 'D:\DeploymentShare\TaskSequences\WIN11\sequence.yaml')
```

Then read the run's `var.resolve` records, which name the source and the rule
that set each value. That answers "why is this machine called that" without
guessing.

## The Sysprep step failed but sysprep itself returned 0

That is the step doing its job. `sysprep /generalize` returns `0` having declined
to generalise, and HDT fails the step because it reads `ImageState` back out of
the registry instead of trusting the exit code.

The reason is in `%SystemRoot%\system32\sysprep\panther\setupact.log`, which the
failure message names. The common one is an Appx package registered for the
installing user and not provisioned for all users:

```
SYSPRP Failed while deleting per user keys under
  ...\Appx\AppxAllUserStore\: 0x800703fa
```

The fix is a pre-seal cleanup step, and you have to write it —
[Reference Images](Reference-Images#the-pre-seal-cleanup-which-you-have-to-write).

A machine left in that state cannot be recovered by logging into it: it runs
`sysprep /respecialize` at next boot, fails, and stops accepting the
Administrator's password. Rebuild it.

## The reference machine booted Windows instead of WinPE

`BootToWinPE action: arm` sets `bcdedit /bootsequence`, which is consumed by the
boot it causes. If the machine came up in Windows, either the arm did not take —
the step reads the entry back rather than trusting bcdedit's exit code, so check
the log for that refusal — or something restarted the machine between the arm and
the seal and spent the one-shot.

If it reached OOBE, the image is no longer in the state it was sealed into and
one of the three rearms is gone. Rebuild it, and check the sequence sets
`HDTFinishAction: SHUTDOWN`.

## The capture succeeded but the image will not boot

Two candidates, and both are green runs.

**The wrong source.** `CaptureImage` reads a volume root, not a folder containing
an OS tree. Check `source:` resolved to the applied volume.

**The wrong exclusion list.** A `configFile:` that names a file which is not
there is refused outright — because DISM only *warns* about a missing config and
then captures everything at exit 0.

## The deployed machine has the wrong time zone

An unspecified `TimeZone` is derived from the locale, and the shipped answer file
sets `en-US` — which is Pacific Standard Time. Set one:
[The Boot Image](The-Boot-Image#the-time-zone).

## The deployment finished but the machine never came back

The resume leg runs in the full OS under autologon as the local Administrator,
with a per-deployment random password held in an LSA secret and bounded by
`AutoLogonCount`. If it did not resume, check `Logs\` for the FullOS phase and
`Get-HDTAutoLogonState` on the machine.

## F8

The boot image can carry a command prompt. From it, `X:\HDT\` has the engine, the
bootstrap document and the logs of the run in progress.

## Nothing here matches

Every refusal HDT emits is written to name the file and the key, and to say what
to run instead. If you have one that does not, that is a defect worth an issue —
a message that names the symptom instead of the cause is treated as a bug in this
project, not as documentation.
