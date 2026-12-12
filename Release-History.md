# Release history

Newest first. Versions before 0.2.0 were internal test builds.

## 0.4.0 - December 12
- **Reports in the app.** Click **Reports** (bottom left) to see every Apply, and every preview you save, newest first.
  Each report shows who ran it and where, the result (updated / failed, or what would change), the settings used, and
  every user's changes as before → after with the result or error. Search a report or show one status only.
  - **Save as PDF** and **Print** give a formatted copy with page numbers, for a change ticket or a manager.
  - **Show report** in the message after Apply opens the report just saved.
  - Reports are still saved as CSV too (Settings › Reports can turn that off). Older CSV reports are listed and open
    as a table.
- "Save preview CSV" is now **Save preview report**, and saves only the users shown (OUs picked, search and filter).

## 0.3.0 - December 12
- **New page: Account details.** Set the fields on the General, Address, Telephones and Organization tabs of ADUC for
  many users at once: first and last name, initials, display name, description, office, telephone, web page, street,
  P.O. box, city, state, zip, country/region, home phone, pager, mobile, fax, IP phone, notes, job title, department,
  company and manager.
  - For each field choose **Set to**, **Fill in if empty** or **Clear**.
  - Values can use %username%, %firstname%, %lastname% and %initials% (e.g. a description "%firstname% %lastname%").
  - Country/region is written the way ADUC writes it (c, co and countryCode). Manager is picked from the users read.
  - The preview shows each change as now → new. Values AD wouldn't accept (too long) and fields the signed-in
    account can't change are caught before Apply.

## 0.2.1 - December 12
- **License agreement**: AD Account Migrator is free software provided under its End User License Agreement, shown
  when you install and in Settings > About, with the third-party notices. Both files are also in the installation folder.

## 0.2.0 - December 12
First public release.
- **Updates itself from GitHub** (hpmnt/AD-AccountMigrator-releases): it looks for a new version at start-up and every
  4 hours, downloads it in the background and installs it when you close the app. Settings > About shows the state,
  with **Check now** and **Restart and update**; the automatic check can be turned off there.
- **No built-in organisation settings.** A new install starts with a blank search base (= the whole domain the PC is
  joined to), no email domain and no profile / home folder templates: set them in Settings. Settings saved by an
  earlier version are kept.
- Email page: users show **No domain set** until an email domain is chosen.
- Demo mode uses a made-up domain (example.local, example.org).

## 0.1.6 - December 12
- **Fixed: users wrongly marked "Can't read".** 0.1.4 treated a missing userAccountControl as "this account can't be
  read at all", but email and the other attributes were being read fine; only userAccountControl was hidden (usually
  a Deny on "Read Account Restrictions"). Those users are now handled normally and shown as enabled.
- **Write rights are checked per user instead:** AD's allowedAttributesEffective says which attributes the signed-in
  account may change on each user. A user whose email / proxy addresses / profile path / home folder / drive can't be
  changed shows **No rights** for that page and is left alone. If AD won't say, Apply tries and AD's answer shows.

## 0.1.5 - December 12
- **Pick the OUs to work on.** The OU button in the toolbar opens a tree with checkboxes: tick any mix of OUs (ticking
  an OU ticks the OUs under it), or All OUs. Only users in the ticked OUs are shown, counted and changed. The choice
  is remembered.
- **Apply only changes the ticked users you can see** (OUs picked, search, filter). The confirmation names the OUs.
- **Email domain per OU** (Settings > Email > Different domain for some OUs): an OU and the OUs under it get their
  own domain. The "address already in use" check covers every domain used.

## 0.1.4 - December 12
- **Accounts the signed-in user can't read are never changed.** If AD returns no userAccountControl for a user (every
  account has one), the signed-in account isn't allowed to read that user's attributes, so an email or path that
  looks empty may not be. Those users show as **Can't read**, can't be ticked, and don't count toward duplicates.
- OUs searched says how many accounts can't be read and how to fix it (run the app as an account with rights to them).

## 0.1.3 - December 12
- **Fixed: most users counted as disabled and hidden.** Whether an account is disabled is
  now read from userAccountControl (the ACCOUNTDISABLE bit) instead of the AD module's Enabled value. An account
  whose state can't be read is shown (and counted in OUs searched), never hidden.

## 0.1.2 - December 12
- **See which OUs were read:** every user shows the OU they're in, the toolbar has an OU filter (an OU includes the
  OUs under it), and **OUs searched** (in the connection card) lists every OU and container under the search base
  with enabled / disabled user counts.
- AD's own count of user accounts is compared with what the app could read; a mismatch is flagged (usually an
  account that isn't allowed to read some users).
- Hidden disabled accounts are counted in the status bar ("+ 2 disabled hidden"), one click shows them.
- Fixed: a search that found exactly one user showed none; lists from PowerShell 4.0 are read correctly.
- The OU is in the CSV reports.

## 0.1.1 - December 12
- **Runs on Windows Server 2012 R2** (and still Windows 10 / 11 / Server 2016+). Built on Electron 22, the last version
  that supports Windows 8.1 / Server 2012 R2; 0.1.0 (Electron 44) refused to start there.
- Works with PowerShell 4.0, which 2012 R2 has unless WMF 5.1 was installed (the app and tools\Set-ADEmailFromName.ps1).

## 0.1.0 - December 12
First version.
- **Email addresses:** firstname.lastname@example.org from each user's first and last name, with the same rules as
  tools/Set-ADEmailFromName.ps1: duplicates in the batch, addresses already used anywhere in the domain (mail and proxy
  addresses), users who already have a different address, optional proxy addresses (new primary SMTP:, old kept as alias).
- **Profile & home folders:** roaming profile path, home folder and home drive for many users at once, from templates
  with %username%. Home folders are created on the server and the user gets Full Control, like ADUC does.
- Preview first (the dry run), tick who to change, Apply. A CSV report is saved after every Apply.
- Settings: search base, domain controller, email domain, reports folder.
