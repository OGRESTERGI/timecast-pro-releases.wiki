# 🎬 vMix Integration - Simple Guide

Connect TimeCast Pro to vMix to display your timer in your broadcast!

---

## 🤔 What is vMix?

**vMix** is software for live streaming and video production. TimeCast Pro can send the timer to vMix automatically!

**Example use case:**
- You have a conference with 10 speakers
- Each speaker gets 15 minutes
- You want to show the remaining time live on screen
- TimeCast Pro sends the time to vMix → appears in your stream!

---

## ✅ Prerequisites (What You Need)

Before starting, make sure you have:

✅ **TimeCast Pro** installed and running
✅ **vMix** installed (any version)
✅ **Same computer** - both programs on the same PC
   (or different computers on the same network)

---

## 🔧 Step 1: Enable vMix API

First, you need to enable the API in vMix.

### In vMix:

1. **Open vMix**
2. **Click "Settings"** (bottom right, gear icon ⚙️)
3. **Go to "Web Controller" tab**
4. **Check the box: ✅ "Enable Web Controller"**
5. **Take notes:**
   - **Port Number:** (usually `8088`)
   - **IP Address:** (usually `127.0.0.1` if on same PC)

**Example:**
```
✅ Enable Web Controller
Port: 8088
URL: http://127.0.0.1:8088
```

6. **Click "OK"** to close Settings

🎉 **vMix API is now active!**

---

## 📊 Step 2: Create Title in vMix

Now we'll create a "Title" (text overlay) that will display the timer.

### In vMix:

1. **Click "Add Input"** (bottom left)
2. **Choose "Title"**
3. **Select a template** (e.g., "Ticker" or any other)
4. **Click "OK"**

You now have a Title input!

### Find the Title Name:

1. **Look at the Inputs list** (left side in vMix)
2. **Find the Title you just created**
3. **Note the name** - e.g., "Ticker.gtzip" or "Title 1"

**Important:** TimeCast Pro will send the timer to this Title!

---

## 🔌 Step 3: Connect from TimeCast Pro

Now we'll connect TimeCast Pro to vMix.

### In TimeCast Pro:

1. **Open TimeCast Pro**
2. **Menu → View → vMix Integration Panel**
   (Or click the "vMix" button in the interface)

You'll see a window with vMix settings.

### Connection Setup:

**1. vMix IP Address:**
   - If vMix on **same PC**: enter `127.0.0.1`
   - If vMix on **another PC**: enter its IP (e.g., `192.168.1.100`)

**2. vMix Port:**
   - Enter the port you saw in vMix (usually `8088`)

**3. Timer Input Name:**
   - Enter the **exact name** of the Title (e.g., "Ticker.gtzip")
   - ⚠️ Must be exactly the same! Case-sensitive!

**Example:**
```
vMix IP: 127.0.0.1
vMix Port: 8088
Timer Input: Ticker.gtzip
```

**4. Click "Connect" or "Enable vMix Sync"**

---

## ✅ Step 4: Test the Connection

Now let's check if it's working!

### Test:

1. **In TimeCast Pro:**
   - Start a timer (press Play ▶️)
   - The time starts counting

2. **In vMix:**
   - **Preview** the Title input (click the eye icon 👁️)
   - You should **see the time changing!**

**If it works:**
- ✅ You see the timer in the vMix Title
- ✅ The time updates every second
- ✅ The color changes (green → yellow → red)

