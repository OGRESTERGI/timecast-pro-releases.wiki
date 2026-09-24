# 🎬 vMix Integration

Show the TimeCast Pro timer inside your vMix production — as a ready-made title with colours
and speaker messages, or as plain text.

---

## 🤔 How it works (read this first)

TimeCast Pro does **not** push anything into vMix. It is the other way round:
**vMix reads the timer from TimeCast** through a vMix **Data Source**, once per second.

That means:
- You do **not** need to type an input name into TimeCast.
- You do **not** need the vMix Web Controller / API to show the timer.
  (The API is only used for the optional *vMix → TimeCast* features further down.)

There are two ways to feed the timer to vMix. Pick one:

| | ⭐ Ready-made title (CSV) | Timer API URL |
|---|---|---|
| What vMix shows | Event title, time, status, speaker message | The time only |
| Time colour | White → orange → red, automatically | One fixed colour |
| vMix on the **same** computer | ✅ | ✅ |
| vMix on **another** computer | ❌ (it reads a local file) | ✅ (works over the network) |
| Available from | **v12.14.13** | all versions |

---

## ⭐ Method 1 — Ready-made TimeCast title (recommended)

*Requires TimeCast Pro **v12.14.13 or later**, with vMix on the same computer.*

TimeCast Pro writes two things into **`Documents\TimeCast Pro\`**:
- **`TimeCast Timer.gtzip`** — a ready-made vMix title. You never have to open the Title Designer.
- **`vmix-display.csv`** — the live data, updated every second.

The exact folder is also shown in TimeCast Pro under **Help → System Status**.

💡 **Inside the app there is an illustrated version of these steps:**
**⚙️ Settings → vMix tab → "App → vMix" → "📖 Colored timer with message (CSV): step-by-step guide"**.

### Step 1 — Add the title to vMix

**Add Input → Title → Browse** → select **`TimeCast Timer.gtzip`** → **Open → OK**.

![Add Input, Title, Browse to TimeCast Timer.gtzip](images/vmix/01-add-input-title-browse.png)

### Step 2 — Open the Title Editor

**Right-click** the new input → **Title Editor**.

![Right-click the input, then Title Editor](images/vmix/02-right-click-title-editor.png)

ℹ️ At this point the input shows `00:00` and placeholder text. That is normal — no data is
connected yet.

### Step 3 — Add the CSV as a data source

**Data Source → Manage → (+) → Excel/CSV → Settings**.

![Data Sources window with an Excel/CSV source](images/vmix/03-data-sources-add-excel-csv.png)

In this window:
- **Update data every 1000 Milliseconds** — leave it at **1000**. A higher value makes vMix lag
  behind the timer.
- The **pause button (⏸)** next to it stops vMix from reading the file. If it is pressed, the
  **time freezes** while everything else still looks fine — the most common cause of
  "the clock is stuck in vMix".
- After Step 4 you come back here. This window does not close by itself — close it, then do Step 5.

### Step 4 — Point it at the file, and tick the box

**Browse** → select **`vmix-display.csv`** (in `Documents\TimeCast Pro\`).

- ☑️ **Use first row as column names** — **required**
- ☐ **Convert rows to columns** — leave **unticked**

Then **OK**.

![Edit Data Source with Use first row as column names ticked](images/vmix/04-data-source-settings-first-row.png)

🔴 **This checkbox is the single most important setting.** Without it vMix treats the header row
as data, and every field in the title gets the wrong value (see *Troubleshooting* below).

### Step 5 — Connect every field at once

Back in the Title Editor's **Data Source** window, set:

| Setting | Value |
|---|---|
| Data Source | Excel/CSV |
| Table | Sheet1 |
| Column | **Auto** |
| Row | Selected |
| Format | `{0}` |

Tick ☑️ **Apply to all Fields in this Title**, then **OK**.

![Data Source window with Column Auto and Apply to all Fields ticked](images/vmix/05-title-editor-data-source-auto-apply-all.png)

✅ **How you know it worked:** the **Preview** box shows a real value, e.g. `ΤΕΛΟΣ ΧΡΟΝΟΥ` or
`▶️ ΕΚΤΕΛΕΣΗ`. If Preview is empty, or shows a column name such as `Status`, go back to Step 4.

Why one click is enough: every text field in the title has exactly the same name as a column in
the file, so **Auto** matches them all.

### What the title shows

| Field | Content |
|---|---|
| **Title** | The event title from TimeCast |
| **Time** | Remaining time — **white** normally, **orange** below the warning threshold, **red** when time is up / overtime |
| **Status** | `▶️ ΕΚΤΕΛΕΣΗ` (running) · `⏸️ ΠΑΥΣΗ` (paused) · `⏹️ ΕΤΟΙΜΟ` (reset, not started) · `⚠️ ΠΡΟΣΟΧΗ - ΛΙΓΟΣ ΧΡΟΝΟΣ` · `🚨 ΤΕΛΟΣ ΧΡΟΝΟΥ 🚨` |
| **Message** | The message you send to the speaker (wraps onto several lines, and shrinks to fit if it is very long) |

ℹ️ The status texts are currently always in Greek, whatever the app language.

The colour change needs **no vMix API**: the title holds three time fields in the same spot
(white, orange, red) and the file fills only one of them at a time.

The CSV has more columns you can use in your own titles: `TimeLong` (`00:14:33`), `Progress`
(a text progress bar), `Percent`, `Overtime` (seconds over time).

### Customising the title

You can change colours, fonts and positions in the vMix Title Designer. TimeCast Pro copies
`TimeCast Timer.gtzip` **only if it is missing**, so your changes are never overwritten.

⚠️ vMix keeps a title in memory. If you replace the `.gtzip` file on disk, an input that is
already open does **not** change — remove the input and add it again (Steps 1-5).

---

## 🌐 Method 2 — Timer API URL (time only, works across the network)

Use this when vMix runs on a **different computer**, or when you only need the numbers.

1. In TimeCast Pro: **⚙️ Settings → vMix tab → "App → vMix (Timer Export)"**.
   Copy the **Timer API URL** shown there. It looks like:
   `http://192.168.1.50:3000/api/timer/text`
