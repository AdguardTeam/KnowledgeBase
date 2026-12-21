---
title: How to restore AdGuard on Windows 7 after the root certificate update
sidebar_position: 3
---

:::info

This article covers AdGuard for Windows, a multifunctional ad blocker that protects your device at the system level. To see how it works, [download the AdGuard app](https://agrd.io/download-kb-adblock)

:::

:::tip

You can find information on other [Certificate-related issues](/archive/adguard-for-windows/solving-problems/connection-not-trusted/) in a dedicated article of the AdGuard Knowledge Base.

:::

On Windows 7, AdGuard may not start after the October 2026 Windows update: the app fails to verify the signature of its files and shows error 0x800B0109.

This is not a bug in AdGuard for Windows: the certificate chain that v7 relies on is no longer trusted by Windows.

## Why this happens

AAA Certificate Services, a legacy root certificate authority operated by Sectigo, uses an older SHA-1 signature algorithm, and is valid until December 31, 2028. Despite being nominally still in use, it is already being removed from major platform trust stores.

On October 26, 2026, Microsoft removed the AAA Certificate Services certificate from the Windows trust list in an out-of-band update. On Windows 7, this removal broke AdGuard: the app could no longer validate the signatures of its components. Validation failed with `CERT_E_UNTRUSTEDROOT`, and AdGuard would not start.

The cause is in the certificate chain. AdGuard’s code-signing certificate is issued by Sectigo Public Code Signing CA R36, which roots in Sectigo Public Code Signing Root R46. Windows 7 has no trust anchor for R46, so the root alone could not validate the certificate. The only valid path ran through the cross-certificate of R46 signed by AAA — which means the chain ended at AAA, the very certificate Microsoft had just removed.

Installing the self-signed R46 root fixes the problem. It creates a path that terminates at R46 and never touches AAA, so AdGuard starts normally again.

## How to restore AdGuard’s functionality on Windows 7

To install the certificate, you need administrator rights on the computer and AdGuard for Windows v7.

### 1. Download the certificate

Download the file from the [official Sectigo website](http://crt.sectigo.com/SectigoPublicCodeSigningRootR46.crt).

### 2. Start the installation

Double-click the downloaded file and click *Install Certificate*.

### 3. Choose the certificate store

:::caution

The certificate must go into *Trusted Root Certification Authorities*, not into *Trusted Publishers*. In any other store it will not help.

:::

Windows will warn that it cannot verify the publisher of the certificate. This is expected for a root certificate — you can carry on with the installation.

1. If a User Account Control (UAC) prompt appears, allow the installation.
1. Select *Place all certificates in the following store* and click *Browse*.
1. Choose *Trusted Root Certification Authorities* → *OK*.
1. Click *Next* → *Finish*.

### 4. Restart your computer

After the restart, AdGuard should launch normally.

## How to check that the certificate is installed

1. Click *Start*, type *certmgr.msc* in the search field and press *Enter*.
1. Open *Trusted Root Certification Authorities* → *Certificates*.
1. The list should contain *Sectigo Public Code Signing Root R46*.

## If AdGuard still doesn’t start

If AdGuard still doesn’t start after installing the certificate, contact support at [support@adguard.com](mailto:support@adguard.com) and attach the logs: you can find them in `C:\ProgramData\AdGuard`.

:::caution

Those folders are hidden, you have to make them accessible first.

:::

To do that, open *Start* → *Control Panel* → *Appearance and Personalization* → *Folder Options* → *View*. Then, in the *Advanced settings* list, find *Hidden files and folders* → *Show hidden files, folders, and drives* → *OK*.

## For administrators

You can install the same certificate from an administrator command prompt:

`certutil -addstore -f Root "SectigoPublicCodeSigningRootR46.crt"`

To deploy it across multiple computers, use Group Policy: *Computer Configuration* → *Policies* → *Windows Settings* → *Security Settings* → *Public Key Policies* → *Trusted Root Certification Authorities*.

## How to remove the certificate

If you no longer need the certificate, do the following:

Open *certmgr.msc* → *Trusted Root Certification Authorities* → *Certificates* → right-click *Sectigo Public Code Signing Root R46* → *Delete*.

There is another way to proceed:

 Run `mmc.exe` as administrator → *File* → *Add/Remove Snap-in* → *Certificates* → *Add* → *Computer account* → *Next* → *Local computer* → *Finish* → *OK*. Then open *Certificates (Local Computer)* → *Trusted Root Certification Authorities* → *Certificates* → right-click *Sectigo Public Code Signing Root R46* → *Delete*.
