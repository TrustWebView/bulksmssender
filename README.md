# 🚀 WhatsApp Multi-Sender & CSV Filter Studio (v3.0 Pro)

> **A 100% Client-Side, Privacy-First Web Suite for Smart Lead Filtering, Phone Number Sanitization, and 1-by-1 WhatsApp Broadcasting with Auto-Delete.**

---

## 📁 Repository Structure

```text
your-repository/
├── index.html       # Standalone, Single-Page App (UI + CSS + JS bundled)
├── .nojekyll        # Disables Jekyll on GitHub Pages for clean direct static hosting
└── README.md        # Comprehensive documentation & deployment guide
```

---

## ✨ Key Features

### 1. 🔍 Smart Leads CSV Upload & "No-Website" Filter
- **Auto-Extract Leads Without Website**: Upload lead databases (Google Maps data, B2B lists, Justdial, Indiamart, Excel exports) and automatically extract only prospects who do **NOT** have an active website.
- **Smart Column Detection**: Automatically detects Phone and Website columns based on headers or sample rows.
- **Dynamic Inspection**: Shows real-time preview of extracted vs skipped records.

### 2. ⚡ Intelligent Phone Formatter & Landline Detector
- **Format Normalization**: Cleans spaces, dashes, brackets, and extra characters.
- **Indian Mobile vs Landline Classification**: Flags landline STD codes (011 Delhi, 022 Mumbai, 033 Kolkata, 080 Bangalore, 044 Chennai, etc.) as invalid for WhatsApp.
- **Duplicate Removal & Zero Stripping**: Automatically removes duplicate entries and strips leading `0`s.
- **Customizable Country Codes**: Pre-configured for `+91` (India), `+1` (US/CA), `+44` (UK), `+971` (UAE), or custom prefixes.

### 3. 🎯 1-by-1 WhatsApp Broadcast Runner (Auto-Delete Sent)
- **WhatsApp Desktop App Mode (`whatsapp://`)**: Opens installed Windows WhatsApp app directly with zero browser tab clutter and no web QR login needed.
- **WhatsApp Web Mode**: Uses a single auto-reused browser tab.
- **Auto-Delete Sent Numbers**: As soon as a message is dispatched, the number is automatically deleted from the queue to prevent duplicate sends.
- **Progress Tracking**: Visual progress bar with current contact counter, skip/previous navigation, and message preview.

### 4. 📊 Standard RFC 4180 CSV Export
- **UTF-8 BOM Encoded**: Seamlessly opens in Microsoft Excel and Google Sheets without broken Hindi/special characters.
- **Clean Format**: Generates columns `Phone Number` and `Message`.

---

## 🌐 Deploying to GitHub Pages (Free Hosting)

Deploy your own live instance on GitHub Pages in 3 simple steps:

1. **Create a GitHub Repository**:
   - Create a new public or private repository on GitHub (e.g. `whatsapp-studio`).
   - Push or upload the 3 files: `index.html`, `.nojekyll`, and `README.md`.

2. **Enable GitHub Pages**:
   - Go to your repository **Settings** → **Pages** (left sidebar).
   - Under **Build and deployment** → **Source**, select **Deploy from a branch**.
   - Under **Branch**, select `main` (or `master`) and `/ (root)` folder.
   - Click **Save**.

3. **Open Live App**:
   - After 1-2 minutes, your app will be live at:
     `https://<your-username>.github.io/<your-repository>/`

---

## 💻 Running Locally

No server, Node.js, or backend installation is required!

1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repository>.git
   ```
2. Double-click **`index.html`** to launch it in any modern browser (Chrome, Edge, Firefox, Brave, Safari).

---

## 🛠️ Tech Stack

- **HTML5 & Vanilla JavaScript (ES6+)**: Fast, responsive, and dependency-free.
- **Tailwind CSS**: Modern, utility-first layout with smooth transitions and glowing accents.
- **Lucide Icons**: Clean, modern iconography.
- **Google Fonts**: Inter & Outfit typography.

---

## 🔒 100% Privacy & Security

- **Zero Server Storage**: Everything runs locally in your web browser.
- **No Third-Party APIs**: Your phone numbers and contact lists never leave your device.

---

## 📄 License

MIT License. Free to use, modify, and distribute for personal and commercial projects.
