# 🎬 vMix Integration - Απλός Οδηγός

Σύνδεση του TimeCast Pro με το vMix για να δείχνεις τον χρονομετρητή στην εκπομπή σου!

---

## 🤔 Τι Είναι το vMix;

Το **vMix** είναι πρόγραμμα για live streaming και video production. Το TimeCast Pro μπορεί να στείλει τον χρονομετρητή στο vMix αυτόματα!

**Παράδειγμα χρήσης:**
- Έχεις conference με 10 ομιλητές
- Κάθε ομιλητής έχει 15 λεπτά
- Θέλεις να δείχνεις τον χρόνο που απομένει live στην οθόνη
- Το TimeCast Pro στέλνει τον χρόνο στο vMix → φαίνεται στο stream!

---

## ✅ Προαπαιτούμενα (Τι Χρειάζεσαι)

Πριν ξεκινήσεις, βεβαιώσου ότι έχεις:

✅ **TimeCast Pro** εγκατεστημένο και ανοιχτό  
✅ **vMix** εγκατεστημένο (οποιαδήποτε έκδοση)  
✅ **Ίδιος υπολογιστής** - και τα 2 προγράμματα στο ίδιο PC  
   (ή διαφορετικοί υπολογιστές στο ίδιο δίκτυο)

---

## 🔧 Βήμα 1: Ενεργοποίηση vMix API

Πρώτα πρέπει να ενεργοποιήσεις το API στο vMix.

### Στο vMix:

1. **Άνοιξε το vMix**
2. **Κλικ στο "Settings"** (κάτω δεξιά, εικονίδιο γρανάζι ⚙️)
3. **Πήγαινε στην καρτέλα "Web Controller"**
4. **Τσέκαρε το κουτάκι: ✅ "Enable Web Controller"**
5. **Κράτα σημειώσεις:**
   - **Port Number:** (συνήθως `8088`)
   - **IP Address:** (συνήθως `127.0.0.1` αν είναι στο ίδιο PC)

**Παράδειγμα:**
```
✅ Enable Web Controller
Port: 8088
URL: http://127.0.0.1:8088
```

6. **Κλικ "OK"** για να κλείσεις το Settings

🎉 **Το vMix API είναι τώρα ενεργό!**

---

## 📊 Βήμα 2: Δημιουργία Title στο vMix

Τώρα θα φτιάξουμε ένα "Title" (κείμενο) που θα δείχνει τον χρονομετρητή.

### Στο vMix:

1. **Κλικ "Add Input"** (κάτω αριστερά)
2. **Διάλεξε "Title"**
3. **Επίλεξε ένα template** (π.χ. "Ticker" ή οποιοδήποτε άλλο)
4. **Κλικ "OK"**

Τώρα έχεις ένα Title input!

### Βρες το Όνομα του Title:

1. **Δες τη λίστα των Inputs** (αριστερά στο vMix)
2. **Βρες το Title που μόλις έφτιαξες**
3. **Σημείωσε το όνομα** - π.χ. "Ticker.gtzip" ή "Title 1"

**Σημαντικό:** Το TimeCast Pro θα στέλνει τον χρόνο σε αυτό το Title!

---

## 🔌 Βήμα 3: Σύνδεση από το TimeCast Pro

Τώρα θα συνδέσουμε το TimeCast Pro με το vMix.

### Στο TimeCast Pro:

1. **Άνοιξε το TimeCast Pro**
2. **Μενού → View → vMix Integration Panel**
   (Ή πάτα το κουμπί "vMix" στο interface)

Θα δεις ένα παράθυρο με ρυθμίσεις vMix.

### Ρύθμιση Σύνδεσης:

**1. vMix IP Address:**
   - Αν vMix στο **ίδιο PC**: γράψε `127.0.0.1`
   - Αν vMix σε **άλλο PC**: γράψε το IP του (π.χ. `192.168.1.100`)