**If it DOESN'T work:**
- See **[Troubleshooting vMix](#troubleshooting)** below

---

## 🎨 Step 5: Customize Appearance (Optional)

You can change how the timer looks in vMix.

### In vMix:

1. **Right-click the Title input**
2. **"Edit" or "Open in Title Designer"**
3. **Changes you can make:**
   - **Font size**
   - **Text color**
   - **Position on screen** (drag & drop)
   - **Background** (transparent or colored)

**Tip:** Use a large font for better visibility!

---

## 🚀 Advanced Settings

### Tally Light Integration

TimeCast Pro can "listen" to which Input is live in vMix!

**What it does:**
- When you put the Timer Input live → TimeCast Pro knows
- Can automatically start the timer!

**How to enable:**
1. **TimeCast Pro → vMix Integration Panel**
2. **✅ Enable Tally Monitoring**
3. **Enter the Input name** (e.g., "Ticker.gtzip")

**Now:**
- Put the Input live in vMix → timer starts automatically! ✨

---

### Multiple Timer Inputs

You can have **2 different Titles** in vMix:
- **Title 1:** Timer with large font
- **Title 2:** Timer with small font (for corner overlay)

**How:**
1. Create 2 Titles in vMix
2. In TimeCast Pro → enter the name of the first Title
3. TimeCast Pro sends the time to **both** automatically!

---

## ❌ Troubleshooting vMix

### Problem: "Connection Failed"

**Cause:** TimeCast Pro can't connect to vMix.

**Solutions:**

1. **Check if vMix API is enabled:**
   - vMix → Settings → Web Controller
   - ✅ "Enable Web Controller" must be checked

2. **Check the Port:**
   - vMix → Settings → Web Controller → see the Port
   - TimeCast Pro → must have the **same** port

3. **Check Firewall:**
   - Windows Firewall may block the connection
   - **Allow** vMix.exe and TimeCastPro.exe

4. **Test connection with browser:**
   - Open browser (Chrome/Edge)
   - Go to: `http://127.0.0.1:8088`
   - If you see vMix Web Controller → connection works!

---

### Problem: "Timer not updating in vMix"

**Cause:** Wrong Title name or Title doesn't exist.

**Solutions:**

1. **Check the Title name:**
   - vMix → look at the Inputs list
   - Note the **exact** name (with capitals/lowercase)
   - TimeCast Pro → enter the **exact same** name

2. **Try with simple Title:**
   - vMix → Add Input → Title
   - Choose "Ticker" (simple template)
   - Name: "Timer" (simple name)
   - TimeCast Pro → Timer Input: "Timer"

3. **Restart both programs:**
   - Close vMix
   - Close TimeCast Pro
   - Open vMix first
   - Then open TimeCast Pro
   - Test connection again

---

### Problem: "Timer appears but doesn't change color"

**Cause:** The Title template doesn't support dynamic colors.

**Solution:**
- Use a different template
- Or leave the color fixed (white/black)

---

## 💡 Tips & Best Practices

### ✅ Good Practices

**1. Use simple names:**
   - ❌ "My Super Cool Timer Title v2.gtzip"
   - ✅ "Timer" or "Clock"

**2. Test before going live:**
   - Test the connection before the broadcast
   - Open both programs 10 minutes early

**3. Backup Title:**
   - Create 2 Titles in vMix
   - If one has issues → use the other

**4. Static IP (for 2 PCs):**
   - If vMix on another PC → set static IP
   - Prevents IP address changes

---

## 🎥 Example Setup

**Scenario:** Conference with 10 speakers, 15 minutes each.

**Setup:**

1. **vMix:**
   - Input 1: Camera
   - Input 2: PowerPoint
   - Input 3: Title "Timer" (countdown)
   - Overlay: Place "Timer" over the camera

2. **TimeCast Pro:**
   - Import schedule from Google Sheets
   - vMix Integration: ON
   - Timer Input: "Timer"

3. **Live:**
   - Speaker comes on stage → press Play in TimeCast
   - Timer appears in vMix
   - At 12 minutes → turns yellow (warning)
   - At 15 minutes → turns red (finished)

---

## 📞 Need Help?

- **[Troubleshooting Guide](Troubleshooting)**
- **[FAQ](FAQ)**
- **Email:** support@timecast.eu

---

**Next:** [Google Sheets Integration →](Google-Sheets-Integration)
