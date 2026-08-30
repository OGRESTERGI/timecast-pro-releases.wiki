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
2. Go to **Settings** → **External Data** section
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

## 🌐 Step 3: Publish the Google Sheet

### Make the Sheet "Public"

1. Click **File** → **Share** → **Publish to web**
2. In the dialog that opens:
   - **Link**: Select the sheet you want (e.g., "Sheet1")
   - **Format**: Select **Comma-separated values (.csv)**
3. Click **Publish**
4. **Copy the URL** that appears

**Example URL:**
```
https://docs.google.com/spreadsheets/d/e/2PACX-1vQ.../pub?output=csv
```

### Privacy Settings

**Important:** "Publish to web" makes the sheet **public**. Don't include sensitive data!

---

## 📥 Step 4: Import into TimeCast Pro

### Method 1: Auto-Monitor (Automatic Updates)

1. **Open TimeCast Pro**
2. **Menu** → **File** → **Import from Google Sheets**
3. **Paste the URL** you copied
4. **Enable "Auto-monitor"**:
   - ✅ Check the box **"Monitor for changes"**
   - Interval: `60 seconds` (default)
5. **Click "Import"**

**Result:**
- ✅ All presentations imported automatically
- ✅ TimeCast Pro checks for changes every 60 seconds
- ✅ If you change the Google Sheet → automatic update!

### Method 2: One-Time Import

1. **Menu** → **File** → **Import from Google Sheets**
2. **Paste the URL**
3. **DON'T** enable "Auto-monitor"
4. **Click "Import"**

**Result:**
- ✅ All presentations imported once
- ❌ No automatic updates
- To re-import: Click "Import" again

---

## 🔄 Auto-Monitor (Live Updates)

### How Does It Work?

When you enable **Auto-monitor**:

1. **Every 60 seconds** (default):
   - TimeCast Pro downloads the Google Sheet
   - Checks for changes
   - If it finds new data → updates automatically

2. **Status Display**:
   ```
   📡 Monitoring: https://docs.google.com/.../pub?output=csv
   🔄 Last check: 2 seconds ago
   ✅ Up to date
   ```

3. **What happens if you change the Sheet?**
   - Added new presentation → Appears automatically
   - Changed time → Updates automatically
   - Deleted presentation → Removed automatically

### When to Use Auto-Monitor?

✅ **Use it when:**
- The event is in progress (live event)
- The schedule may change
- Multiple people are editing the Google Sheet

❌ **DON'T use it when:**
- The schedule is final
- You don't have stable internet
- You want to avoid automatic changes

---

## ⚙️ Settings

### Change Interval (Check Time)

**Default:** 60 seconds

**How to change:**
1. **Menu** → **Settings** → **Google Sheets**
2. **Monitor Interval**: Choose:
   - `30 seconds` - Fast updates
   - `60 seconds` - Normal (recommended)
   - `120 seconds` - Slow (less internet usage)
   - `300 seconds` - Very slow (5 minutes)

**Recommendation:** Use 60 seconds for the best balance.

### Disable Auto-Monitor

**Method 1: From Settings**
1. **Menu** → **Settings** → **Google Sheets**
2. **Click "Stop Monitoring"**

**Method 2: From Import Dialog**
1. **File** → **Import from Google Sheets**
2. **Uncheck "Monitor for changes"**
3. **Click "Import"**

---

## ❌ Troubleshooting

### Error: "Failed to fetch Google Sheet"

**Cause:** The URL is not valid or the sheet is not public

**Solution:**
1. **Check the URL:**
   - Must end with `/pub?output=csv`
   - Example: `https://docs.google.com/spreadsheets/d/e/2PACX-.../pub?output=csv`

2. **Check if it's public:**
   - Google Sheets → **File** → **Share** → **Publish to web**
   - Make sure it says **"Published to the web"**

3. **Test the URL in browser:**
   - Copy the URL
   - Open in new tab
   - Should download a .csv file

---

### Error: "Invalid CSV format"

**Cause:** The Google Sheet doesn't have the correct columns

**Solution:**
1. **Check the headers (first row):**
   ```
   Time | Title | Note
   ```
   or
   ```
   Time | Speaker | Note
   ```
   - Must have exactly **3 columns**
   - Upper/lowercase doesn't matter
   - **NO Duration column needed!**

2. **Check the data:**
   - **Time**: Format `HH:MM` (e.g., `09:00`)
   - **Title/Speaker**: Text (speaker name or title)
   - **Note**: Text (can be empty)

---

### Error: "Auto-monitor stopped"

**Cause:** Lost internet connection or Google Sheet was deleted

