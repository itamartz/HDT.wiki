# Certificates

Two problems, and they are not the same problem.

**A root CA.** WinPE boots with Microsoft's root store and nothing else in it, so
your internal CA is trusted by every domain-joined machine on the network and by
no machine that has just come up off a WIM.

**A machine certificate.** A switch port running 802.1X authenticates the machine
*before* it hands out a lease — and a machine in WinPE has no domain identity to
authenticate with. The image boots, gets no address, and looks exactly like a
broken deployment share.

## Naming them

```powershell
$line = Get-Content -LiteralPath 'D:\DeploymentShare\workspace.yaml'

$line = Add-HDTBootImageCertificate -Line $line -Path 'Certs\contoso-root.cer'
$line = Add-HDTBootImageCertificate -Line $line -Path 'Certs\contoso-issuing.cer'
$line = Set-HDTBootImageClientCertificate -Line $line -Path 'Certs\winpe.pfx'

Save-HDTWorkspaceDocument -Line $line -Path 'D:\DeploymentShare\workspace.yaml'

Set-HDTBootImageCertificatePassword -WorkspaceRoot 'D:\DeploymentShare' `
    -Password (Get-Credential -UserName certificate -Message 'The .pfx password').Password
```

Or use the two rows on the console's **Windows PE** page, General tab.

**The two lists are kept apart on purpose.** A `.pfx` in the trusted-root list is
refused — it would put a private key in the trusted root store of every machine
that boots the image. A `.cer` as the machine certificate is refused too: that is
the certificate the machine authenticates *with*, and a `.cer` has no private key,
so an 802.1X port stays shut for a machine holding one.

**The password is never in `workspace.yaml`.** That file is the one you commit;
`Set-HDTBootImageCertificatePassword` writes it to
`Control\certificate-password.json`, obfuscated the same way the share credential
is — which is not security, and the file says so.

## How they get in

Nothing is injected offline. A private key is protected by the machine's own key
storage, which does not exist until something boots, so there is **no supported
way** to write a usable machine certificate into an image that has never run.
Both ends are an `X509Store.Add` performed by running code.

**Into WinPE**

1. `Update-HDTBootImage` resolves each path, and refuses **before it mounts** if
   a file is missing or the `.pfx` has no stored password.
2. It copies them into the image at `\HDT\Certs\`, and names them in
   `bootstrap.json` in the image's own letters.
3. `startnet.cmd` runs `Import-HDTBootCertificate.ps1` **before `wpeinit`** —
   because `wpeinit` is what asks for the address, so a certificate imported
   afterwards has missed what it was carried for. CAs go to
   `LocalMachine\Root`, the `.pfx` to `LocalMachine\My` with `MachineKeySet` and
   `PersistKeySet`.

**Into the deployed OS**

The RAM disk dies at the reboot, so the applied OS would come up on the same port
with no identity — no lease, no share, and a resume leg that never reaches the
engine, after every step reported Completed. The `InstallCertificate` step, which
the client template carries in Postinstall, prevents that:

```yaml
- name: Install Certificates
  type: InstallCertificate
  target: "%HDTOSVolume%"
  condition: "$HDTHasCertificate == True"
```

It stages the files onto the applied volume under
`\Windows\Setup\Files\HDT\` and writes `\Windows\Setup\Scripts\SetupComplete.cmd`.
Windows runs that **after Setup and before the first logon** — ahead of autologon,
and therefore ahead of the resume leg needing the network. That first-boot script
also sets `dot3svc` to Automatic and starts it, because Windows ships wired
AutoConfig stopped and a certificate with no supplicant running authenticates
nothing.

It refuses to overwrite a `SetupComplete.cmd` it did not write: Windows runs one,
and a shop's own post-Setup script silently replaced is a thing nobody notices
until whatever it did stops happening.

## The condition

`HDTHasCertificate` is published from `bootstrap.json` when the deployment
starts. An image built before this existed sets nothing, the token stays
unresolved, and the engine reads that as false — so the step skips, which is what
every image already out there needs. The step is guarded a second time anyway:
no certificates, or no `bootstrap.json` at all, completes having written nothing.

## What it costs

A private key in a boot image served over PXE is a private key handed to anything
that can boot. That is equally true of MDT's and ConfigMgr's equivalents, and no
amount of obfuscation changes it. Issue that certificate for this purpose alone,
scope it, and be able to revoke it on its own.
