# 🎬 vMix Integration

Show the TimeCast Pro timer inside your vMix production — as a ready-made title with several
fields at once (time, status, event title, message to the speaker), or as the time only.

---

## 🤔 How it works (read this first)

TimeCast Pro does **not** push anything into vMix. It is the other way round:
**vMix reads the timer from TimeCast** through a vMix **Data Source**, once per second.

That means:
- You do **not** need to type an input name into TimeCast.
- You do **not** need the vMix Web Controller / API to show the timer.
  (The API is only used for the optional *vMix → TimeCast* features further down.)

There are two ways to feed the timer to vMix. Pick one:

| | ⭐ Full title (CSV URL) | Time only (Text URL) |
|---|---|---|
| What vMix shows | Several fields at once: time, status, event title, message to the speaker | The time only |
| Time colour | White → orange → red, automatically | One fixed colour |
| vMix on the **same** computer | ✅ | ✅ |
| vMix on **another** computer | ✅ (over the network) | ✅ (over the network) |
| Available from | **v12.14.14** (v12.14.13: same computer only, via a local file) | all versions |

---

## ⭐ Method 1 — Full title (CSV URL, recommended)

*Requires TimeCast Pro **v12.14.14 or later**. Works with vMix on this computer or on any other
computer on the same network.*

You need two things:
- **The data URL** — `http://<TimeCast-IP>:3000/api/vmix/display.csv`, updated every second.
  The exact URL, with your IP, is shown in **⚙️ Settings → vMix tab → "App → vMix" →
  "📊 Full title (CSV)"**.
- **The ready-made title `TimeCast Timer.gtzip`** — you never have to open the Title Designer.
  On the TimeCast computer it is in `Documents\TimeCast Pro\`. On another computer, open
  `http://<TimeCast-IP>:3000/vmix/TimeCast%20Timer.gtzip` in a browser there to download it.

