# Installing

## Requirements

| | |
|---|---|
| Windows | Windows 10 or 11, or Windows Server 2012 R2, 2016, 2019, 2022 or 2025 (64-bit) |
| PowerShell | Windows PowerShell 4.0 or later (built into Windows) |
| ActiveDirectory module | **RSAT: Active Directory** on a workstation, or run it on a domain controller |
| Account | A domain account allowed to change the users you work on (a domain admin, or an account the OUs are delegated to) |
| File server rights | To create home folders and set their permissions, rights to the share and folder they go in |

### Installing the ActiveDirectory module

The app checks for the module when it starts and shows these steps if it's missing.

- **Windows 10 / 11**: Settings › Apps › Optional features › Add a feature › **RSAT: Active Directory Domain Services and
  Lightweight Directory Services Tools**. Or in an administrator PowerShell:
  `Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0`
- **Windows Server**: in an administrator PowerShell: `Install-WindowsFeature RSAT-AD-PowerShell`
- **A domain controller** already has it.

## Install

1. Download **AD-Account-Migrator-Setup-<version>.exe** from the [latest release](https://github.com/hpmnt/AD-AccountMigrator-releases/releases/latest).
2. Run it and accept the [license agreement](https://github.com/hpmnt/AD-AccountMigrator-releases/blob/main/LICENSE.txt). You can choose the folder; it installs for your Windows user and doesn't need administrator rights.
3. Start **AD Account Migrator** from the Start menu or the desktop.

Windows SmartScreen may warn that the installer isn't commonly downloaded. Click **More info › Run anyway**.

## Updates

The app looks for a new version on GitHub when it starts and every 4 hours. A new version downloads in the
background and installs the next time you close the app. **Settings › About** shows the state and has
**Check now** and **Restart and update**. You can also turn the automatic check off there.

![Settings › About, with updates](images/settings-about.png)

The PC needs to reach `github.com` over HTTPS for updates. Without internet access, download a new installer on
another PC and run it over the old version. Your settings are kept.

## Uninstall

Windows Settings › Apps › **AD Account Migrator** › Uninstall. Your settings
(`%APPDATA%\AD Account Migrator`) and reports (`Documents\AD Account Migrator\Reports`) are left in place;
delete those folders too if you want them gone.
