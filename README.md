# Lista odlazaka kući

Web application for weekly "going home" sign-ups in student dormitory groups (**odgojne skupine**).
Students pick their name and enter their weekend departure times and meals. Admins see the
submissions and statistics, and print the weekly PDF list. Each group (1.–7.) has its own link,
its own list of names, and its own PDF.

Everything is in Croatian in the user interface.

## How it fits together

```
 Students ── index.html?skupina=N ──┐
                                    ├──►  Google Apps Script web app  ◄──►  Google Sheet
 Admins ──── admin.html?skupina=N ──┘     (Code.gs – the only thing that
        (Vercel, static files)              reads or writes the sheet)
```

- **Vercel** (any static host would do) serves three static files: `index.html`, `admin.html`, `config.js`.
- **Google Sign-In** identifies people (students: their email is saved with the submission;
  admins: checked against the `Admini` tab).
- **Apps Script** (`Code.gs`, bound to the spreadsheet) is the gatekeeper. The spreadsheet itself
  can be private – the pages never talk to it directly.

## Links

| Who | Link |
|---|---|
| Members (every group) | `https://YOUR-SITE.vercel.app/` – one link for everyone (`?skupina=3` still works, see below) |
| Admin of group 3 | `https://YOUR-SITE.vercel.app/admin.html?skupina=3` |
| Superadmin | same admin link, then switch groups in the drop-down |

Members sign in first. A linked account goes straight to its own form – the group comes from the profile, so
the link does not need to name it. Only an account that is **not linked yet** (transition mode) is asked, after
signing in, to choose its group and name; a link with `?skupina=N` skips that group question. With
`REQUIRE_PROFILE` on, unlinked accounts are never asked anything - they only see the "nije povezan" notice. The admin page
without `?skupina=` opens the last group you used (or `DEFAULT_GROUP` from `config.js`).

## Files

| File | Purpose |
|---|---|
| `index.html` | Student form (Google login, group-specific names, conditional dropdown rules) |
| `admin.html` | Admin page: weekly table, statistics, PDF, names management |
| `config.js` | Shared settings: Client ID, webhook URL, number of groups |
| `Code.gs` | Apps Script – **paste into the script editor, not deployed to Vercel** |
| `vercel.json` | Optional Vercel settings, e.g. the short link `/admin` → `admin.html` (see `SETUP.md`) |
| `SETUP.md` | Installation, upgrading, adding groups/admins, locking down the sheet |
| `CONFIG_GUIDE.md` | Every setting and where it lives |
| `PDF_SPECS.md` | Layout of the printed list |

## Spreadsheet tabs

| Tab | Columns | Notes |
|---|---|---|
| `Sheet1` | A Timestamp · B Week · C Email · D Ime i Prezime · E Idem prije petka · F Ostajem cijeli vikend · G–I Petak (vrijeme, ručak, večera) · J–L Subota · M–N Nedjelja (ručak, večera) · **O Skupina** | One row per submission; for each person the **latest by Timestamp** counts (so sorting the sheet does not matter). If you sort or filter, include **column O** in the range, or use *Data → Filter views* |
| `Imena` | A Prezime · B Ime · C Skupina · **D Email** | The members of each group (names on the PDF). Column D holds the Google e-mail(s) that belong to the member – up to 3, separated by commas; an e-mail belongs to one member only |
| `Admini` | A Email · B Skupine | `*` = all groups, or e.g. `3` or `3,5` |

A **week runs from Saturday 00:00 to Friday 23:59** and is the list for the weekend that follows (Friday–Sunday).
It is labelled with the ISO week of that weekend, e.g. `2026-W46` for the weekend 13.–15.11.2026. From Saturday
00:00 the pages show the next, empty week (by the clock of the device in use). Old data is kept in the sheet.

## What admins can do

- See the current week's submissions for a group, with live summary counts
- Print the weekly **PDF** list (the heading carries the group number and the Friday–Sunday dates, e.g.
  `ODLAZAK KUĆI 6.11.-8.11.2026.`; the file name carries the group)
