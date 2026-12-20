# DigiCert Certificate Utility 2.3.5.2 Download for Windows (x64)

![version](https://img.shields.io/badge/version-2.3.5.2-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-1.4_MB_zip_with_a_single_DigiCertUtil.exe-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

DigiCert Certificate Utility is a portable Windows executable for creating certificate signing requests, installing certificates into IIS and exporting them as PFX files.

<p align="center">
  <a href="https://github.com/digprobe/DigiCertCertificateUtility/releases/tag/2.3.5.2" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-DigiCert_Certificate_Utility_2.3.5.2_%C2%B7_1.4_MB_zip_with_a_single_DigiCertUtil.exe-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download DigiCert Certificate Utility">
  </a>
</p>

| | |
|---|---|
| **Version** | 2.3.5.2 |
| **OS** | Windows 11, Windows 10, Windows Server 2016 and newer (x64) |
| **License** | Free |
| **Size** | 1.4 MB (zip with a single DigiCertUtil.exe) |
| **SHA-256** | Published with the release assets |

## Description

The utility is one window with four jobs. It generates a CSR and a private key, installs a certificate from a `.crt` or `.p7b` file into the Windows store and binds it to an IIS site, exports a certificate and key to PFX, and scans the local machine for certificates that are about to expire.

It works against the Windows certificate store rather than its own database. A certificate installed through the utility is immediately visible to IIS, to `certlm.msc` and to any other tool that reads the store. Nothing is copied into a private folder, which is why the tool can be removed by deleting one file.

The chain checker is the part admins use most: point it at a certificate and it shows which intermediate is missing, in which order the chain resolves, and whether the root is trusted on the machine. Most `NET::ERR_CERT_AUTHORITY_INVALID` reports end there.

There is no installer and no service. The zip contains `DigiCertUtil.exe`; run it as administrator so it can write to the local machine store. Without elevation the tool still opens, but installation into `LocalMachine` fails with an access error.

The utility has no auto-update and no telemetry. On an air-gapped network that is a feature: the same executable works on a server that never sees the internet, and nothing tries to phone home during a certificate install.

## Works with

| | |
|---|---|
| **Operating system** | Windows 11, Windows 10, Windows Server 2016, 2019, 2022, 2025 |
| **Architecture** | x64; the executable is 32-bit and runs on x64 through WoW64 |
| **Runtime** | None — no .NET, no Java, no Visual C++ redistributable |
| **Certificate stores** | Current user and local machine, plus IIS site bindings |
| **Formats** | CSR, CRT, CER, PEM, PFX/P12, P7B |
| **Rights** | Administrator for LocalMachine installs and IIS binding |
| **Disk** | None beyond the executable; no service and no uninstaller |
| **Network** | Not required — the utility never calls DigiCert |

## Install

1. Download `DigiCertUtil.zip` and unpack it into a folder you control, for example `C:\Tools\DigiCert`.
2. Right-click `DigiCertUtil.exe` and choose **Run as administrator**. The title bar shows `(Administrator)` when elevation worked.
3. Open the **SSL** tab to create a CSR, or the **Certificate** tab to import an existing certificate.
4. To bind a certificate to IIS, pick the site from the list and use **Install**; the utility writes the binding and updates the store in one step.
5. Keep the zip and the exe together: the tool has no self-update, so the version you unpacked is the version you will run next year.

## Silent install

```cmd
powershell -NoProfile -Command "Expand-Archive -Path .\DigiCertUtil.zip -DestinationPath C:\Tools\DigiCert -Force"
```

There is nothing to install silently: the utility is a single executable. The command above is the whole deployment for a fleet — copy the zip with a file share or Intune, expand it to a fixed path, and call the exe from there. No service, no uninstaller, no reboot.

## Verify the download

DigiCert does not publish a checksum on the page, so the release assets here carry the SHA-256 of the zip that was tested. Compare it after unpacking; if the value differs, delete the folder and download again rather than running an unknown binary with administrator rights.

```powershell
Get-FileHash .\DigiCertUtil.zip -Algorithm SHA256
```

## Troubleshooting

**Install fails with an access error.** The utility is running without elevation. Close it and start again with **Run as administrator**; the local machine store is not writable by a standard user.

**Certificate installs but IIS shows the old one.** The binding still points at the previous thumbprint. Open the site in IIS Manager, choose **Bindings**, and select the new certificate explicitly.

**Chain check shows an untrusted root.** The root CA is missing from the machine store. Import the root first, then the intermediate, then rerun the chain check.

**PFX export asks for a password that nobody set.** The private key is marked as non-exportable. Reissue the certificate with an exportable key, or export from the machine that generated the CSR.

## FAQ

**Is the utility really free?**

Yes. It is a standalone tool, not a trial, and it works with certificates from any authority, not only DigiCert.

**Does it need to be installed?**

No. One executable in a zip; deleting the file removes the tool completely.

**Can it replace certlm.msc?**

For everyday tasks — CSR, import, PFX export, chain check — yes. For advanced store surgery, keep the Microsoft management console.

**Why is the version still 2.3.5.2?**

The build has not changed since 2018 because the certificate APIs it uses have not changed. DigiCert keeps the download current but publishes no release notes.

Unpack the zip to a tools folder, start the executable as administrator, and run the chain check on the certificate you are about to install.