2. In vMix: **Add Input → Title** → choose any title with a text field.
3. **Right-click** the input → **Title Editor → Data Source → Manage**.
4. **(+) → Text** → paste the URL → **OK**, then close the next window.
5. In the Data Source window choose the **Text** source → **OK**.

The URL returns only the time, e.g. `14:33`, or `+1:05` when the speaker is in overtime.
While a Questions or Quiz timer is running, it shows that timer instead of the main one.

Tips:
- Both computers must be on the **same network**, and Windows Firewall on the TimeCast PC must
  allow port **3000**.
- Test the URL in a browser on the vMix computer first — you should see the time as plain text.

---

## 🔁 Optional: vMix → TimeCast Pro

These features go the other way: TimeCast reads from vMix. They **do** need the vMix Web API.

**Enable the vMix API:** vMix → **Settings → Web Controller** → ✅ **Enable Web Controller**
(default port **8088**).

**Connect TimeCast:** **⚙️ Settings → vMix tab → "vMix → App (Video Timer)"** → enter the vMix
computer's **Host** (IP) and **Port** → **📡 Apply IP**. Or press **🔍 Auto-Discover** to find vMix
on the network.

### Video Timer

When a video plays in vMix, TimeCast Pro can show its **remaining time** as a second timer.
Turn it on with ✅ **Enable vMix Video Timer**.

### Tally (is the timer on air?)

TimeCast Pro watches whether your timer input is on **Program** (live) or **Preview** in vMix and
shows it in its status strip.

To know which vMix input is "the timer", TimeCast uses the **Timer Input** list in
*"App → vMix (Timer Export)"*:
- **🔍 Auto-detect** (default) — picks the input whose name contains e.g. *TimeCast*. An input
  created from `TimeCast Timer.gtzip` is detected automatically.
- Or choose the input yourself from the list (**🔄** refreshes it).

ℹ️ Tally is **information only** — it does not start or stop the timer.

---

## ❌ Troubleshooting

### Every field shows the wrong thing, and white/orange/red text sit on top of each other

![What the title looks like without Use first row as column names](images/vmix/wrong-result-without-column-names.png)

**Cause:** *Use first row as column names* is not ticked (Method 1, Step 4).
The title and the file are fine. **Data Source → Manage → Settings** → tick the box → OK.

### The time is frozen, but title/status/message look fine

**Cause:** the **pause (⏸)** button in vMix's *Data Sources* window is pressed, so vMix stopped
reading the file. Press it again. Also check that *Update data every* is **1000** ms.

### Preview is empty, or shows a column name like `Status`

Go back to Method 1, Step 4 (the checkbox) and Step 5 (**Column: Auto**).

### I cannot find `vmix-display.csv` or `TimeCast Timer.gtzip`

- They appear in `Documents\TimeCast Pro\` after TimeCast Pro has **started once**.
- The ready-made title and the CSV require **v12.14.13 or later**. Check your version under
  **TimeCast™ Pro → About** (Ctrl+I), and update with **Help → Check for Updates**.
- **Help → System Status** shows the exact path on your computer.

### vMix is on another computer and cannot open the file

The CSV is a file on the TimeCast computer. Use **Method 2 (Timer API URL)** instead.

### The Timer API URL does not work from the vMix computer

- Open the URL in a browser on the vMix computer. If it does not load, it is a network issue,
  not a vMix issue.
- Both PCs must be on the same network; allow port **3000** in Windows Firewall on the TimeCast PC.
- The IP in the URL is the **TimeCast** computer's IP — the Settings panel detects it for you.

### "vMix → App": Auto-Discover finds nothing / status shows Offline

- vMix → Settings → Web Controller → ✅ **Enable Web Controller**.
- The port in TimeCast must match the one in vMix (usually **8088**).
- Test in a browser: `http://<vMix-IP>:8088` should open the vMix Web Controller.

---

## 📞 Need Help?

- **[Troubleshooting Guide](Troubleshooting)**
- **[FAQ](FAQ)**
- **Email:** support@timecast.eu

---

**Next:** [Google Sheets Integration →](Google-Sheets-Integration)
