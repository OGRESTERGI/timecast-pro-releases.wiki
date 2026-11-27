# 📊 Import Events from Google Sheets

Learn how to automatically import your event schedule from Google Sheets into TimeCast Pro.

---

## 🎯 What is Google Sheets Integration?

**Google Sheets Integration** allows you to:
- 📋 Create your event schedule in Google Sheets
- 🔄 Automatically import all presentations into TimeCast Pro
- ⏱️ Automatically set timers for each speaker
- ✅ Avoid manual data entry

---

## 📝 Step 1: Create Google Sheet

### Open new Google Sheet

1. Go to [sheets.google.com](https://sheets.google.com)
2. Click **+ New** (or Blank)
3. Give it a name: e.g., "Conference Schedule 2025"

### Download Template (Recommended!)

**The easiest way:** Download the ready-made template from TimeCast Pro!

1. **Open TimeCast Pro**
2. Go to **⚙️ Settings** → **Data** tab
3. Click **⬇️ Download Template**
4. Save the `TimeCast-Template.xlsx` file
5. Open it with **Excel** or upload to **Google Sheets**

The template includes:
- ✅ Correct column structure
- ✅ Automatic Duration calculation formula
- ✅ Example data
- ✅ Ready to use!

### ⏰ How to change the times in the template

In the downloaded Excel file the **Time column is a formula and is locked** - that is
deliberate. If you typed a time straight into it you would erase the formula and the
automatic scheduling would stop working.

There are two ways to change times:

| You want to... | Do this |
|----------------|---------|
| **Move the whole day** (e.g. start an hour later) | Edit cell **A3** (Start Time). Every marker shifts together. |
| **Change one single marker** | Type the new time in the **✏️ Set Custom Time** column for that row. |

The **Duration** column is also a formula - it works out each marker's length from the
gap to the next one, so you never fill it in yourself.

> 💡 The sheet is protected without a password. You *can* unlock it from
> **Review → Unprotect Sheet**, but anything you type over a formula is gone for good.

---

### Create the columns

TimeCast Pro reads these columns, in this order:

| Column | Contains | Required | Example |
|--------|----------|----------|---------|
| **A: Time** | Start time | ✅ Yes | 09:00 |
| **B: Speaker** | Speaker name | Optional | John Smith |
| **C: Title** | Presentation title | ✅ Yes | Opening Keynote |
| **D: Note** | Additional notes | Optional | Main hall |
| **E: Duration** | Leave empty - calculated automatically | - | |
| **F: Section** | Groups markers into sections | Optional | Morning Session |

**Important:**
- The first row must contain the headers: `Time`, `Speaker`, `Title`, `Note`, `Duration`, `Section`
- A row is imported only if it has **both a Time and a Title** (column C)
- Speaker and Title are **separate columns** - the speaker is shown first, then the title
- **Duration is AUTO-CALCULATED** by TimeCast Pro - you DON'T need a Duration column!
- TimeCast Pro calculates duration based on time difference between events

---

## 📋 Step 2: Fill in Data

### Example Schedule

```
| Time  | Speaker        | Title              | Note        |
|-------|----------------|--------------------|-------------|
| 09:00 | John Smith     | Opening Keynote    | MIT         |
| 09:30 | Mary Johnson   | Cloud Computing    | Microsoft   |
| 10:15 |                | BREAK              | Coffee      |
| 10:30 | Nick Thompson  | Blockchain         | IBM         |
```

### Automatic Duration Calculation

**TimeCast Pro automatically calculates duration!**

When you import this schedule:
- John Smith: 09:00 → 09:30 = **30 minutes** (auto-calculated)
- Mary Johnson: 09:30 → 10:15 = **45 minutes** (auto-calculated)
- BREAK: 10:15 → 10:30 = **15 minutes** (auto-calculated)
- Nick Thompson: 10:30 → next = **30 minutes** (default for last event)

**You don't need to create any formulas or Duration column!**

### Important Points

✅ **Time:**
- Format: `HH:MM` (24-hour) - use colon (:) not period (.)
- Examples: `09:00`, `14:30`, `18:45`
- **Important:** Always use `:` separator (e.g., `13:30` not `13.30`)
- **One day per sheet:** a timeline covers one day, `00:00`–`23:59`. A program that continues after midnight
  is not supported — TimeCast Pro warns you, because order and times after `00:00` may be wrong. For a
  multi-day event, use **one sheet (or Excel file) per day**.

✅ **Speaker** (column B):
- The speaker's name - shown before the title everywhere in the app
- Leave it empty for breaks and other non-speaker entries

✅ **Title** (column C):
- The presentation title. **Required** - a row without it is skipped
- For breaks: `BREAK` or `PAUSE`

✅ **Note:**
- Additional information
- Company name, topic details, etc.
- Can be empty

---

## 🔗 Step 3: Share the Google Sheet

1. In Google Sheets click **Share**
2. Under *General access* choose **Anyone with the link** → **Viewer**
3. **Copy the link** from your browser's address bar — the normal link of the sheet:

```
https://docs.google.com/spreadsheets/d/1AbC...xYz/edit#gid=0
```

⚠️ **Do not use "File → Share → Publish to web".** It produces a different kind of link
(`.../spreadsheets/d/e/2PACX-.../pub?output=csv`) that TimeCast Pro **cannot read** — the import
fails. Always paste the sheet's normal link.

ℹ️ TimeCast Pro reads the **first tab** of the sheet.

### Privacy

With **"Anyone with the link"**, anyone who has the link can open the sheet. Keep only the event
schedule there — no emails, phone numbers or other personal data.

---

## 📥 Step 4: Connect it in TimeCast Pro

1. **⚙️ Settings → Data** tab → **Google Sheets**
2. Paste the link
3. Click **🔗 Connect**

**Result:**
- ✅ The schedule is imported as markers on the timeline
- ✅ TimeCast Pro checks the sheet for changes **automatically every 30 seconds** — there is
  nothing to switch on

| Button | What it does |
|---|---|
| **🔗 Connect** | Imports the sheet and starts the automatic checks |
| **🔄 Refresh** | Checks the sheet **now**, without waiting |
| **🔌 Disconnect** | Stops the automatic checks (the imported markers stay) |

---

## 🔄 Live updates

While connected, every change in the sheet reaches TimeCast within about 30 seconds:

- Added a row → a new marker appears
- Changed a time → the marker moves
- Deleted a row → the marker is removed

Use it when the schedule may change during the day, or when several people edit the sheet.
When the schedule is final, you can **🔌 Disconnect** — the markers stay.

---

## ❌ Troubleshooting

### The import fails / nothing is imported

1. **Check the link type:** it must be the sheet's normal link
   (`.../spreadsheets/d/<long ID>/edit...`). A **"Publish to web"** link
   (`.../d/e/2PACX-...`) does **not** work.
2. **Check sharing:** **Share → Anyone with the link → Viewer**.
3. **Check the data is on the first tab** of the sheet.

### Some rows are missing

- A row is imported only if it has a **Time** and a **Title** (column C).
- Time as `HH:MM` with a colon (`13:30`, not `13.30`).
- The columns must be in this order: **Time | Speaker | Title | Note | Duration | Section**.

### Changes do not appear

- Wait up to **30 seconds**, or press **🔄 Refresh**.
- Make sure you are still connected (not **Disconnected**).
- Make sure the change was saved in Google Sheets.

---

## 💡 Best Practices

### Before the event

- ✅ Test the connection a day before with the real sheet
- ✅ Keep a backup: **Files → Full Conference Export (JSON)** (Ctrl+S)
- ✅ Check that the TimeCast computer has a stable internet connection

### During the event

- ✅ One person keeps the sheet open and edits it — the changes arrive by themselves
- ⚠️ Don't rename or reorder the column headers
- ⚠️ Avoid deleting the row of the talk that is running right now

### After the event

- ✅ **🔌 Disconnect** if you no longer want updates
- ✅ **Files → Full Conference Export (JSON)** to keep the whole event
- ✅ In Google Sheets: **File → Download → Microsoft Excel (.xlsx)** for a copy of the sheet

---

## 📋 Example: A conference day

```
| Time  | Speaker        | Title                    | Note        |
|-------|----------------|--------------------------|-------------|
| 09:00 |                | OPENING                  | Welcome     |
| 09:15 | John Smith     | AI in 2025               | MIT         |
| 10:00 | Mary Johnson   | Cloud Computing          | Microsoft   |
| 10:30 |                | BREAK                    | Coffee      |
| 11:00 | Nick Thompson  | Blockchain               | IBM         |
| 11:45 | Helen George   | Cybersecurity            | Cisco       |
| 12:30 |                | BREAK                    | Lunch       |
| 13:30 | Chris Parker   | 5G Networks              | Vodafone    |
| 14:00 | Sophia Davis   | IoT                      | Siemens     |
| 14:30 |                | BREAK                    | Coffee      |
| 15:00 | Andrew Wilson  | Quantum Computing        |             |
| 17:00 | Panel          | The Future of Technology |             |
| 17:30 |                | CLOSING                  | Q&A         |
```

Duration is calculated automatically from the times.

**During the event:** Nick Thompson is late and must start at 11:15 instead of 11:00 →
change `11:00` to `11:15` in the sheet → within about 30 seconds the marker moves in TimeCast
Pro (or press **🔄 Refresh**).

---

## 📞 Support

**Problems with Google Sheets?**
- 📧 Email: support@timecast.eu
- 📖 [FAQ](FAQ)
- 🐛 GitHub Issues: [Report Bug](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

**Include in your message:**
- A screenshot of the sheet (first rows)
- A screenshot of the error message
- TimeCast Pro version (**TimeCast™ Pro → About**, Ctrl+I)

---

**Next:** [Troubleshooting →](Troubleshooting)
