# Stanford Pharmacy — Free (₹0) QR Code & Inventory Portal Setup Guide

इस फोल्डर में आपका पूरा सिस्टम तैयार है जिसमें **मरीज़ों के लिए View-Only पेज**, **स्टाफ के लिए अलग Admin पेज**, **Local Backend Server**, और **Printable A4 QR Standee** शामिल है:

## 📁 इस फोल्डर की मुख्य फाइलें
1. **`index.html`** — **Patient View-Only Portal** (QR स्कैन करने पर मरीज़ और ड्रग इंस्पेक्टर यही पेज देखेंगे। इसमें कोई Edit/Upload बटन नहीं है।)
2. **`admin.html`** — **Staff Console (`UPDATE MEDICINE INVENTORY`)** — सिर्फ स्टाफ के लिए। (Default Passcode: **`2026`** — लॉग-इन करके आप PIN बदल सकते हैं।)
3. **`standee.html`** — **Printable A4 Counter QR Standee** — 100% Offline काम करने वाला High-Contrast Vector QR कोड और A4 प्रिंट लेआउट।
4. **`server.js` और `start-portal.bat`** — **Zero-Dependency Local Backend Server**: कंप्यूटर पर double-click करके चलाने पर `admin.html` से **1-Click Direct Save** और `backups/` फोल्डर में ऑटोमैटिक बैकअप चालू हो जाता है।
5. **`data.json`** — फार्मेसी का सारा डेटा (लाइसेंस, फार्मासिस्ट और 692 दवाइयों की स्टॉक लिस्ट)।
6. **`assets/`** — Form 20, Form 21 और फार्मासिस्ट (`Mr. Manoj Kumar`) की फोटो।

---

## 💻 कंप्यूटर पर सीधे चलाने का तरीका (Local Backend Mode)
1. फोल्डर में **`start-portal.bat`** पर double-click करें (इसके लिए कंप्यूटर में Node.js इंस्टॉल होना चाहिए, जो आपके सिस्टम में पहले से है)।
2. ब्राउज़र अपने आप खुलेगा:
   - Patient View: `http://localhost:8080/`
   - Staff Admin: `http://localhost:8080/admin.html` (Passcode: `2026`)
   - A4 Standee: `http://localhost:8080/standee.html`
3. Admin में जो भी बदलाव करेंगे, Step 4 में **"Save Live to Server Now"** दबाते ही `data.json` और सभी HTML फाइलें तुरंत अपडेट हो जाएंगी और पुराना बैकअप `backups/` फोल्डर में सुरक्षित रहेगा।

---

## 🌐 ₹0 (बिल्कुल फ्री) में लाइव पब्लिक वेबसाइट कैसे बनाएं?

### तरीका A: GitHub Pages (सबसे बेस्ट — इसमें Admin Page से 1-Click Live Update होता है)
1. [github.com](https://github.com) पर जाएं और हॉस्पिटल/फार्मेसी के ईमेल से एक **फ्री अकाउंट** बनाएं।
2. **"New Repository"** पर क्लिक करें, नाम रखें: `<आपका-username>.github.io` (या `stanford-pharmacy`), **Public** चुनें और **Create repository** पर क्लिक करें।
3. **Add file → Upload files** पर क्लिक करके `index.html`, `admin.html`, `standee.html`, `data.json`, और `assets` फोल्डर अपलोड कर दें (`server.js` और `backups/` अपलोड करने की ज़रूरत नहीं है) और **Commit changes** दबाएं।
4. रिपॉजिटरी की **Settings → Pages → Branch: `main` (`/root`) → Save** चुनें।
5. 1 मिनट बाद आपका **पब्लिक URL** लाइव हो जाएगा (जैसे `https://stanfordpharmacy.github.io/`):
   - **Patient QR लिंक:** `https://stanfordpharmacy.github.io/`
   - **Staff Admin लिंक:** `https://stanfordpharmacy.github.io/admin.html` *(इसे सिर्फ अपने पास सुरक्षित रखें)*

#### 1-Click Admin Live Update चालू करने के लिए (सिर्फ 1 बार):
1. GitHub प्रोफाइल आइकन → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**।
2. Repository access में **Only select repositories** चुनकर अपनी यह रिपॉजिटरी चुनें।
3. Permissions में **Contents → Read and write** चुनें और Token कॉपी कर लें।
4. `admin.html` के Step 4 में **Repository (`username/repo`)** और **Token** डालें → **Publish Live Update (GitHub)** दबाएं।

### तरीका B: Netlify Drop (बिना GitHub — आसान Drag & Drop)
1. [app.netlify.com/drop](https://app.netlify.com/drop) खोलें (फ्री साइन-अप करें ताकि लिंक हमेशा लाइव रहे)।
2. `index.html`, `admin.html`, `standee.html`, `data.json`, और `assets/` वाला फोल्डर Drag & Drop करें।
3. हर हफ्ते `admin.html` से अपडेटेड `data.json` या Standalone `index.html` डाउनलोड करके दोबारा ड्रॉप कर दें।

---

## 📊 हर हफ्ते "UPDATE MEDICINE INVENTORY" कैसे करें?
1. `admin.html` खोलें और PIN (`2026` या आपका सेट किया हुआ PIN) डालें।
2. **पहली बार:** Step 2 में Mr. Manoj Kumar का **UP State Pharmacy Council Reg. No.** और साफ **Passport Photo** अपडेट करें।
3. **PTR / PTC / Generic / Manufacturer भरने का सबसे तेज़ तरीका:** Step 1 में **"Download Editable CSV Template"** दबाएं → Excel में सभी दवाइयों के कॉलम भरें → वही CSV फाइल Step 1 में अपलोड कर दें।
4. **हर हफ्ते Marg से अपडेट:** Marg से **Excel (`.xlsx` / `.csv`)** या **`STOCK REPORT.pdf`** अपलोड करें → *"Keep existing Generic, Manufacturer, PTR & PTC if blank"* टिक रहने दें → **Apply to Medicine Inventory** → Step 4 में Save / Publish करें।

---

## 🖨️ A4 काउंटर QR स्टैंडी प्रिंट करें
1. `standee.html` खोलें, अपना **लाइव Public URL** डालें और **Update QR** दबाएं।
2. **Print / Save A4 PDF** (`Margins: None`, `Background graphics: ON`) करें।
3. प्रिंट करने से पहले 2–3 मोबाइल फोन से QR स्कैन करके जांच लें कि मरीज़ वाला पेज (`index.html`) सही खुल रहा है।
