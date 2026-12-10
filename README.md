# ZEBS Ops Tracker (device-only version): setup and editing guide

*Tip: the app's name can be changed in Lists & backup → App name.*

A small web app for tracking projects and tasks by department. It runs in any browser and needs no sign-in and no IT approval. Your data is saved **in the browser on each device**, and you move it between phone and computer with backup files kept in OneDrive.

## The three files

| File | What it is | Where it goes |
|---|---|---|
| `index.html` | The whole app: screens, styling and logic in one file | GitHub Pages (step 1) |
| `tracker-data.json` | Your starting data (27 projects, 28 tasks, all lists) | OneDrive (step 2). **Never put it on GitHub.** |
| `README.md` | This guide | Anywhere you like |

---

## One-time setup (about 15 minutes)

### Step 1: Put the app online with GitHub Pages (free)
Your phone can't run the app straight from OneDrive, so it needs a web address.

1. Create a free account at github.com.
2. Click **+ → New repository**. Name it `zebs-ops` and leave it **Public**. Free hosting requires Public, and only the app's code goes here, never your data. Click **Create repository**.
3. Click **uploading an existing file**, drag in **index.html** only, and click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a minute or two, the page shows your address, for example `https://yourname.github.io/zebs-ops/`.

### Step 2: Put your data file in OneDrive
Create a folder in OneDrive, e.g. **ZEBS Ops Tracker**, and upload **tracker-data.json** into it. Save your backups in this folder too.

### Step 3: Load the data on each device
1. Open your address in the browser. You'll see **Welcome**.
2. Under **Already have a tracker?**, tap **Open a data file** and pick `tracker-data.json`. (On a computer you can instead tap **Link my OneDrive folder**; see below.)
   - *iPhone:* if asked, tap **Choose File**. In the Files screen, tap **Browse → OneDrive** (needs the OneDrive app installed; you may need to switch OneDrive on under *Edit* or *More locations* the first time).
   - *Computer:* pick it from your synced OneDrive folder.
3. On your phone, add the app to your home screen: **Share → Add to Home Screen** (iPhone) or **⋮ → Add to Home screen** (Android). On iPhone, this also helps protect the saved data (see below).

---

## Auto-save to OneDrive on your computer (Chrome or Edge)

On a computer, the app can save every change straight into your OneDrive folder, so you never have to download backups there.

**One-time setup**
1. Make sure the OneDrive app is syncing on your computer and that your **ZEBS Ops Tracker** folder (with `tracker-data.json` in it) shows up in File Explorer or Finder.
2. Open your app address in Chrome and go to **Lists & backup → Auto-save to OneDrive → Link OneDrive folder**. On a brand-new computer you'll see the same button on the Welcome screen.
3. In the folder picker, choose the **ZEBS Ops Tracker** folder inside OneDrive and click **Select folder**.
4. Chrome asks whether to let the site view and edit files in that folder. Click **Edit files** (or **Allow**).
5. The top-right corner now says **Saved to OneDrive folder**. Every change writes to `tracker-data.json` in that folder within a second, and OneDrive syncs it.

**When you reopen the app later:** Chrome sometimes asks for permission again. If the top-right says **Reconnect OneDrive folder**, click it and choose **Allow** (or **Allow on every visit**, if offered, so it stops asking).

**Moving data between computer and phone with auto-save on**
- **Computer → phone:** on the phone, **Lists & backup → Restore from file** and pick `tracker-data.json` in the ZEBS Ops Tracker folder in OneDrive. It always has the computer's latest data.
- **Phone → computer:** on the phone, **Download backup** and move the file into the same ZEBS Ops Tracker folder in OneDrive (no renaming needed). Next time you switch back to the app on the computer, it finds the newer backup and asks **Load newer data?**. You can also click **Check for newer data now**.
- The same rule applies: edit mainly on one device at a time. Loading the phone's backup replaces what's on the computer.

**To stop auto-saving:** **Unlink folder**. Your data stays in the browser and the file in OneDrive is left as it was.

Safari, Firefox and phones don't allow websites to save into folders, so on those the manual backup and restore steps below are the way.

## Day to day

**Choose one main device.** Do most of your editing on one device (e.g. your phone) and treat the other as a copy you refresh now and then. Edits made on both devices between backups can't be combined, and a restore replaces everything on the device.

**Moving changes from one device to the other:**
1. On the device with the latest changes: **Lists & backup → Download backup**, then put the file in your OneDrive folder.
   - *iPhone:* Safari saves downloads to **Files › Downloads** (or asks where to save). Move the file into OneDrive from the Files app.
   - *Computer:* move it from your Downloads folder into your synced OneDrive folder.
