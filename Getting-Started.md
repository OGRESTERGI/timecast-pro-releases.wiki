# 🚀 Getting Started with TimeCast Pro

This guide will help you install and configure TimeCast Pro for the first time.

---

## 📥 Step 1: Download & Install

### Download
1. Visit the [Releases Page](https://github.com/OGRESTERGI/timecast-pro-releases/releases/latest)
2. Download **TimeCast Pro ConferenceTimer-vX.X.X.exe** (latest version)

### Run
1. Double-click the downloaded `.exe` file — **no installation needed** (portable app)
2. TimeCast Pro starts immediately
3. Optionally create a desktop shortcut (right-click → Send to → Desktop)

**System Requirements:**
- Windows 10/11 (64-bit)
- 8GB RAM minimum (16GB recommended)
- Internet connection (for license activation)

---

## 🔑 Step 2: License Activation

On first launch, you'll see the trial/activation dialog.

### Option A: Start Trial (30 Days)
1. Trial begins **automatically** on first launch
2. No registration or email required
3. Full features available for 30 days

### Option B: Activate License
1. Click **"Activate License"**
2. Enter your **License Key** (format: `TC-2025-XXXXXXXX`)
3. Click **"Activate"**
4. License validated online

**Where to get a license?**
- Purchase at [timecast.eu](https://timecast.eu)
- Check your email for license key after purchase

See **[License Activation](License-Activation)** for detailed guide.

---

## ⏱️ Step 3: Create Your First Timer

### Basic Timer Setup
1. **Start Application** - You'll see the main admin panel
2. **Timeline View** - This is where your events appear
3. **Add Event** - Click timeline or use **"Add Event"** button

### Quick Timer Test
1. Click anywhere on the **Timeline Bar**
2. A marker appears with current time
3. Click **Play ▶️** button (bottom center)
4. Timer starts counting down!

**Controls:**
- **▶️ Play** - Start timer
- **⏸️ Pause** - Pause timer
- **⏹️ Stop** - Stop and reset
- **🔄 Reset** - Reset to event start time

---

## 📊 Step 4: Understanding the Interface

### Main Sections

```
┌─────────────────────────────────────────┐
│  📋 Menu Bar (File/Edit/View/Help)     │
├─────────────────────────────────────────┤
│  🎯 Event Info & Controls              │
├─────────────────────────────────────────┤
│  ⏱️ Timer Display (HH:MM:SS)           │
├─────────────────────────────────────────┤
│  📍 Timeline with Markers              │
├─────────────────────────────────────────┤
│  ❓ Questions Panel (optional)         │
└─────────────────────────────────────────┘
```

### Key UI Elements

**Timeline Bar:**
- Visual representation of event duration
- Click to add markers
- Drag markers to adjust time

**Marker Types:**
- 🟢 **Green** - Event start
- 🔵 **Blue** - Custom marker
- 🟡 **Yellow** - Warning time
- 🔴 **Red** - Event end

**Timer Display:**
- Large digital countdown
- Color-coded based on time remaining
- Changes colour at the warning threshold (**Warning (sec)**, default 60 s) and when time is up

---

## 🎬 Step 5: Run Your First Event

### Example: 30-Minute Presentation

1. **Import Event** (or create manually):
   - Speaker: "John Doe"
   - Duration: 30 minutes
   
2. **Set a 5-minute warning** (optional — the default is 1 minute):
   - Type `300` in the **Warning (sec)** field on the main screen
   - Press the **💾** button next to it (it blinks until saved)
   - There is no separate "warning marker" — the warning comes from this setting

3. **Start Timer:**
   - Click **Play ▶️**
   - Timer counts down from 30:00
   
4. **Monitor:**
   - Timer changes to the warning colour when 5:00 remain (at 25 min)
   - Timer changes to red at 0:00, then counts the overtime
   - Optional: Sound alerts

---

## 🔗 Next Steps

Now that you have TimeCast Pro running:

1. **[vMix Integration](vMix-Integration)** - Display timer in vMix
2. **[Google Sheets Import](Google-Sheets-Integration)** - Import event schedules
3. **[License Activation](License-Activation)** - Activate your license

---

## ❓ Common First-Time Questions

**Q: Can I use TimeCast Pro offline?**
A: Yes! After initial activation, you can use it offline for 7 days (grace period).

**Q: How many computers can I activate?**
A: One license = one computer at a time. You can deactivate and move to another PC.

**Q: What happens after trial expires?**
A: You get a 5-minute grace period, then you choose: **Activate License** (full features) or **Continue with Core Mode** (restricted basic timer). Core Mode is not a separate product — it's a fallback option within the same app.

**Q: Can I test vMix integration during trial?**
A: Yes! All features are available during the 30-day trial.

---

## 🆘 Need Help?

- **[Troubleshooting Guide](Troubleshooting)**
- **[FAQ](FAQ)**
- **Email:** support@timecast.eu

---

**Next:** [License Activation →](License-Activation)
