# Automation

PowerShell scripts used to remediate vulnerabilities found by Tenable authenticated scans, as part of my [Vulnerability Management Program](https://github.com/sidi-o/Vulnerability-management-program) project.

Most scripts are **toggles**: one variable switches the system between the secure configuration (remediation) and the insecure one (to recreate the vulnerability in the lab, or to roll back a change approved by the CAB).

## Scripts

| Script | What it does | Secure setting |
|--------|--------------|----------------|
| [remediation-wireshark-uninstall.ps1](remediation-wireshark-uninstall.ps1) | Silently uninstalls an outdated Wireshark version (2.2.1) | – |
| [toggle-protocols.ps1](toggle-protocols.ps1) | Disables SSL 2.0, SSL 3.0, TLS 1.0 and TLS 1.1 (server and client) through the SCHANNEL registry keys | `$makeSecure = $true` |
| [toggle-cipher-suites.ps1](toggle-cipher-suites.ps1) | Restricts TLS cipher suites to secure ones | `$secureEnvironment = $true` |
| [toggle-guest-local-administrators.ps1](toggle-guest-local-administrators.ps1) | Adds or removes the Guest account from the local Administrators group | `$AddGuestToAdminGroup = $false` |

## Usage

1. Open PowerShell **as Administrator**.
2. Set the toggle variable at the top of the script (see table above).
3. Run the script, for example:
   ```powershell
   .\toggle-protocols.ps1
   ```
4. Reboot if the script asks for it (protocol and cipher suite changes need a reboot).
5. Run a new authenticated scan to confirm the remediation.

**Tested on:** Windows Server 2019 Datacenter (Build 1809), PowerShell 5.1.

> ⚠️ These scripts change system and registry settings. Test them in a non-production environment first. Disabling old protocols or cipher suites can break legacy applications or clients that still depend on them.