2. On the other device: **Lists & backup → Restore from file**, and pick that file from OneDrive.
3. The app shows when the backup was saved. It warns you if the device you're restoring onto has newer changes that would be lost.

### Focus: your home screen

When you open the app you land on **Focus**: your top 7 projects right now, numbered, instead of every card at once.
- **The order:** overdue first (most late first), then due within 7 days, then High priority, then projects with no update in 3 weeks. A label on each item says why it's there, such as "20 days late" or "High priority".
- **Next step:** each item shows its next open task. Tick the box to mark it done right there, or tap the text to edit it. A project with no open tasks shows **+ Add next step**.
- **☆ Star** keeps a project on Focus whatever its dates. **Snooze…** hides it until a date you pick (1 week, 2 weeks, 1 month, 3 months, or a date of your own).
- **Parked** (at the bottom) holds On Hold and snoozed projects. **Show more** lists everything else that's active. **Full board** opens the Overview.
- **Follow-ups due** appear at the top when a task you're waiting on reaches its follow-up date (see below).

To change how many items show, or when a project counts as "gone quiet", edit `FOCUS_SIZE` and `QUIET_DAYS` in section 1.

**Back to Focus:** tap the app name at the top left from any screen.

### Today: urgent and due-today tasks

At the top of Focus, **Today** lists every open task that's due today, plus any task you've ticked **Do today** (near the top of the task form). It has no limit and late projects can't push it out, so a new urgent task always shows. Tick a task off right there. **Not today** takes a "Do today" task off the list. "Do today" clears itself when the task is done, and it shows even if the project is snoozed or on hold.

### Done: what you finished

The **Done** tab lists what you finished in a period: **this or last week, month or quarter, this year**, or **Pick dates** for your own range. It shows totals, then tasks and finished projects grouped by department and project.
- **Email…** copies a formatted list (with an editable message) and opens a new email, like Email this project.
- **Print / PDF** and **Export to Excel** give you a file instead.

From this version on, the app records the day each task or project is marked Done (unticking it clears the date). Things finished before this version are shown with **≈** and a best-guess date: a task's due date, or the day a project was last changed.

### SharePoint links

- **Project:** under the project name, tap **+ Add SharePoint link** (or **Edit links**).
- **Task:** use the **Links** box at the bottom of the task form.

In SharePoint or OneDrive, use **Copy link** on a file or folder and paste it in, one link per line. The name is filled in from the link (e.g. "2027 Renewal Letter.docx", or "Folder · BenefitsTeam" for a shared link). To use your own name, type it before the link: `Renewal folder https://…`. Links show as small chips that open in a new tab. They're also in emailed project summaries and Excel exports, and Search finds them by name. Only `https://` links are kept.

### Waiting on someone

In a task, fill in **Waiting on** (e.g. *ZLCF - Mandy*). A follow-up date a week from now is suggested, and you can change it. The task shows "Waiting on Mandy · follow up Dec 17". On that date it appears at the top of Focus, where you can choose **Remind me in a week** or **No longer waiting**. Ticking the task done clears it.

### Repeating projects and tasks

Set **Repeats** (weekly, monthly, quarterly or yearly) on a project page or in a task.
- **A repeating task** you tick done adds its next one straight away, with the due date moved on.
- **A repeating project** set to **Done** starts the next one: same department, owner and tasks, all reset to Not Started, with dates moved on. A year in the name moves on too, e.g. "2026 Holiday Chocolate Gifting" becomes "2027 Holiday Chocolate Gifting".

### Update history

On a project page, **Latest update / next step** now keeps every change with its date, listed under **Update history**. Several edits on the same day count as one entry. Updates you'd written before this version start the history.

### Search