**2. vMix Port:**
   - Γράψε το port που είδες στο vMix (συνήθως `8088`)

**3. Timer Input Name:**
   - Γράψε το **ακριβές όνομα** του Title (π.χ. "Ticker.gtzip")
   - ⚠️ Πρέπει να είναι ακριβώς το ίδιο! Case-sensitive!

**Παράδειγμα:**
```
vMix IP: 127.0.0.1
vMix Port: 8088
Timer Input: Ticker.gtzip
```

**4. Κλικ "Connect" ή "Enable vMix Sync"**

---

## ✅ Βήμα 4: Έλεγχος Σύνδεσης

Τώρα ας ελέγξουμε αν δουλεύει!

### Test:

1. **Στο TimeCast Pro:**
   - Ξεκίνα έναν χρονομετρητή (πάτα Play ▶️)
   - Ο χρόνος αρχίζει να μετράει

2. **Στο vMix:**
   - Κάνε **Preview** το Title input (κλικ στο μάτι 👁️)
   - Θα πρέπει να **βλέπεις τον χρόνο να αλλάζει!**

**Αν δουλεύει:**
- ✅ Βλέπεις τον χρόνο στο vMix Title
- ✅ Ο χρόνος ενημερώνεται κάθε δευτερόλεπτο
- ✅ Το χρώμα αλλάζει (πράσινο → κίτρινο → κόκκινο)

