[README.md](https://github.com/user-attachments/files/28051374/README.md)
# Expenditure-tracker# 🥗 Diet Expenditure Tracker

A fully offline, zero-dependency web app to track your diet inventory, spending, and refill schedule.

## Features

- **Inventory management** — track every diet item with quantity, cost, and unit
- **Refill reminders** — set a refill cycle per item; get status badges (In Stock / Running Low / Refill Now)
- **Purchase history** — log every restocking event with date and cost
- **Monthly budget tracker** — set a budget and see a live progress bar
- **Spending analysis** — bar chart breakdown by category per month
- **Export / Import** — JSON backup so your data is always portable
- **100% offline** — all data stored in `localStorage`, no server needed

## How to Deploy on GitHub Pages

1. Create a new repository on GitHub (e.g. `diet-tracker`)
2. Upload `index.html` to the root of the repo
3. Go to **Settings → Pages**
4. Under **Source**, select `Deploy from a branch` → `main` → `/ (root)`
5. Click Save. Your app will be live at `https://<your-username>.github.io/diet-tracker/`

## Local Usage

Just open `index.html` in any browser — no build step, no dependencies.

## Data Storage

All data is saved in the browser's `localStorage` under the key `diet_tracker_v2`.
Use the **Export** button to download a JSON backup and **Import** to restore it on another device.

## Customising Categories

The default categories are: Proteins, Vegetables, Fruits, Grains, Dairy, Supplements, Oils & Fats, Other.
To add more, edit the `<select id="addCategory">` and `<select id="editCategory">` elements in `index.html`, and add entries to the `CATEGORY_EMOJI` object in the script.

## Currency

The app uses ₹ (Indian Rupee) by default. To change it, search for `₹` in `index.html` and replace with your preferred symbol.
