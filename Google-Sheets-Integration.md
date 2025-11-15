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

### Create the columns

The Google Sheet must have **exactly** these columns:

| Column | Contains | Example |
|--------|----------|---------|
| **A: Time** | Start time | 09:00 |
| **B: Duration** | Duration in minutes | 30 |
| **C: Speaker** | Speaker name | John Smith |
| **D: Title** | Presentation title | Artificial Intelligence in Education |
| **E: Company** | Company name | University of Athens |

**Note:** The first row (headers) must contain the column names.

---

## 📋 Step 2: Fill in Data

### Example Schedule

```
| Time  | Duration | Speaker        | Title                    | Company      |
|-------|----------|----------------|--------------------------|--------------|
| 09:00 | 30       | John Smith     | Artificial Intelligence  | MIT          |
| 09:30 | 45       | Mary Johnson   | Cloud Computing          | Microsoft    |
| 10:15 | 15       | BREAK          | Coffee Break             |              |
| 10:30 | 30       | Nick Thompson  | Blockchain Technology    | IBM          |
```

### Important Points

✅ **Time:**
- Format: `HH:MM` (24-hour)
- Examples: `09:00`, `14:30`, `18:45`

✅ **Duration:**
- Numbers only (minutes)
- Examples: `30`, `45`, `60`

✅ **Speaker:**
- Full name
- For breaks: `BREAK` or `PAUSE`

✅ **Title:**
- Presentation title
- For breaks: `Coffee`, `Lunch`, etc.

✅ **Company:**
- Company/organization name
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
   Time | Duration | Speaker | Title | Company
   ```
   - Must be **exactly** these
   - Upper/lowercase doesn't matter

2. **Check the data:**
   - **Time**: Format `HH:MM` (e.g., `09:00`)
   - **Duration**: Numbers only (e.g., `30`)
   - **Speaker**: Text
   - **Title**: Text
   - **Company**: Text (can be empty)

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

```
| Time  | Duration | Speaker        | Title                    | Company      |
|-------|----------|----------------|--------------------------|--------------|
| 09:00 | 15       | OPENING        | Welcome                  | Organizing Committee |
| 09:15 | 45       | John Smith     | AI in 2025               | MIT          |
| 10:00 | 30       | Mary Johnson   | Cloud Computing Trends   | Microsoft    |
| 10:30 | 30       | BREAK          | Coffee                   |              |
| 11:00 | 45       | Nick Thompson  | Blockchain for Beginners | IBM          |
| 11:45 | 45       | Helen George   | Cybersecurity            | Cisco        |
| 12:30 | 60       | BREAK          | Lunch Break              |              |
| 13:30 | 30       | Chris Parker   | 5G Networks              | Vodafone     |
| 14:00 | 30       | Sophia Davis   | IoT Applications         | Siemens      |
| 14:30 | 30       | BREAK          | Coffee                   |              |
| 15:00 | 45       | Andrew Wilson  | Quantum Computing        | Google       |
| 15:45 | 30       | Kate Mitchell  | AR/VR in Education       | Meta         |
| 16:15 | 45       | David Stevens  | Green Computing          | Dell         |
| 17:00 | 30       | Panel          | The Future of Technology |              |
| 17:30 | 30       | CLOSING        | Q&A & Farewell           | Organizing Committee |
```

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