vMix on another computer: both PCs must be on the same network, and Windows Firewall on the TimeCast computer must allow TimeCast Pro: click **Allow** in the Windows prompt when it starts ([details](Troubleshooting#problem-phones-or-other-computers-cannot-connect)).

💡 **Inside the app there is an illustrated version of these steps, with your URLs filled in:**
**⚙️ Settings → vMix tab → "App → vMix" → "📖 Step-by-step guide with screenshots"**.

### Step 1 — Add the title to vMix

**Add Input → Title → Browse** → select **`TimeCast Timer.gtzip`** → **Open → OK**.
(vMix on another computer: browse to the file you downloaded.)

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
- The **pause button (⏸)** next to it stops vMix from reading the data. If it is pressed, the
  **time freezes** while everything else still looks fine — the most common cause of
  "the clock is stuck in vMix".
- After Step 4 you come back here. This window does not close by itself — close it, then do Step 5.

### Step 4 — Enter the data URL, and tick the box

In **URL/Filename** type the data URL, e.g. `http://192.168.1.50:3000/api/vmix/display.csv`
(use the one shown in TimeCast's vMix settings — do **not** use Browse).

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

✅ **How you know it worked:** the **Preview** box shows a real value, e.g. `🚨 TIME UP 🚨` or
`▶️ RUNNING`. If Preview is empty, or shows a column name such as `Status`, go back to Step 4.

Why one click is enough: every text field in the title has exactly the same name as a column in
the data, so **Auto** matches them all.

### What the title shows

| Field | Content |
|---|---|
| **Title** | The event title from TimeCast |
| **Time** | Remaining time — **white** normally, **orange** below the warning threshold, **red** when time is up / overtime |
| **Status** | `▶️ RUNNING` · `⏸️ PAUSED` · `⏹️ READY` (reset, not started) · `⚠️ TIME RUNNING OUT` (below the warning threshold) · `🚨 TIME UP 🚨` |
| **Message** | The message you send to the speaker (wraps onto several lines, and shrinks to fit if it is very long) |

ℹ️ The status texts are always in English, whatever the app language (from v12.14.14;
v12.14.13 wrote them in Greek).

The colour change needs **no vMix API**: the title holds three time fields in the same spot
(white, orange, red) and the data fills only one of them at a time.

The CSV has more columns you can use in your own titles: `TimeLong` (`00:14:33`), `Progress`
(a text progress bar), `Percent`, `Overtime` (seconds over time).

### Customising the title

You can change colours, fonts and positions in the vMix Title Designer. TimeCast Pro copies
`TimeCast Timer.gtzip` **only if it is missing**, so your changes are never overwritten.

⚠️ vMix keeps a title in memory. If you replace the `.gtzip` file on disk, an input that is
already open does **not** change — remove the input and add it again (Steps 1-5).

---

## 📡 Method 2 — Time only (Text URL)

Use this when you only need the numbers, in a title of your own.

1. In TimeCast Pro: **⚙️ Settings → vMix tab → "App → vMix" → "📡 Time only (Text)"**.
   Copy the **Timer API URL** shown there. It looks like:
   `http://192.168.1.50:3000/api/timer/text`
2. In vMix: **Add Input → Title** → choose any title with a text field.
3. **Right-click** the input → **Title Editor → Data Source → Manage**.
4. **(+) → Text** → paste the URL → **OK**, then close the next window.
5. In the Data Source window choose the **Text** source → **OK**.

The URL returns only the time, e.g. `14:33`, or `+1:05` when the speaker is in overtime.
While a Questions or Quiz timer is running, it shows that timer instead of the main one.

Tips:
- Both computers must be on the **same network**, and Windows Firewall on the TimeCast computer must allow TimeCast Pro: click **Allow** in the Windows prompt when it starts ([details](Troubleshooting#problem-phones-or-other-computers-cannot-connect)).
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

When a video plays in vMix, TimeCast Pro shows an **overlay** in the admin panel and on the timer
display, with the video's **remaining time** and details — so the operator and the speaker know
what is playing and when it ends. Turn it on with ✅ **Enable vMix Video Timer**.

### Tally (is the timer on air?)

TimeCast Pro watches whether your timer title is on **Program** (live — red) or **Preview**
(green) in vMix and shows it in the LCD strip.

To know which vMix input is "the timer", TimeCast uses the **Timer Input** list at the bottom of
*"App → vMix"*:
- **🔍 Auto-detect** (default) — picks the input whose name contains *TimeCast* or *Timer*. An
  input created from `TimeCast Timer.gtzip` is detected automatically.
- With several timer titles in vMix, choose the right one from the list (**🔄** refreshes it).

ℹ️ Timer Input does **not** decide which title receives the data — that is set in each title's
Data Source inside vMix. Tally is **information only**: it does not start or stop the timer.

---

## ❌ Troubleshooting

### Every field shows the wrong thing, and white/orange/red text sit on top of each other

![What the title looks like without Use first row as column names](images/vmix/wrong-result-without-column-names.png)

**Cause:** *Use first row as column names* is not ticked (Method 1, Step 4).
The title and the data are fine. **Data Source → Manage → Settings** → tick the box → OK.

### The time is frozen, but title/status/message look fine

**Cause:** the **pause (⏸)** button in vMix's *Data Sources* window is pressed, so vMix stopped
reading the data. Press it again. Also check that *Update data every* is **1000** ms.

### Preview is empty, or shows a column name like `Status`

Go back to Method 1, Step 4 (the checkbox) and Step 5 (**Column: Auto**).

### I cannot find `TimeCast Timer.gtzip`, or the CSV URL does not exist

- On the TimeCast computer the title appears in `Documents\TimeCast Pro\` after TimeCast Pro has
  **started once**. On another computer, download it from
  `http://<TimeCast-IP>:3000/vmix/TimeCast%20Timer.gtzip`.
- The CSV URL requires **v12.14.14 or later**. Check your version under
  **TimeCast™ Pro → About** (Ctrl+I), and update with **Help → Check for Updates**.

### A URL (CSV or Timer API) does not work from the vMix computer

- Open the URL in a browser on the vMix computer. If it does not load, it is a network issue,
  not a vMix issue.
- Both PCs must be on the same network; Windows Firewall on the TimeCast computer must allow TimeCast Pro: click **Allow** in the Windows prompt when it starts ([details](Troubleshooting#problem-phones-or-other-computers-cannot-connect)).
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
