# Reports

Every time you **Apply**, AD Account Migrator saves a report of what it did. You can also save a report of a preview
(nothing written) with **Save preview report** in the toolbar, for example to have a change approved before you make it.

Click **Reports** at the bottom left to see them. After Apply, **Show report** in the message opens the one just saved.

![The Reports view](images/reports-applied.png)

## The list

On the left, every report in the reports folder, newest first, grouped by day. **Applied** reports record changes
made in Active Directory; **Previews** record what would have changed. The filter at the top shows one kind or both.

## A report

- **Who and where**: the date and time, the account that ran it, the computer, the domain controller and the app version.
- **Result**: how many users were updated and how many failed (or, for a preview, how many would update, are already
  up to date, or need attention), with a bar and a count per status.
- **Settings used**: the OUs and search base, and the options the page was set to, such as the email domains or the
  fields and values on the Account details page.
- **Users**: each user, their OU, every change as *before → after*, the result and any note or error. Search the
  report, or click a status to show only those users (for example, only **Failed**).

![A preview report, with a user that needs attention](images/reports-view.png)

## Save as PDF and Print

**Save as PDF** saves a formatted copy of the report (landscape, page numbers) to keep with a change ticket or send
to someone. **Print** sends the same layout to a printer.

![The printed / PDF layout](images/report-printout.png)

## CSV

Each report is also saved as a CSV that opens in Excel (**Open CSV**). Turn this off in Settings › Reports if you
don't need it. Reports from versions before 0.4.0 were CSV only: they're listed too and open as a plain table.

## Where reports are kept

`Documents\AD Account Migrator\Reports`, or the folder set in Settings › Reports. Each report is a `.json` file (what
the app shows) and, if CSVs are on, a `.csv` with the same name. To delete old reports, delete the files there
(**Open folder** at the top of the Reports view).
