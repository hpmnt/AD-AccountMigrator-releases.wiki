# Account details

The **Account details** page sets the fields on the **General**, **Address**, **Telephones** and **Organization**
tabs of a user in Active Directory Users and Computers, for many users at once.

![The Account details page](images/details-page.png)

## Picking fields

The tabs at the top match ADUC's. The number on a tab is how many of its fields are ticked. For each field:

1. **Tick it** to include it. Unticked fields are never changed.
2. Choose how:
   - **Set to**: every user gets the value.
   - **Fill in if empty**: only users who have nothing in that field get the value; anyone with a value keeps it.
   - **Clear**: the field is emptied.
3. Type the value. Typing a value ticks the field for you.

The preview below updates as you go. Each user shows every field that would change, as *now → new*.

![General tab with a description built from each user's name](images/details-general.png)

## Values that differ per user

A value can include these, filled in for each user:

| Write | Becomes |
|---|---|
| `%username%` | the account name (sAMAccountName) |
| `%firstname%` | the first name |
| `%lastname%` | the last name |
| `%initials%` | the initials |

For example, a **Description** of `%firstname% %lastname% (%username%)` gives *Jane Doe (jdoe)*. If a value comes out
blank for a user (say `%initials%` for someone with no initials), that user's field is left as it is, not cleared.

## The fields

| Tab | Field | AD attribute |
|---|---|---|
| General | First name, Initials, Last name, Display name | `givenName`, `initials`, `sn`, `displayName` |
| General | Description, Office, Telephone number, Web page | `description`, `physicalDeliveryOfficeName`, `telephoneNumber`, `wWWHomePage` |
| Address | Street, P.O. Box, City, State/province, Zip/Postal Code | `streetAddress`, `postOfficeBox`, `l`, `st`, `postalCode` |
| Address | Country/region | `c`, `co` and `countryCode` (all three, as ADUC writes them) |
| Telephones | Home, Pager, Mobile, Fax, IP phone, Notes | `homePhone`, `pager`, `mobile`, `facsimileTelephoneNumber`, `ipPhone`, `info` |
| Organization | Job Title, Department, Company | `title`, `department`, `company` |
| Organization | Manager | `manager` |

![Address tab](images/details-address.png)

- **E-mail** (General tab) is set on the [Email addresses](Email-Addresses) page.
- **Street** and **Notes** can have several lines.
- **Country/region**: pick from the list (the same names ADUC shows).
- **Manager**: start typing a name or account and pick from the users that were read. You can also paste a
  manager's full distinguished name, for someone outside the search base. A user is never made their own manager.
- **Direct reports** (Organization tab) can't be set: AD fills it in from each user's Manager.
- The **Other...** buttons in ADUC (extra phone numbers and web pages) aren't covered.

## Statuses

| Status | Meaning |
|---|---|
| Will update | At least one ticked field would change |
| Up to date | All ticked fields already have those values |
| Too long | A value is longer than AD allows for that field (e.g. Initials: 6 characters) |
| No rights | The signed-in account isn't allowed to change one of the fields on this user |
| Updated / Failed | After Apply; Failed shows AD's reason |

## Apply

The confirmation lists each field, how many users it changes and what it's set to.

![Confirming Apply](images/details-confirm.png)

The CSV report has a **Changes** column with every field's old and new value.