**Αν ΔΕΝ δουλεύει:**
- Δες το **[Troubleshooting vMix](#troubleshooting)** παρακάτω

---

## 🎨 Βήμα 5: Προσαρμογή Εμφάνισης (Προαιρετικό)

Μπορείς να αλλάξεις πώς φαίνεται ο χρονομετρητής στο vMix.

### Στο vMix:

1. **Δεξί κλικ στο Title input**
2. **"Edit" ή "Open in Title Designer"**
3. **Αλλαγές που μπορείς να κάνεις:**
   - **Μέγεθος γραμματοσειράς**
   - **Χρώμα κειμένου**
   - **Θέση στην οθόνη** (drag & drop)
   - **Background** (διαφανές ή με χρώμα)

**Συμβουλή:** Χρησιμοποίησε μεγάλη γραμματοσειρά για καλύτερη ορατότητα!

---

## 🚀 Προχωρημένες Ρυθμίσεις

### Tally Light Integration

Το TimeCast Pro μπορεί να "ακούει" ποιο Input είναι live στο vMix!

**Τι κάνει:**
- Όταν βάλεις το Timer Input live → TimeCast Pro το ξέρει
- Μπορεί να ξεκινήσει αυτόματα τον χρονομετρητή!

**Πώς ενεργοποιείται:**
1. **TimeCast Pro → vMix Integration Panel**
2. **✅ Enable Tally Monitoring**
3. **Γράψε το όνομα του Input** (π.χ. "Ticker.gtzip")

**Τώρα:**
- Βάζεις το Input live στο vMix → χρονομετρητής ξεκινάει αυτόματα! ✨

---

### Multiple Timer Inputs

Μπορείς να έχεις **2 διαφορετικά Titles** στο vMix:
- **Title 1:** Χρονομετρητής με μεγάλα γράμματα
- **Title 2:** Χρονομετρητής με μικρά γράμματα (για corner overlay)

**Πώς:**
1. Φτιάξε 2 Titles στο vMix
2. Στο TimeCast Pro → γράψε το όνομα του πρώτου Title
3. Το TimeCast Pro στέλνει τον χρόνο **και στα 2** αυτόματα!

---

## ❌ Troubleshooting vMix

### Πρόβλημα: "Connection Failed"

**Αιτία:** Το TimeCast Pro δεν μπορεί να συνδεθεί στο vMix.

**Λύσεις:**

1. **Έλεγξε αν το vMix API είναι ενεργό:**
   - vMix → Settings → Web Controller
   - ✅ "Enable Web Controller" πρέπει να είναι τσεκαρισμένο

2. **Έλεγξε το Port:**
   - vMix → Settings → Web Controller → δες το Port
   - TimeCast Pro → πρέπει να έχει το **ίδιο** port

3. **Έλεγξε το Firewall:**
   - Windows Firewall μπορεί να μπλοκάρει τη σύνδεση
   - Κάνε **Allow** το vMix.exe και TimeCastPro.exe

4. **Test σύνδεση με browser:**
   - Άνοιξε browser (Chrome/Edge)
   - Πήγαινε στο: `http://127.0.0.1:8088`
   - Αν βλέπεις το vMix Web Controller → η σύνδεση δουλεύει!

---

### Πρόβλημα: "Timer not updating in vMix"

**Αιτία:** Λάθος όνομα Title ή το Title δεν υπάρχει.

**Λύσεις:**

1. **Έλεγξε το όνομα του Title:**
   - vMix → δες τη λίστα Inputs
   - Σημείωσε το **ακριβές** όνομα (με κεφαλαία/πεζά)
   - TimeCast Pro → γράψε το **ίδιο ακριβώς** όνομα

2. **Δοκίμασε με απλό Title:**
   - vMix → Add Input → Title
   - Διάλεξε "Ticker" (απλό template)
   - Όνομα: "Timer" (απλό όνομα)
   - TimeCast Pro → Timer Input: "Timer"

3. **Restart και τα 2 προγράμματα:**
   - Κλείσε vMix
   - Κλείσε TimeCast Pro
   - Άνοιξε vMix πρώτα
   - Μετά άνοιξε TimeCast Pro
   - Δοκίμασε ξανά τη σύνδεση

---

### Πρόβλημα: "Timer appears but doesn't change color"

**Αιτία:** Το Title template δεν υποστηρίζει dynamic colors.

**Λύση:**
- Χρησιμοποίησε διαφορετικό template
- Ή άφησε το χρώμα σταθερό (white/black)

---

## 💡 Tips & Best Practices

### ✅ Καλές Πρακτικές

**1. Χρησιμοποίησε απλά ονόματα:**
   - ❌ "My Super Cool Timer Title v2.gtzip"
   - ✅ "Timer" ή "Clock"

**2. Test πριν το live:**
   - Δοκίμασε τη σύνδεση πριν την εκπομπή
   - Άνοιξε τα 2 προγράμματα 10 λεπτά πριν

**3. Backup Title:**
   - Φτιάξε 2 Titles στο vMix
   - Αν το ένα έχει πρόβλημα → χρησιμοποίησε το άλλο

**4. Static IP (για 2 PCs):**
   - Αν vMix σε άλλο PC → βάλε static IP
   - Αποφυγή αλλαγής IP addresses

---

## 🎥 Παράδειγμα Setup

**Σενάριο:** Conference με 10 ομιλητές, 15 λεπτά ο καθένας.

**Setup:**

1. **vMix:**
   - Input 1: Camera
   - Input 2: PowerPoint
   - Input 3: Title "Timer" (χρονομετρητής)
   - Overlay: Βάλε το "Timer" πάνω από την camera

2. **TimeCast Pro:**
   - Import το schedule από Google Sheets
   - vMix Integration: ON
   - Timer Input: "Timer"

3. **Live:**
   - Ομιλητής ανεβαίνει → πάτα Play στο TimeCast
   - Χρονομετρητής εμφανίζεται στο vMix
   - Στα 12 λεπτά → γίνεται κίτρινος (warning)
   - Στα 15 λεπτά → γίνεται κόκκινος (τέλος)

---

## 📞 Χρειάζεσαι Βοήθεια;

- **[Troubleshooting Guide](Troubleshooting)**
- **[FAQ](FAQ)**
- **Email:** support@timecast.eu

---

**Επόμενο:** [Google Sheets Integration →](Google-Sheets-Integration)
