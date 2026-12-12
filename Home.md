# AD Account Migrator

**Bulk changes to Active Directory user accounts, previewed first.**

AD Account Migrator sets email addresses, roaming profile paths, home folders, home drive letters and the General,
Address, Telephones and Organization details for many Active Directory users at once, so you don't have to open every user in *Active Directory Users and Computers* (ADUC) by
hand. Every change is shown as a preview first. Nothing is written until you tick the users and click **Apply**, and
a report records what was done.

**[⬇ Download the latest version](https://github.com/hpmnt/AD-AccountMigrator-releases/releases/latest)**

![The Email addresses page](images/email-page.png)

## What it does

- **Email addresses**: sets `mail` to *firstname.lastname@yourdomain* from each user's first and last name, and can
  also update `proxyAddresses` (the new address becomes the primary SMTP address, the old one is kept as an alias).
  Catches duplicates, addresses already used anywhere in the domain, and users without a name.
- **A different email domain per OU**: for example everyone in a Dispatch OU gets `@dispatch.example.org`.
- **Roaming profile, home folder and home drive** from templates such as `\\fileserver\users$\%username%`.
  Home folders are created on the file server and each user gets Full Control of their own folder, as ADUC does.
- **Account details**: the fields on ADUC's General, Address, Telephones and Organization tabs (office, phone numbers,
  address, country, job title, department, company, manager and more): set, fill in where empty, or clear.
- **Work on the OUs you choose**: tick one OU, several, or all of them. Only users in the ticked OUs are shown and changed.
- **Checks your rights first**: users whose attributes the signed-in account isn't allowed to change are marked
  **No rights** and left alone.
- **Updates itself** from GitHub.
- **Demo mode** with made-up users, to try everything without touching AD.

## Pages

- [Installing](Installing): requirements, installing, updates, uninstalling
- [Getting started](Getting-Started): the first settings and a first run in demo mode
- [Choosing OUs](Choosing-OUs)
- [Email addresses](Email-Addresses)
- [Profile and home folders](Profile-and-Home-Folders)
- [Account details](Account-Details)
- [Settings](Settings)
- [Reports](Reports)
- [Safety, rights and reports](Safety-Rights-and-Reports)
- [FAQ and troubleshooting](FAQ-and-Troubleshooting)
- [Release history](Release-History)
