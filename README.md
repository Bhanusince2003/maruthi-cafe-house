# Maruthi Cafe House — Real-Time Table Ordering, Kitchen & Owner Operations System

A real-time, zero-cost web application built for a multi-table cafe workflow, connecting **Customer Table Ordering**, **Kitchen Order Management**, and a **PIN-Protected Owner Console** via **Firebase Realtime Database** and **Cloudflare**.

## Architecture & Ordering Variants

* **`direct/index.html` (Direct Live Ordering):** Customers scan or open a table link (`?table=1` to `?table=10`), browse available items and "Today's Special" highlights, add items to an active table bill (including seamless add-ons), and place orders directly into the live kitchen and billing pipeline without external messaging apps.
* **`whatsapp/index.html` (WhatsApp-Integrated Ordering):** Alternative customer variant that updates live table bills, kitchen queues, and monthly analytics while also formatting an order summary for WhatsApp dispatch.
* **`kitchen.html` (Kitchen Live Queue):** Displays pending items to prepare now, highlights already-served items on add-on tables so chefs do not re-make served dishes, maintains a **Recently Served (Last 15)** red-alert list, and supports one-tap **Undo** if an order is marked served by mistake.
* **`admin.html` (Owner Console):** Protected by a 6-digit PIN with three operational views:
  * **Live & Menu:** Track unpaid table bills, mark bills paid/cleared, toggle item availability (with sold-out timing logs), mark Today's Special items, and upload/update item photos.
  * **Sales:** Resets daily view at **12:00 AM**, organizes data by **calendar month (`YYYY-MM`)** with FIFO month retention (default: last 3 months), and breaks down day-level revenue, order counts, item-wise revenue share, and time-slot demand.
  * **Reviews:** Displays Good / Average / Poor rating breakdowns, supports rating (`All / Good / Average / Poor`) and scope (`Today / All Days`) filters, allows manual deletion, and auto-prunes feedback older than 30 days.

## Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Database & Realtime Sync:** Firebase Realtime Database
* **Hosting / Edge Deployment:** Cloudflare Workers / Pages

## Setup & Usage

1. Place `direct/index.html`, `whatsapp/index.html`, `kitchen.html`, `admin.html`, and `README.md` in your project directory.
2. Configure your Firebase Realtime Database credentials in the HTML files.
3. Deploy to Cloudflare and open:
   * Customer menu: `/?table=1` (tables `1`–`10`)
   * Kitchen display: `/kitchen.html`
   * Owner console: `/admin.html`
