# ❓ Questions System

Let the audience send questions to the speakers from their phones, moderate them, and show the
chosen question on the timer screen.

---

## 📖 How it works

1. The audience scans a **QR code** and fills in a short form on their phone.
2. You moderate the questions in the **🎛️ Q&A Admin** page.
3. When you **Display** a question, it appears on the timer screen, and a question timer can start.

There is nothing to "enable" first — only open or close **acceptance**.

---

## 🚀 Quick setup

1. **Open acceptance** with the questions button on the main screen (green = accepting,
   red = closed).
2. **Open the Q&A Admin** from the QR codes and links area of the main screen
   (**🎛️ Open Q&A Admin**) — on this computer or on a tablet / second computer on the network.
3. **Show the QR code** to the audience:
   - **📍 Local** — works for phones on the **same network** as TimeCast.
   - **🌐 Remote** — works from **anywhere** (mobile data too), through timecast.eu.
     See [Remote Questions QR](#-remote-questions-qr).

ℹ️ In Core Mode (after the trial, without a licence) questions cannot be accepted.

---

## 📱 The audience form

| Field | Notes |
|---|---|
| **Name** | |
| **Company** | |
| **Department** | |
| **E-Mail** | |
| **Question to** | One of the speakers of the timeline, or **General question (all)** |
| **Subject** | |
| **Question** | The text of the question |

**Which fields are required** is up to you: tick **Name / Company / Dept / Email / Speaker** in the
Q&A Admin (*Required participant info*).

When a question is on screen, the form shows it as **📺 Currently Discussing**, and the audience
can **Upvote** it.

**Language (v14.4+):** each participant picks the form's language on their own phone, from **24 languages**
(the official EU languages — Greek, English, French, German, Spanish, Italian and the rest). The choice is
remembered on that phone, and every message of the form follows it — including "please fill in the
required fields" and the browser's own hints for an empty field or a wrong e-mail address. Questions arrive in the
Q&A Admin exactly as typed, whatever language the form was in.

---

## 🎛️ Moderating in the Q&A Admin

### Actions on each question

| Action | What it does |
|---|---|
| **Approve** | Accepts the question |
| **Reject** | Rejects it |
| **Display** | Shows it on the timer screen (and starts the question timer — see below) |
| **Hide** | Takes it off the screen |
| **Answered** | Marks it as answered (orally) |
| **Edit** | Corrects the text |
| **Delete** | Removes it |

### Filters, sorting, statistics

- **Filters:** All · Pending approval · Approved · Rejected · Answered
- **Sorting:** Newest first · Oldest first · By company · By speaker (recipient)
- **📊 Statistics:** totals, status breakdown, questions per speaker, top companies, active forms

There is no archive and no manual re-ordering. **🗑️ Delete All** removes all questions (it asks
for confirmation).

---

## ⏱️ Question timer

When you **Display** a question, a separate **question timer** starts:

- **Time:** 1–30 minutes per question (default **3**) — set it in the Q&A Admin
  (*Automatic questions Time*).
- It turns to the warning colour at **60 seconds** left.
- After 0:00 it **keeps counting the overtime** until you hide the question, cancel it or show the
  next one — it does not reset by itself.
- Tick **Managed by Admin** if you do **not** want an automatic question timer — the time is then
  controlled from the main admin screen.

---

## 📤 Export

**📊 Export Excel** and **PDF Export** in the Q&A Admin.

**Upvotes in exports:** the *Upvotes* column counts **every** vote a question received — both
from people on your local WiFi and from those who scanned the QR code. It matches the number
shown on screen in Questions Admin.

> ℹ️ **Before v12.14.1** the exported reports counted only votes cast from the local network.
> Votes from QR participants were missing, so a question voted entirely from phones could be
> exported as `0`. The figure on screen was always correct — only the reports were affected.
> If you kept reports from an earlier version, re-export them from this version to get the
> real numbers.

---

## 🌐 Remote Questions QR

During the **30-day trial** or with a **Pro license**, the audience can send questions from
**anywhere** — not only from your WiFi — by scanning the Remote QR.

**How it works:**
- Questions travel through the **timecast.eu** relay server.
- The QR opens a hosted form at `timecast.eu/questions/<session code>`.
- A session stays active for **7 days**, or until you create a new QR.
- **When it expires**, the relay stops accepting questions, and (v12.14.16+) the Q&A Admin and the QR display
  page show **⏰ Session expired, create new** instead of the QR. Press **🔄 Generate New QR**
  (it deletes the old questions — export them first if you need them).

**Setup:** in the Q&A Admin choose **🌐 Remote Questions QR** and show the QR to the audience.

> ⚠️ **"Generate New QR" starts a completely fresh session.** It **deletes all existing
> questions** and invalidates the previous QR code — anyone still holding the old code can
> no longer submit. The app asks you to confirm before doing this.
>
> Use it between sessions or events, not to "refresh" a QR that is already working. A working
> QR needs no refreshing: it stays valid for 7 days and survives app restarts.

**Requirements:**
- ✅ Active 30-day trial **or** Pro license (not available in Core Mode)
- ✅ Internet connection on the TimeCast Pro computer
- ❌ No firewall configuration needed (outbound connection only)

If the remote session is not available (Core Mode, no internet), use the **📍 Local** QR —
phones on the same network can still send questions.

### 📶 If the internet drops during the event (v13.2+)

The online session is **never** lost because of a connection problem. It ends only after
**7 days** or when you press **🔄 Generate New QR**. **Do not press Generate New QR** to "fix" a
connection problem — wait, and the **same** QR comes back by itself.

- **The venue Wi-Fi / network works but there is no internet:** the projector automatically shows
  the **📍 Local QR** (within ~20 seconds), so people in the room can keep sending questions over the venue
  network. The Q&A Admin shows **⚠️ No connection to timecast.eu**.
- **The TimeCast computer is completely off the network** (cable unplugged, Wi-Fi off — v13.3+): the
  projector **keeps the online QR**, because no phone could reach a Local QR but people with
  **mobile data** can still use the online one. The Q&A Admin shows
  **⚠️ No network — possibly Wi-Fi and/or network cable disconnected**.
- **The connection comes back:** the projector shows the **same online QR** again, automatically,
  and the Q&A Admin shows **(internet OK)**.

Questions sent through the online QR while TimeCast Pro was offline are kept on timecast.eu and
appear in the Q&A Admin as soon as the connection returns.

**Local because of the connection vs. Local by choice (v13.4+):**

- If the Q&A Admin switches to **📍 Local** by itself because there is no internet (for example when
  TimeCast Pro is **started without internet**), it shows **⚠️ No internet — Local QR for now** and
  returns to the **same online QR automatically** when the connection is back.
- If **you** press **📍 Local**, that is your choice: it stays Local, even when the internet is fine,
  until you press **🌐 Remote** again.

The status line under the session in the Q&A Admin is **measured**: "(internet OK)" appears only
when TimeCast Pro has actually reached timecast.eu.

If **🔄 Generate New QR** is pressed without internet, no new session can be created: the page
switches to **📍 Local** and explains why (it no longer shows "New session started!").

**Check it quickly:** **Help → System Status** in TimeCast Pro shows the internet connection,
the licence / trial and the relay sessions in one place.

---

## ❌ Troubleshooting

### Questions do not arrive

- Is **acceptance open** (green)?
- **Local QR:** the phone must be on the **same network** as the TimeCast computer.
- **Remote QR:** the TimeCast computer needs internet, and a trial or licence — check
  **Help → System Status**.

### The form does not open on a phone

- **Local QR:** same network; Windows Firewall on the TimeCast computer must allow port **3000**.
- **Remote QR:** if the Q&A Admin shows **⏰ Session expired, create new**, the 7-day session
  has ended — press **🔄 Generate New QR**. Otherwise a new QR may have been created — show the
  current QR.

### The question timer does not start

- **Managed by Admin** is ticked — untick it to use the automatic question timer.

---

## 📞 Support

- **[User Guide](User-Guide)** · **[Troubleshooting](Troubleshooting)** · **[FAQ](FAQ)**
- **Email:** support@timecast.eu
