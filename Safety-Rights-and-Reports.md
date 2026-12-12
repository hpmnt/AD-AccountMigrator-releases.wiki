# Safety, rights and reports

## Nothing changes without Apply

Each page is a preview (a dry run). AD is only written when you click **Apply** and confirm, and then only for the
users that are ticked and showing. Users that can't be changed safely (duplicates, addresses in use, missing names,
no rights) can't be ticked.

## Whose rights

Everything runs through Windows PowerShell's ActiveDirectory module **as the signed-in Windows user**, with that
user's own rights. The app has no service, stores no passwords and asks for none. To use a different account,
Shift + right-click the app › **Run as different user**.

## Rights are checked per user

For every user, AD reports which attributes the signed-in account may change (`allowedAttributesEffective`). A user
whose attribute for the page can't be changed shows **No rights** and is left alone. If a domain controller doesn't
report this, Apply tries anyway, and AD's refusal shows on that user as **Failed**.

## What is written

| Page | Attributes |
|---|---|
| Email addresses | `mail`, and `proxyAddresses` if that option is on |
| Profile & home folders | `profilePath`, `homeDirectory`, `homeDrive`, plus the home folder and its permission entry on the file server |
| Account details | Only the ticked fields (see [Account details](Account-Details#the-fields)) |

Nothing else is changed. Nothing is deleted, except a field you tick with **Clear** on the Account details page.

## Reports

After every Apply a CSV is saved in the reports folder (Settings › Reports). It lists each user, their OU, the old and
new values, and the result or error. **Save preview CSV** in the toolbar saves the current preview without changing
anything. **Reports** (bottom left) opens the folder.

## Your data stays on your network

The app talks only to your domain controllers and file servers. The only internet access is the update check, which
goes to `github.com` and sends nothing about your domain or users.