- See live statistics for the week, counted from each person's **latest** submission:
  - **Ukupno prijava** – `x/y`: members who have submitted / members on the list
  - **Ukupno promjena** – how many submissions replaced an earlier one by the same person
  - **Nedostaje** – members who chose DA on IDEM PRIJE PETKA
  - **Noći na petak** – members who set a Friday or Saturday departure time, or stay the whole weekend (everyone except
    IDEM PRIJE PETKA; members who have not submitted are not counted)
  - **Ručak / Večera Petak**
  - **Noći na subotu** – members who entered a departure time on Saturday
  - **Ručak / Večera Subota**
  - **Ostaje cijeli vikend** – members who chose a reason on OSTAJEM CIJELI VIKEND
  - **Ručak / Večera Nedjelja**
  - **Nedostaje prijava** – how many members have not submitted yet, with their names
- **Add, edit (Uredi) and remove names** of the group, including *Dodaj više imena odjednom*
  (paste one `Prezime Ime` per line; use a comma for double surnames: `Marić Kovač, Ana Maria`)
- Editing a name also renames that person's existing submissions in the same group, so this week's
  data still matches the list

## Form rules for students

- **IDEM PRIJE PETKA = DA** disables everything below it
- **OSTAJEM CIJELI VIKEND** is a choice of reason: `-` (default), `praksa`, `nastava`, `školski izlet`, `prijevoz`, `ostalo`.
  Any reason (not `-`) disables IDEM PRIJE PETKA and both "vrijeme odlaska" fields. The reason is saved in column F of `Sheet1`,
  shown in the member's "last submission" box, and printed in the **OSTAJE – razlog** column of the PDF
- A time in **PETAK VRIJEME ODLASKA** disables IDEM/OSTAJEM and the Saturday + Sunday sections
- A time in **SUBOTA VRIJEME ODLASKA** disables IDEM/OSTAJEM, Friday time and the Sunday section
- The departure time on **PETAK** and on **SUBOTA** decides that day's meals:
  - 5:00 – 11:00 → ručak and večera are locked
  - 12:00 – 16:00 → only ručak is available (večera locked)
  - 17:00 or later → both available

  Locked meals are cleared and stay empty in the sheet. Changing the time re-applies the rule.
- After a submission (or logout) the form is cleared and every field is available again, so a correction can be sent at once
- Layout of the student form (dark theme): the two top questions, then one card per day. **Petak is open; Subota and Nedjelja
  are collapsed** (most members only fill in Petak). Each day shows a badge with its state (*Nije odabrano*, *N odabira*, or
  *Zaključano*). A day locked by the rules above shows a lock and the reason, e.g. "Zaključano jer ste odabrali odlazak u petak."
- An empty report cannot be sent: a time, DA on IDEM PRIJE PETKA, or a reason on OSTAJEM CIJELI VIKEND is required

## Member profiles (login = name)

When a member's Google e-mail is entered in the `Imena` tab (admin page: *Upravljanje imenima* → *Uredi*, or column D),
that account **is** that member:

- After signing in the member sees *"Prijavljeni ste kao Novak Ana"* – there is no name drop-down any more.
- A box at the top shows their **last submission for the current weekend**, or **"Nije poslano"**. It is display-only;
  the form is not pre-filled. Past weeks are not shown.
- The name, e-mail and group of a submission come from the profile on the server, so a member can only submit for
  themselves. The timestamp is set by the server.
- Admins enter the e-mails. A member whose account is not linked yet sees a notice with the exact e-mail they signed in
  with (to pass on to the admin). The switch **`REQUIRE_PROFILE`** in `Code.gs` decides what happens then:
  `false` (default, transition) = they can still pick their name from the list; `true` = they cannot submit until linked.
- Changing the e-mails in the tab (or removing the member) unlinks the account at once; renaming a member keeps the link.

How to roll this out: `SETUP.md`, section E.

## Security model (short version)

- A submission is only accepted if the name is on **that group's** list – a student cannot submit
  into another group by editing the link. Members now sign in with a script-issued session (12 h); the script verifies
  the Google login itself, so the e-mail and name of a submission cannot be forged from the browser.
