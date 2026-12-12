# Getting started

## 1. Try demo mode (optional)

Demo mode shows made-up users in a made-up domain (`example.local`). Nothing is read from or written to Active
Directory, so it's a safe way to see how everything works. To start it, run from a command prompt:

```
"%LOCALAPPDATA%\Programs\AD Account Migrator\AD Account Migrator.exe" --demo
```

A **Demo** badge shows next to the name while it's on.

## 2. Settings

Open **Settings** (bottom left). A new install has nothing filled in:

| Setting | Where | What to enter |
|---|---|---|
| Search base (OU) | Active Directory | The OU to work under, e.g. `OU=Staff,DC=example,DC=local`. Blank = the whole domain. |
| Domain controller | Active Directory | Blank to let Windows choose, or a DC name such as `dc01.example.local` |
| Email domain | Email | e.g. `example.org`. The Email page proposes nothing until this is set. |
| Different domain for some OUs | Email | Optional: an OU and the domain its users get |
| Roaming profile / home folder templates | Profile & home folders page | e.g. `\\fileserver\users$\%username%\` |

Click **Test connection** on the Active Directory page to check the domain, the DC and the search base.

![Settings › Active Directory](images/settings-ad.png)

## 3. Load and preview

The app reads the users when it starts (**Reload users** reads them again). Each page is a **preview**: every user
with what they have now, what they would get, and a status. Use the status filter (**Will update**,
**Needs attention**, **Up to date**), the search box and the [OU picker](Choosing-OUs) to narrow it down.

## 4. Apply

Users that would change are ticked. Untick anyone you want to leave alone, click **Apply to N users** and confirm.
The confirmation lists the OUs, how many users and what will be written.

![Confirming Apply](images/confirm-apply.png)

Afterwards each user shows **Updated** or **Failed** with the reason, and a CSV report is saved (see
[Safety, rights and reports](Safety-Rights-and-Reports)). A failed user can be ticked again: fix the cause and apply again.

![After Apply](images/after-apply.png)