**Solution:**
1. **Check internet:**
   - Open browser → visit [google.com](https://google.com)
   - If it loads → internet OK

2. **Check Google Sheet:**
   - Open the sheet URL in browser
   - If shows "404 Not Found" → sheet was deleted or URL changed

3. **Restart monitoring:**
   - **File** → **Import from Google Sheets**
   - Paste the new URL
   - Enable "Monitor for changes"
   - Click "Import"

---

### Problem: "Changes not appearing"

**Cause:** Google Sheets cache or TimeCast Pro cache

**Solution:**
1. **Wait 60 seconds:**
   - Auto-monitor checks every 60 seconds
   - Changes will appear at next check

2. **Manual refresh:**
   - **File** → **Import from Google Sheets**
   - **Click "Refresh Now"**

3. **Clear cache:**
   - Google Sheets → **File** → **Version history** → **See version history**
   - Check if the change was saved
   - If yes, do manual refresh in TimeCast Pro

---

## 💡 Best Practices

### Before the Event

✅ **Test the import 1-2 days before:**
- Create test Google Sheet
- Import into TimeCast Pro
- Verify all data is correct

✅ **Make backup:**
- **File** → **Export** → **Export to Excel**
- Keep an offline copy

✅ **Check internet:**
- Make sure you have stable connection
- Test Auto-monitor in live conditions

### During the Event

✅ **Use Auto-monitor:**
- Enable monitoring
- Interval: 60 seconds

✅ **Keep Google Sheet open:**
- One person can make real-time changes
- Changes appear automatically in TimeCast Pro

✅ **Careful with changes:**
- Don't delete presentations that are in progress
- Don't change headers (Time, Duration, etc.)

### After the Event

✅ **Disable Auto-monitor:**
- **Settings** → **Google Sheets** → **Stop Monitoring**

✅ **Save the schedule:**
- **File** → **Export** → **Export to Excel**
- Keep for archive

✅ **Backup Google Sheet:**
- **File** → **Download** → **Microsoft Excel (.xlsx)**

---

## 📋 Example: Full Event Scenario

### Scenario: Technology Conference

**Schedule:**
- **Duration:** 09:00 - 18:00
- **Speakers:** 12 presentations
- **Breaks:** 3 breaks
- **Presentation time:** 30-45 minutes

### Step 1: Create Google Sheet

**Option A: Download Template (Recommended)**
1. Open TimeCast Pro → Settings → External Data
2. Click **⬇️ Download Template**
3. Upload to Google Sheets

**Option B: Create from Scratch**

```
| Time  | Speaker        | Title            | Note         |
|-------|----------------|------------------|--------------|
| 09:00 |                | OPENING          | Welcome      |
| 09:15 | John Smith     | AI in 2025       | MIT          |
| 10:00 | Mary Johnson   | Cloud Computing  | Microsoft    |
| 10:30 |                | BREAK            | Coffee       |
| 11:00 | Nick Thompson  | Blockchain       | IBM          |
| 11:45 | Helen George   | Cybersecurity    | Cisco        |
| 12:30 |                | BREAK            | Lunch Break  |
| 13:30 | Chris Parker   | 5G Networks - Vodafone   |
| 14:00 | Sophia Davis   | IoT - Siemens            |
| 14:30 | BREAK          | Coffee                   |
| 15:00 | Andrew Wilson  | Quantum Computing        |
| 15:45 | Kate Mitchell  | AR/VR in Education       |
| 16:15 | David Stevens  | Green Computing - Dell   |
| 17:00 | Panel          | The Future of Technology |
| 17:30 | CLOSING        | Q&A & Farewell           |
```

**Note:** Duration is auto-calculated by TimeCast Pro! Just enter Time and it calculates the rest.

### Step 2: Publish to Web

1. **File** → **Share** → **Publish to web**
2. **Format:** CSV
3. **Copy URL:**
   ```
   https://docs.google.com/spreadsheets/d/e/2PACX-1vQxxx/pub?output=csv
   ```

### Step 3: Import into TimeCast Pro

1. **File** → **Import from Google Sheets**
2. **Paste URL**
3. **✅ Enable "Monitor for changes"** (60 seconds interval)
4. **Click "Import"**

**Result:**
- ✅ 15 events imported
- ✅ Timers automatically set
- ✅ Auto-monitoring active
- ✅ Ready for live event!

### Step 4: During the Event

**Scenario:** Nick Thompson is delayed, needs to go at 11:15 instead of 11:00.

**Solution:**
1. Open Google Sheet
2. Change time: `11:00` → `11:15`
3. **Wait 60 seconds**
4. TimeCast Pro updates automatically!

---

## 📞 Support

**Problems with Google Sheets Import?**
- 📧 Email: support@timecast.eu
- 📖 FAQ: [FAQ](FAQ)
- 🐛 GitHub Issues: [Report Bug](https://github.com/OGRESTERGI/timecast-pro-releases/issues)

**Include in your message:**
- The Google Sheets URL (if public)
- Screenshot of Google Sheet
- Screenshot of error message
- TimeCast Pro version (Help → About)

---

**Next:** [Troubleshooting →](Troubleshooting)
