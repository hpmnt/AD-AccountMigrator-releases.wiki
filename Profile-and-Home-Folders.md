# Profile and home folders

The **Profile & home folders** page sets the fields on a user's **Profile** tab in ADUC:

| Field | AD attribute | Example template |
|---|---|---|
| Roaming profile path | `profilePath` | `\\fileserver\users$\%username%\` |
| Home folder (Connect) | `homeDirectory` | `\\fileserver\users$\%username%` |
| Drive | `homeDrive` | `H:` |

![The Profile & home folders page](images/paths-page.png)

`%username%` is replaced with each user's account name (sAMAccountName) before it's written, as ADUC does when you
type it on the Profile tab. A user whose profile path still holds a literal `%username%` is fixed too.

Untick a field to leave it as it is. The current value is shown struck through above the new one.

## Home folders

- **Create home folders that don't exist yet**: the folder is created on the file server *before* the user is changed.
  If it can't be created, that user's AD entry isn't changed and the user shows **Failed**.
- **Give each user Full Control of their home folder**: an explicit Full Control entry for the user, inherited by
  everything in the folder. If the user already has one, nothing is added.

The signed-in account needs rights to create folders in the share and to change their permissions.

## Statuses

| Status | Meaning |
|---|---|
| Will update | At least one ticked field would change |
| Up to date | All ticked fields already match |
| No path set | A field is ticked but its template is empty |
| No rights | The signed-in account isn't allowed to change one of the fields on this user |
| Updated / Failed | After Apply; Failed shows the reason (the folder, its permissions or AD) |
