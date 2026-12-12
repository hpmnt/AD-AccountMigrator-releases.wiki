# Settings

Settings are saved in `%APPDATA%\AD Account Migrator\settings.json` for your Windows user.

## Active Directory

- **Search base (OU)**: the OU to read users from, including every OU under it. Blank = the whole domain the PC is joined to.
- **Domain controller**: blank lets Windows pick one. Naming one (e.g. `dc01.example.local`) reads and writes on that DC
  only, so changes show straight away without waiting for replication.
- **Include disabled accounts**: show and change disabled accounts too.
- **Test connection**: checks the ActiveDirectory module, the domain, the DC and the search base without saving.

## Email

- **Email domain**: addresses are firstname.lastname@ this domain.
- **Different domain for some OUs**: see [Email addresses](Email-Addresses#a-different-domain-for-some-ous).

## Reports

- **Reports folder**: default `Documents\AD Account Migrator\Reports`.
- **Save a report after every Apply**.
- **Also save each report as a CSV** (to open in Excel). See [Reports](Reports).

## About

The version, the [license agreement](https://github.com/hpmnt/AD-AccountMigrator-releases/blob/main/LICENSE.txt) and third-party notices, the signed-in account, the domain and DC, the PowerShell version, and **Updates**:

- **Check now** and, once a new version has downloaded, **Restart and update**.
- **Look for new versions automatically** (at start-up and every 4 hours).

![Settings › About](images/settings-about.png)