- A member can only ever read **their own** last submission.
- Admin actions need a session issued by the script after a Google login **and** the email must be in
  the `Admini` tab. This is checked on every request, so removing a row from `Admini` cuts access
  immediately. Sessions last 12 hours and are signed with a secret that only the script knows.
- A group-restricted admin (`3`) cannot read or change other groups, whatever they type in the link.
- The list of names of a group is public (anyone with the webhook URL can read it) – **but it never contains e-mails**;
  e-mails are returned only to signed-in admins of that group.
- **Treat edit access to the spreadsheet as full control** – whoever can edit it can edit `Admini`.
  Keep the sheet shared as *Restricted* (see `SETUP.md`).

## Limits

- 35 names per group (the PDF shrinks its rows automatically above 24 names)
- Apps Script has daily quotas; normal use stays far below them. The admin page refreshes once a
  minute, and only while its browser tab is visible.

## Troubleshooting

| Symptom | Usual cause |
|---|---|
| Drop-down empty, "Popis imena nije učitan" | Script not deployed as a **new version**, `setup()` not run, or web app access is not *Anyone* |
| Admin: "Nemate ovlasti" | The Google account's email is not in the `Admini` tab (exact address) |
| Admin: "Sesija je istekla" | Session older than 12 h – sign in again |
| Student: "Ime nije na popisu ove odgojne skupine" | Wrong group link, or an admin removed/renamed the name |
| Page shows old behaviour after an update | Browser cache – hard refresh (Ctrl+F5) |
| No Google sign-in button, or "Google prijava se nije učitala" | The browser or an ad blocker blocks `accounts.google.com` – refresh, or allow it for this site |
| Google shows "unverified app" when authorizing the script | Normal for your own Apps Script: Advanced → Go to … (unsafe) → Allow |

More in `SETUP.md`.

## Days in the form (DEFAULT / MANUAL)

Per group, in the admin page (**📅 Dani u obrascu**):

- **DEFAULT** – exactly as before: Petak and Subota (vrijeme odlaska, ručak, večera) and Nedjelja (ručak, večera).
- **MANUAL** – tick any of PONEDJELJAK … NEDJELJA. Every ticked day has *vrijeme odlaska*, *ručak* and *večera* (Nedjelja gets a departure time too).

The setting is stored in the `Postavke` tab (one row per group) and stays until you change it. It controls the member form, the
statistics cards (extra days get *Ručak/Večera* counters; days that are not enabled are hidden) and the PDF.

Rules in MANUAL (DEFAULT behaves as before): a departure time on one day locks IDEM PRIJE PETKA, OSTAJEM, the departure times of
the other days and **every later day**; meals of earlier days stay selectable; the meal-by-time rule applies to the departure day.
A stay reason locks all departure times. IDEM PRIJE PETKA locks everything.

Answers for Ponedjeljak–Četvrtak and the Sunday departure time are stored in `Sheet1` columns **P:AB** (columns A:O are unchanged).

## Staying signed in (members)

After the first Google sign-in the member page remembers the login on that device for **30 days** (`MEMBER_SESSION_DAYS` in
`Code.gs`; admins stay at 12 hours). On the next visit it opens straight on the form, without the Google popup. **Odjavi se** removes
the saved login. The script re-checks the member's profile on every request, so removing an e-mail from `Imena` cuts that account off at once;
to sign out every device at once, delete the `SESSION_SECRET` property of the script (Project settings → Script properties) and run `setup`.

### Meals per day (MANUAL)

In the **📅 Dani u obrascu** panel every ticked day has its own **Ručak** and **Večera** switch (both on by default). Switch a meal off and it
disappears from the member form, the PDF (that day keeps only its departure time), the meal statistics cards and the table at the bottom of
the admin page. Example: Thursday with both meals off - members can still choose a departure time for Thursday. The table at the bottom
always shows only the days (and meals) selected for the group. In the `Postavke` tab the cell *Dani* looks like
`utorak,cetvrtak:-,petak:r` (no mark = both meals, `:r` lunch only, `:v` dinner only, `:-` no meals).
