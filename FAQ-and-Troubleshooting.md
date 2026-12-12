# FAQ and troubleshooting

### "The ActiveDirectory module isn't installed"
Install RSAT: Active Directory, or run the app on a domain controller. See [Installing](Installing#installing-the-activedirectory-module).

### "The search base wasn't found"
The OU in Settings › Active Directory doesn't exist or is misspelled. Use the OU's distinguished name, e.g.
`OU=Staff,DC=example,DC=local` (ADUC › View › Advanced Features › the OU's Properties › Attribute Editor ›
distinguishedName), or leave it blank for the whole domain.

### An OU I expect isn't listed / users are missing
Open **OUs searched**. If the OU isn't there, it isn't under the search base, or the signed-in account isn't allowed to
see it. If AD's own count is higher than the number of users found, some accounts can't be read by the signed-in account.

### "Enabled / disabled unknown for N accounts"
AD didn't return `userAccountControl` (where an account is marked disabled) for those users to the signed-in account.
Their other attributes are read normally, so they're shown and can be changed. This usually means a **Deny** on
*Read Account Restrictions* on those OUs (the OU › Properties › Security › Advanced).

### Many users show "No rights"
The signed-in account isn't allowed to change that attribute on those users. Run the app as an account that is (a
domain admin, or one the OU is delegated to), or check the OU's permissions for Deny entries.

### "Address in use"
The note names the object that already has the address. It may be a user, a group, a contact, or someone outside the
search base. Change that object or set this user's address by hand.

### A home folder failed
The note shows why: usually the share path is wrong or the signed-in account can't create folders or change permissions
there. The user's AD entry was not changed. Fix it, tick the user and Apply again.

### Changes don't show in ADUC yet
Your ADUC may be talking to a different domain controller. Wait for replication, or set the same DC in
Settings › Active Directory.

### Updates say "Couldn't reach github.com"
The PC has no internet access, or a proxy or firewall blocks it. Download the installer on another PC and run it on this
one; your settings are kept.

### Where are my settings and reports?
Settings: `%APPDATA%\AD Account Migrator\settings.json`. Reports: `Documents\AD Account Migrator\Reports` (or the
folder set in Settings › Reports).

### Reporting a bug
[Open an issue](https://github.com/hpmnt/AD-AccountMigrator-releases/issues). Please **don't include real names, OUs, domains or addresses** from your directory: describe
the problem with made-up ones, or reproduce it in demo mode.
