# Choosing OUs

The **OU button** in the toolbar (it shows **All OUs** at first) chooses which OUs you work on.

![The OU picker](images/ou-picker.png)

- **Tick an OU** to include it. Ticking an OU also ticks the OUs under it, and the number next to each OU is how
  many users are in it and under it.
- **Only one OU**: click **Clear**, then tick that OU.
- **Everything except some OUs**: start from **All OUs** and untick the ones to leave out.
- **Back to everyone**: tick **All OUs**.

Only users in the ticked OUs are shown, counted (the status bar, the page counts and the filters) and changed. The
choice is remembered the next time you open the app.

## What Apply changes

Apply changes only the users that are **ticked and showing**. That means they are in the ticked OUs and also match the
search box and the status filter. Ticked users that are hidden are left alone, and the confirmation says so.

## OUs searched

**OUs searched** (in the connection card, bottom left) lists every OU and container under the search base, with
how many users are in each one, enabled and disabled. It also compares the number of accounts the app could read
with AD's own count, so you can see if anything is missing.

![OUs searched](images/ous-searched.png)
