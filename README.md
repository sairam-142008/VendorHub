# 🏭 VendorHub — Vendor & Supplier Management System

A complete, single-file web application for managing vendors, purchase orders, material rates, payments, and delivery records.

---

## 📁 Project Structure

```
VendorHub/
├── index.html      ← Main application (all HTML + CSS + JS in one file)
└── README.md       ← This file
```

---

## 🚀 How to Run in VS Code

### Method 1 — Live Server (Recommended)

1. Open **VS Code**
2. Install the **Live Server** extension:
   - Click the Extensions icon in the left sidebar (or press `Ctrl+Shift+X`)
   - Search for **"Live Server"** by Ritwick Dey
   - Click **Install**
3. Open the `VendorHub` folder in VS Code:
   - Go to **File → Open Folder** → select the `VendorHub` folder
4. Right-click on `index.html` in the Explorer panel
5. Select **"Open with Live Server"**
6. Your browser will open at `http://127.0.0.1:5500/index.html`

### Method 2 — Open Directly in Browser

1. Navigate to the `VendorHub` folder on your computer
2. Double-click `index.html`
3. It will open directly in your default browser — no server needed!

### Method 3 — VS Code Simple Browser

1. Open `index.html` in VS Code
2. Press `Ctrl+Shift+P` to open the Command Palette
3. Type **"Simple Browser"** and select it
4. Enter the file path or drag `index.html` into the browser bar

---

## ✅ Features

- 📊 Dashboard with KPIs, charts, and activity feed
- 🏢 Vendor Directory — add, edit, delete vendors
- 🛒 Purchase History — track all orders
- 💰 Material Rates — compare base vs negotiated rates
- 💳 Payment Status — invoices, overdue tracking
- 🚚 Delivery Records — on-time performance tracking
- ⚖️ Vendor Comparison — side-by-side comparison tool

---

## 💡 No Installation Required

This project uses:
- Pure **HTML5**
- Pure **CSS3**
- Pure **JavaScript** (Vanilla, no frameworks)
- Google Fonts (loaded via CDN — requires internet for fonts)

> All data is stored **in-memory** during the session. Refresh resets to sample data.

---

## 🛠️ Customization

Open `index.html` in VS Code and edit:
- **Line ~380** — `vendors` array → add your real vendor data
- **Line ~400** — `purchases` array → add purchase history
- **Line ~415** — `rates` array → add material rates
- **CSS variables at top** → change colors/theme

---

Made with ❤️ using HTML, CSS & JavaScript