Switch the top bar from **＋ Add** to **Search** (or press **/** anywhere). It searches every project and task, including finished ones, by name, notes, updates, owner and who you're waiting on. Matches show as you type. Press **Enter**, or tap **See all results**, for the full results page. There you can filter by Active or Finished, Projects or Tasks, and department, then **Export results to Excel**.

### Email this project

On a project page, tap **Email this project**. On Focus or a department page, tap **Email…** to tick several projects.
1. Choose **all tasks** or **open tasks only**, and check the To address (it's remembered) and subject. Edit the **message** above the summary, or tap **Clear for a straight report** to send just the report.
2. Tap **Copy & open email**. A new email opens with the To and Subject filled in.
3. Click in the message and press **Ctrl+V** (⌘V on a Mac). A formatted summary appears: status, owner, due date, progress, latest update and a task table.

**Print / Save as PDF** in the same window gives you a file to attach instead. It uses the same message (or none), and each project stays together on one page. In the print window, choose **Save as PDF** as the printer.

### Departments: colours, emoji and pictures

Each department has a colour. You'll see it on its tab, its Overview column, the edge of its project cards, and the banner and background of its page. Priority shows as a small **High** or **Low** label on cards; Medium has no label.
- **To change a department:** open its tab and tap **Edit department**. You can rename it, pick a colour, choose an emoji (or paste any emoji), or upload a picture. A picture is shrunk automatically and shows faintly behind the banner. **Back to first letter** removes the emoji or picture.
- **Projects** can have an optional icon too, set with **Icon** on the project page.
- **Background tint:** to turn off the coloured background on department pages, untick **Tint each department's page** in **Lists & backup**.

**New to the app?** Tap the **?** next to the app name for a one-screen intro: a diagram of the five levels (Department › Workstream › Sub-category › Project › Task), where to find things, and quick tips.

**Insights tab:** next to Overview. It shows five live charts: active work by department (split by status), due-date runway, workload by owner, task progress by project, and time since each project was last updated. Tap any bar, department, person or project to open that list; "‹ Insights" takes you back.

**Drill into the Overview numbers:** tap *Active projects*, *Overdue*, *Due in 7 days* or *Open tasks* at the top of the Overview. You'll get that list on its own, soonest due first. Tap a project to open it, or a task to edit it. The task window links to its project.

**Changing the app name:** **Lists & backup → App name**. The name shows at the top of every screen, in the browser tab, and on Excel and backup file names. Because it's saved with your data, it carries over to your other device when you restore a backup.

**Export to Excel:** tap **Export to Excel** on the Overview or a department page, or **Export tasks** on a project page.
- **What's included:** choose the entire planner or a department, then all its projects or just one.
- **Which sheets:** *Projects and their tasks* gives two sheets; *Tasks only* gives one row per task, with its project, department and workstream.
- **Finished items:** tick *Include finished* to add Done and Cancelled items.

Filters are turned on in each sheet. Export needs an internet connection the first time each session, because it loads a free Excel tool.

**Renaming or deleting a department:** go to **Lists & backup → Rename or delete a department**.
- *Rename:* pick the department, type the new name, tap **Rename**. Its projects, workstreams and sub-categories move with it. Typing the name of an existing department merges the two.
- *Delete:* choose whether its projects **move to** another department or **are deleted too** (with their tasks), then tap **Delete department**. You'll be asked to confirm. Download a backup first if you're deleting projects.

**Backup reminder:** the top-right corner says *Saved on this device · backup 2d ago*. When your last backup is 7 or more days old, it turns red and says **Backup due**. Tap it to go straight to the backup buttons.

**Important about browser storage:**
- Data lives in that one browser. Clearing your browser history or website data, using a private/incognito window, or switching browsers (e.g. Safari → Chrome) means that browser starts empty. Restore your latest backup to get it back.
- On iPhone, Safari can clear data for websites you haven't opened in about a week. Using the app from your home-screen icon and keeping regular backups protects you.
- Your OneDrive backups are the safe copy. OneDrive also keeps version history for each file.

---

## Giving the tracker to a colleague

Send them your GitHub address. They get the same app with **their own, empty tracker**: none of your data is on GitHub, and their data stays in their browser and their OneDrive.

The first time they open it they see **Set up a new tracker**:
1. Name the tracker (e.g. "Mandy's Ops"), type their name, and optionally list their departments, one per line.
2. Click **Create and save to my OneDrive folder** and pick an **empty folder of their own**, e.g. Documents › Ops Tracker. The app creates `tracker-data.json` there and saves every change to it. (Needs Chrome or Edge on a computer. **Just this browser for now** works anywhere; they can link a folder later in Lists & backup.)
3. They land on Focus with a few getting-started tips.

If they pick a folder that already has a tracker in it, such as a shared team folder holding yours, the app refuses and asks for another folder, so two people's trackers never get mixed.

When you upload a new version to GitHub, they get it the next time they refresh. Their data isn't affected.

## Editing the code later

All the code is in `index.html`. The script is split into numbered sections with plain-English headings:

| Section | What it controls | Safe to edit? |
|---|---|---|
| Colours (top of `<style>`) | The whole colour scheme, in light and dark mode. `--bg` is the soft green background | Yes, just change the colour codes |
| **1. Settings** | Statuses, priority names, default app name, "due soon" window (7 days), backup reminder (7 days), Focus size (`FOCUS_SIZE`) and "gone quiet" days (`QUIET_DAYS`), department colours, the emoji list, repeat and snooze options | Yes, this is the main place to tweak |
| 2. App state | The shape of the data | Read-only reference |
| 3. Helpers | Dates, formatting | Rarely |
| 4. Saving on this device | Where and how data is stored in the browser, the status message | With care |
| 5. Starting up | First load and the Welcome / Set up a new tracker screen | Rarely |
| 6. Router | Which screen shows for which address (`#focus`, `#overview`, `#done`, `#dept-finance`, `#project-…`, `#search/…`, `#lists`) | Rarely |
| **7a–7h. Views** | Overview board, Department view, Project Detail, Lists & backup, filtered lists (7e), Insights (7f), **Focus** (7g: Today, Follow-ups and how items are ranked), **Search results** (7h) and **Done** (7i: periods, the emailed list and its export) | Yes, for layout and wording changes |
| 8. Button clicks | What each button does | With care |
| 9. Quick add and Search | How typed words match Department › Workstream › Sub-category; the Add / Search tabs and the / shortcut | With care |
| 10. Pop-up forms | New project, task (with Do today, Waiting on, Repeats and Links), project links, Snooze, icon picker, Edit department | Yes, to add or remove fields |
| 11. Department rename / merge | Moving a department's projects, workstreams and sub-categories to a new name | With care |
| 12. Export to Excel | Which columns go into the Excel file (`projectCols`, `taskCols`) and their widths; the export window | Yes, to add, remove or reorder columns |
| **13. Quick intro** | The **?** help screen; edit the wording in `HELP_LEVELS`, `HELP_SCREENS` and `HELP_TIPS` | Yes, plain text |
| 14. Auto-save to a OneDrive folder | First-time set-up (`setupNew`), linking a folder, writing `tracker-data.json`, spotting newer backups (file name set by `LINKED_FILE` in section 1) | Avoid unless you know why |
| 15. Backup | Download, restore, first-time import | Rarely |
| 16. Email this project | The emailed summary's layout (`emailHtml`), copying it, opening the email, Print / Save as PDF, picking several projects | Yes, for wording and layout |

**How to make a change safely**
1. Download a backup first.
2. Edit `index.html` on GitHub (pencil icon) and **Commit changes**. The live app updates in about a minute; refresh the page.
3. Change one thing at a time.
4. If the app goes blank after a change, open `index.html` on GitHub → **History**, open the previous version, and copy it back. Code changes never touch your data, which stays in the browser.

**Easiest option:** give Claude `index.html` and describe the change in plain words ("add a Start Date field to projects", "show the latest update on board cards"), then upload the edited file back to GitHub.

**Adding a new field** (e.g. *Start date*) means touching three places: the project form in **section 10**, the Project Detail form in **section 7c**, and wherever you want it displayed (e.g. `projectCard` in **section 7a**).

**Keep the address the same.** Browser data belongs to the web address. If you rename the repository or move the app to a different address, download a backup first and restore it at the new address.

---

## Troubleshooting

| You see | Fix |
|---|---|
| **Welcome** screen on a device that had data | The browser's data was cleared or you're in a different browser or private window. Under **Already have a tracker?**, use **Link my OneDrive folder** or **Open a data file** and pick your latest backup. Don't use *Set up a new tracker*. |
| Red **Could not save on this device** | The browser refused to save (private mode or storage full). Download a backup right away, then open the app in a normal window. |
| Top-right says **Reconnect OneDrive folder** | Click it and allow access. Chrome needs your OK again after it restarts. |
| *Could not save to OneDrive folder* | Check the OneDrive app is running and the folder still exists; otherwise **Unlink folder** and link it again. |
| Phone and computer show different things | Expected: they only match after a backup and restore. Restore the newer backup onto the other device. |
| *Could not load the Excel tool* | Export needs internet (it loads SheetJS from cdn.jsdelivr.net). Check your connection or ask IT whether that site is blocked. |
| An urgent task isn't on Focus | Open it and tick **Do today**, or give it today's due date. It then shows under **Today** at the top of Focus. |
| Done shows ≈ dates | Those were finished before completion dates were recorded. Anything you tick off from now on keeps its real date. |
| A link won't save | Only links starting with `https://` are kept. Use **Copy link** in SharePoint or OneDrive. |
| Colleague sees "already has a tracker in it" | They picked a folder holding someone else's tracker. Make a new, empty folder of their own and pick that. |
| App is blank after an edit | Roll back `index.html` on GitHub (see above). |
| Pasting into the email gives plain text, or nothing | Click inside the message body before pressing Ctrl+V. If your email program still won't take it, use **Print / Save as PDF** and attach the file. |
| The new email doesn't open | Your computer has no default email program for links. Open a new email yourself and press Ctrl+V; the summary is already copied. |

**Privacy:** the app's code is public on GitHub, but your data isn't. It stays in your browsers and your OneDrive backups.
