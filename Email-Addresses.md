# Email addresses

The **Email addresses** page sets each user's `mail` attribute to **firstname.lastname@domain**, built from the
user's first name (`givenName`) and last name (`sn`).

![The Email addresses page](images/email-page.png)

## How names become addresses

- Lowercase, and accents removed (José → jose).
- Spaces, apostrophes and periods removed (O'Brien → obrien, De La Cruz → delacruz).
- Hyphens kept (Smith-Jones → smith-jones).

## Options

| Option | What it does |
|---|---|
| Replace existing addresses that differ | Off: users who already have a different address are only flagged (**Has other email**). On: they get the new one. |
| Set proxy addresses | The new address becomes the primary `SMTP:` in `proxyAddresses`, and an old primary is kept as an alias (`smtp:`). Users whose `mail` is already right but whose primary SMTP address isn't get only this change. |
| Include disabled accounts | Disabled accounts are left out unless this is on. |

## A different domain for some OUs

In **Settings › Email › Different domain for some OUs**, click **Add an OU**, pick the OU and type its domain. That OU
and every OU under it use that domain, and everyone else uses the main email domain. A rule on a sub-OU wins over
its parent's.

![Settings › Email](images/settings-email.png)

## Statuses

| Status | Meaning |
|---|---|
| Will update | Ready to change |
| Up to date | Already has this address (and primary SMTP address, if proxy addresses are on) |
| Has other email | Has a different address; turn on *Replace existing addresses that differ* to change it |
| Address in use | Another user, group or contact anywhere in the domain already has it, in `mail` or `proxyAddresses` |
| Duplicate | Two or more users in this batch would get the same address (two John Smiths); set those by hand |
| No name | First or last name is blank in AD |
| No domain set | No email domain chosen yet (Settings › Email) |
| No rights | The signed-in account isn't allowed to change this user's `mail` (or `proxyAddresses`) |
| Updated / Failed | After Apply; Failed shows AD's reason |
