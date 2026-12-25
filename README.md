# Retail Pulse Bangladesh

**POS + ERP software for Bangladeshi businesses** — shop, grocery, pharmacy, restaurant, or any service business. One software, one sign-in: the Administrator enters the Admin Panel, staff enter the Sales Panel and start billing.

বাংলাদেশের যেকোনো দোকান, মুদি, ফার্মেসি, রেস্টুরেন্ট বা সার্ভিস ব্যবসার জন্য POS + ERP সফটওয়্যার। একটাই software, একটাই sign-in — Admin ঢুকবে Admin Panel-এ, staff ঢুকবে Sales Panel-এ bill করতে।

## Screenshots (ইন্টারফেস প্রিভিউ)

Demo data shown in screenshots.

### Sign In
![Sign In](screenshots/1-sign-in.png)

### Admin Dashboard
![Admin Dashboard](screenshots/2-admin-dashboard.png)

### Sales Panel
![Sales Panel](screenshots/3-sales-panel.png)

### Inventory & Stock
![Inventory](screenshots/4-inventory.png)

## First Sign In (প্রথমবার ঢোকার নিয়ম)

First time, sign in as Administrator:

- **Name:** `Admin`
- **Password:** `admin123`

After first sign-in, **change the Administrator password immediately**:
Admin Panel → Loss Prevention & Ops → Controls → Administrator sign-in password.

প্রথমবার **Admin / admin123** দিয়ে ঢুকুন। ঢোকার পরপরই Admin Panel থেকে password change করে নিন।

Staff cannot sign in until Admin adds them in **Staff** and sets their sign-in password. Example: Admin adds Shakil with a password — Shakil then signs in with his name and password and starts billing. Every bill is recorded under his name.

Admin Staff-এ যাকে add করে password দেবে, শুধু সে-ই login করতে পারবে।

## Download (ডাউনলোড)

Go to **Releases** and download:

- `RetailPulse-v2.1-Package.zip` — Windows software package (Setup + app)
- `RetailPulse-v2.1-Source.zip` — full source code

## Install on Windows (ইনস্টল)

1. Download and unzip `RetailPulse-v2.1-Package.zip`.
2. Run `RetailPulse-Setup.exe`, choose install location.
3. If Windows SmartScreen shows a warning, click **More info → Run anyway** (installer is unsigned).
4. Open **Retail Pulse Bangladesh** from the Desktop shortcut.
5. Sign in with **Admin / admin123**, then change the password.

Data is saved on your own PC in SQLite — no internet needed, no separate database download. Current bill auto-saves continuously, so a power cut does not lose the bill.

## Features (কী কী আছে)

- **Sales Panel:** search item (type `p`, related in-stock items float), arrow keys + Enter, same item merges (2 Pen = Tk 10), +/− quantity with live price, Enter to payment (Cash default, Nagad/bKash/Card/Due dropdown), Received optional (blank = exact), receipt shows Total Bill / Paid / Change Back, Print Receipt or Settle, discount limit, hold/recall bill, price check, history, return by name or invoice number, due collection, blind day close submitted to Admin only.
- **Admin Panel:** dashboard (today's sale, profit, low stock, due), inventory with auto QR/barcode code and printable label, custom category add/delete, any number of branches/floors/shops/services, staff accounts A–Z (salary, attendance, what each staff sold, search by product/invoice/customer), Worker Performance, accounting and cash-drawer matching, per-day costing (Admin only), CRM and offers, suppliers and purchase, stock transfer, reports with date-to-date Excel export, loss prevention (void/refund reasons, invoice sequence check, exception report, audit log), Admin full control to delete records.
- **Design:** Apple-style minimal premium white interface, smooth animated buttons, back navigation in every section, full professional English.
- **Future:** offline-first on Windows now; ready to move to cloud/online server later for multi-branch sync and phone management.

## Notes

- Screenshots use demo data.
- QR/barcode label artwork is demo-generated; search by product code works. Real scannable QR encoding will be added with a QR library in a later build.
- Passwords are stored locally in this offline build; the cloud stage must use hashed passwords and server-side permissions.
