<div align="center">

```
  ____ _     _      _                _____
 / ___| |__ (_) ___| | _____ _ __   |  ___|_ _ _ __ _ __ ___
| |   | '_ \| |/ __| |/ / _ \ '_ \  | |_ / _` | '__| '_ ` _ \
| |___| | | | | (__|   <  __/ | | | |  _| (_| | |  | | | | | |
 \____|_| |_|_|\___|_|\_\___|_| |_| |_|  \__,_|_|  |_| |_| |_|
                  Online Ordering & Admin Platform
```

### A full online shop for a family poultry farm: accounts, live order tracking, smart discounts, stock control and a Power BI–style admin dashboard, all running on free tiers

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%C2%B7%20DB%20%C2%B7%20Storage-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RLS%20%C2%B7%20PL%2FpgSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Hosting-GitHub%20Pages-181717?style=for-the-badge&logo=github&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-English%20%C2%B7%20%E0%A6%AC%E0%A6%BE%E0%A6%82%E0%A6%B2%E0%A6%BE-8A2BE2?style=for-the-badge)
![Build](https://img.shields.io/badge/Build%20step-none-2EA44F?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**[Live demo](https://mr-imran-haq.github.io/Chicken-Farm/)** · **[Features](#-features)** · **[Architecture](#%EF%B8%8F-architecture)** · **[Discount engine](#%EF%B8%8F-discount-engine)** · **[Security](#-security-model)** · **[Quick start](#-quick-start)** · **[Decisions](#-engineering-decisions)**

</div>

---

## 🐔 Overview

This project is the online shop for a **family poultry farm in Bangladesh**. Customers browse the birds, pick how many they want, pay by **bKash or cash on delivery**, and follow their order from *Placed* to *Delivered*. The farm owner runs everything from a single admin dashboard: orders, a delivery map, stock, prices, discounts, revenue and live analytics.

The whole product is **one static HTML file** (about 110 KB, no framework, no build step) talking to a **Supabase** back end. All business rules that matter (price, discount, stock, anti-spam, who is admin) live **inside the database**, so they cannot be bypassed from the browser.

> **Headline:** one HTML file + one free Supabase project + GitHub Pages = a complete shop with logins, real-time dashboard, e-commerce style discounts and an email alert for every new order. Running cost: **৳0 / month**.

<br>

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🛍️ Storefront
- Premium responsive design (navy and champagne palette), scroll-reveal and hover animations, `prefers-reduced-motion` respected
- **English / বাংলা** switch on every screen, including FAQ and policies
- Live stock on every card ("Only 3 left in stock")
- Order by **number of birds**; optionally type how many **kg** you want, and the farm confirms weight and price by phone
- Delivery address plus **GPS or map pin** (Leaflet + OpenStreetMap)
- Contact section with icon cards (call, WhatsApp, Facebook, Instagram, email, map), every link set by the admin
- SEO basics: meta tags, Open Graph, JSON-LD `LocalBusiness`

</td>
<td width="50%" valign="top">

### 👤 Accounts & Orders
- Browse freely; **ordering needs an account**
- **Google** sign-in (account chooser, optional One Tap popup) or **email + password** with a **6-digit email code** to verify
- Password reset by emailed code
- Profile with saved name, phone and address (checkout pre-fills)
- **Order history** with a live tracker: *Placed → Confirmed → Preparing → On the way → Delivered*, with timestamps
- **Cancel** while Placed or Confirmed; stock returns automatically
- **Clear completed orders** hides them from the customer's view only; the farm keeps its records

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💳 Payments & Anti-fraud
- Cash on delivery, or **bKash Send Money**
- For bKash the customer must give the **sender number and the TrxID**; the admin sees both, so a mistyped TrxID can still be matched by number
- A **TrxID can be used on one order only**
- Max **2 pending orders** at a time and **5 per 24 h** per account
- Email verification blocks throw-away bot sign-ups

</td>
<td width="50%" valign="top">

### 🏷️ Discounts
- **Price cuts**: old price struck through, new price, "Save ৳2.5 per bird · 0.6% off", SALE badge
- **Buy more, save more**: a gold ribbon on the card that *writes itself open* from left to right on hover ("৳10 off each when you buy 10+")
- Per bird, percent, or flat amount; for all items or selected items; optional start and end dates
- **Best single offer wins**, no stacking, and the **server recomputes every price**

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 📊 Admin Dashboard (owner only)
| Slot | What it does |
|---|---|
| **Overview** | Live analytics: 10 KPI cards + 10 charts (sales by item, birds and revenue per month, best month, daily revenue, orders by status, payment split, peak ordering hour, top customers by spend and quantity). Filters: delivered / all, all time / since reset / last 30 days. Updates itself when an order arrives |
| **Orders** | Search and filter, change status, customer + account details, deliver-to address with *View location* and *Directions*, bKash sender and TrxID, **Print delivery slip** (COD amount to collect), **Export CSV** |
| **Delivery map** | Every undelivered order as a pin on one map; click for details and directions |
| **Stock** | Set birds in stock per item; low / out-of-stock badges; see how many are reserved in active orders |
| **Products** | Add or edit items with photo, price, approximate kg price, visibility |
| **Discounts** | Create, edit, switch on/off, schedule |
| **Revenue** | Total of *delivered* orders with a **Reset to 0** button that archives the period into a history table (monthly accounting) |
| **Customers** | Name, phone, login type, address, join date, order count, spend, and a one-click view of **all** that customer's orders |
| **Settings** | Farm name, tagline, about, contacts and social links, bKash number, delivery charge, hero photo, FAQ and Privacy text. The website updates instantly |
| **New-order email** | Every order sends the owner an email (customer, address, map link, items, total, payment) |

</td>
</tr>
</table>

<br>

## 🖼️ A Look at the UI

> Add your own screenshots to `docs/screenshots/` and reference them here. The sketches below show the layout of three key moments.

<details open>
<summary><b>Product card with an offer</b></summary>

```text
 ┌──────────────────────────────┐
 │ ▌৳10 OFF ──────────────▶  [SALE −0.6%]
 │ ▌(hover: "৳10 off each when  │
 │ ▌  you buy 10+" writes open) │
 │          [ photo ]           │
 ├──────────────────────────────┤
 │ Farm Chicken                 │
 │ ৳447.5   (was ৳450)  /pc     │
 │ Save ৳2.5 per bird · 0.6% off│
 │ approx. ৳320 per kg          │
 │ Only 4 left in stock         │
 │ [How many birds] [kg, opt.]  │
 │ [        Add to cart       ] │
 └──────────────────────────────┘
```
</details>

<details>
<summary><b>Customer order tracker</b></summary>

```text
 ORD-9E7299                                              [ On the way ]
 10 Dec 2026, 14:05

  ●━━━━━━━━●━━━━━━━━●━━━━━━━━◉─ ─ ─ ─ ○
  Placed   Confirmed Preparing On the way  Delivered
  14:05    14:20     14:41    15:10

  Farm Chicken: 10 pc × ৳450 · 2 kg wanted (−৳100)
  Discount: −৳100 · Total: ৳4,460 · bKash
```
</details>

<details>
<summary><b>Admin → Overview</b></summary>

```text
 Overview                        ● Live   [Delivered only ▾] [All time ▾]
 ┌─────────┬─────────┬─────────┬─────────┬─────────┐
 │ Revenue │ Orders  │ Average │ Birds   │ To      │ ...10 KPI cards
 │ ৳ …     │ counted │ order   │ sold    │ deliver │
 └─────────┴─────────┴─────────┴─────────┴─────────┘
 ┌ Birds sold by item ┐ ┌ Revenue by item ┐ ┌ Birds per month ┐
 ┌ Revenue per month ─┐ ┌ Daily revenue ──┐ ┌ Orders by status┐
 ┌ Payment method ────┐ ┌ Ordering hours ─┐ ┌ Top customers ──┐
```
</details>

<br>

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph CLIENT["🌐 Browser · static site on GitHub Pages"]
        SHOP["Storefront<br/>cart · checkout · account"]
        ADM["Admin dashboard<br/>analytics · orders · stock"]
    end

    subgraph SB["⚡ Supabase (free tier)"]
        AUTH["Auth<br/>Google OAuth · email OTP"]
        API["PostgREST + RPC"]
        DB[("PostgreSQL<br/>RLS · triggers · functions")]
        ST["Storage<br/>product photos"]
        RT["Realtime<br/>order stream"]
    end

    BREVO["📧 Brevo<br/>SMTP + order alerts"]
    GH["🔁 GitHub Actions<br/>secrets → config.js → Pages"]

    SHOP --> AUTH
    SHOP -->|"rpc place_order"| API
    ADM --> API
    ADM -. "live updates" .-> RT
    API --> DB
    ST --- DB
    DB -->|"trigger + pg_net"| BREVO
    AUTH -->|"verification codes"| BREVO
    RT --- DB
    GH -->|deploys| CLIENT
```

### Placing an order

```mermaid
sequenceDiagram
    participant C as Customer
    participant W as Website
    participant DB as Postgres · place_order()
    participant A as Admin
    C->>W: add items, checkout
    W->>DB: rpc place_order(items, address, payment)
    DB->>DB: logged in? spam limits? TrxID unused?
    loop every cart line
        DB->>DB: lock product row (FOR UPDATE), check stock
        DB->>DB: best_discount(), reserve stock
    end
    DB->>DB: insert order + status_log
    DB-->>A: trigger notify_admin() sends an email via Brevo
    DB-->>W: order number
    A->>DB: set status (RLS: admin only)
    DB-->>C: tracker updates in My orders
```

### Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> confirmed: admin checks payment
    confirmed --> preparing
    preparing --> out_for_delivery
    out_for_delivery --> delivered
    pending --> cancelled: customer or admin
    confirmed --> cancelled: customer or admin
    cancelled --> [*]: stock returns
    delivered --> [*]
```

### Data model

```mermaid
erDiagram
    USERS ||--o| PROFILES : has
    USERS ||--o{ ORDERS : places
    PRODUCTS ||--o{ ORDERS : "snapshot in items"
    DISCOUNTS }o--o{ PRODUCTS : "applies to"
    ORDERS {
        uuid id PK
        text order_no
        uuid user_id FK
        jsonb items
        numeric subtotal
        numeric discount
        numeric total
        text status
        jsonb status_log
        text bkash_from
        text trx_id
        bool user_hidden
    }
    PRODUCTS {
        uuid id PK
        text name
        numeric price_pc
        int stock_pc
        bool active
    }
    DISCOUNTS {
        uuid id PK
        text kind
        text dtype
        numeric value
        int min_qty
        uuid[] product_ids
    }
    PROFILES {
        uuid id PK
        text full_name
        text phone
        text address
    }
```

Supporting tables: `settings` (public site content), `admin_state` (revenue reset point and history, admin-only), `app_secrets` (email API key, unreadable from the browser).

<br>

## 🏷️ Discount Engine

| Offer type | Example | What the customer sees |
|---|---|---|
| **Price cut**, ৳ off each bird | ৳2.5 off | Struck-out old price, new price, "Save ৳2.5 per bird · 0.6% off", SALE badge |
| **Price cut**, percent | 10% off | Same, with the percent |
| **Buy more**, ৳ off each bird | ৳10 off each at 10+ | Gold ribbon that opens on hover; applied in the cart |
| **Buy more**, percent | 5% off at 20+ | Ribbon + cart line |
| **Buy more**, flat amount | ৳100 off at 10+ | Ribbon + cart line |

For one cart line with unit price `P` and quantity `q`, a matching offer saves:

```
per_bird : min(value, P) × q
percent  : P × q × min(value, 100) / 100
flat     : min(value, P × q)
```

The line gets the **single largest saving** among all active, in-date, quantity-qualified offers (offers never stack). The same rule is implemented twice: in JavaScript to show the price instantly, and in the PostgreSQL function `best_discount()` which is the **only value that is charged**. Both were cross-checked for quantities 1, 3, 10, 12, 20 and 25.

<br>

## 🔐 Security Model

| Risk | How it is handled |
|---|---|
| Someone edits prices or discounts in the browser | `place_order()` recomputes price, discount, delivery fee and total on the server; the browser value is never trusted |
| Overselling the last birds | Product rows are locked (`FOR UPDATE`) while stock is checked and reduced in the same transaction |
| Reading other customers' orders | Row-Level Security: a customer sees only rows where `user_id = auth.uid()` and not hidden |
| Becoming admin | `is_admin()` checks the JWT: email matches **and** the provider is Google. Signing up with the owner's email and a password does **not** grant admin |
| Admin identity leaking | The website asks the server `is_admin()`; the admin email is not in any website file |
| Guests spamming fake orders | `place_order` is not executable by `anon`; per-account limits; verified email required |
| Reusing a payment ID | TrxID uniqueness check across non-cancelled orders |
| Secrets in the repo | Supabase URL and anon key are injected at deploy time from **GitHub Actions secrets**; `config.js` and the private SQL copy are git-ignored; no `service_role` key is ever used in the front end |
| API key for email alerts | Stored in `app_secrets` (RLS on, no policies, privileges revoked); read only by a `SECURITY DEFINER` trigger |
| XSS | Every user-supplied value is HTML-escaped before rendering |
| CSV formula injection | Cells beginning with `= + - @` are neutralised on export |
| Hidden products via the API | Public read policy only exposes `active` products |
| Stock drift | Triggers restore stock on cancel or on deleting an unfinished order, and re-deduct when a cancelled order is re-opened |

<br>

## 🚀 Quick Start

**You need:** a free GitHub, Supabase and Brevo account, and a Google Cloud project for Google sign-in. No local tooling.

```bash
git clone https://github.com/mr-imran-haq/Chicken-Farm.git
cd Chicken-Farm
```

1. **Supabase:** create a project, open `database/schema.sql`, replace `YOUR_ADMIN_EMAIL` with the owner's Gmail, run it in the SQL Editor.
2. **Auth and email:** enable Google, set Brevo as custom SMTP, paste the code templates (`{{ .Token }}`).
3. **GitHub:** add repository secrets `SUPABASE_URL` and `SUPABASE_ANON_KEY`, then set *Settings → Pages → Source* to **GitHub Actions**.
4. Push to `main`. The workflow builds `config.js` from the secrets and publishes the site.
5. Open `/#/admin` and sign in with the owner's Google account.

Every step with screenshots-level detail, troubleshooting and the order-alert email setup: **[docs/SETUP.md](docs/SETUP.md)**.

**Local preview:** copy `config.example.js` to `config.js`, fill in your URL and key, and open the folder with VS Code *Live Server*. With no config the site opens in a safe **demo mode** with sample data.

### Try it in 2 minutes
1. Open the site, hover over a product's gold ribbon, switch to **বাংলা**.
2. Sign up with an email, enter the 6-digit code, add 12 birds to the cart and watch the discount line appear.
3. Place a **bKash** order with a sender number and TrxID.
4. In another window open `/#/admin` as the owner: the order appears with a notification email, move it to *Confirmed → Delivered*.
5. Back in *My orders* watch the tracker move. Then check **Overview** and **Revenue**.

<br>

## ✅ How It Was Verified

There is no browser-test suite yet, but the behaviour was checked during development:

- The schema was run **twice** on a real **PostgreSQL 16** (idempotent) and its PL/pgSQL functions were parsed and executed.
- With separate roles (anonymous, customer, second customer, owner via Google, owner's email via password) the following was confirmed: anonymous users cannot order or read orders; a customer sees only their own orders and cannot change status, stock or settings; only the Google-verified owner is admin; secrets and admin-only tables are unreadable to customers.
- **Stock scenario:** stock 20 → customer A orders 10, customer B orders 9, customer C asks for 3 → the server answers "only 1 left".
- **Money:** subtotal, discount, delivery fee and total match for several quantities and offer types; empty or junk delivery-fee settings no longer break ordering.
- **Lifecycle:** cancel restores stock; re-opening re-deducts it; deleting an unfinished order restores it; clearing history hides only delivered orders from the customer while the owner still sees them.
- Anti-spam limits, duplicate TrxID rejection, bKash sender requirement and the order-alert trigger.
- A headless-DOM smoke test of the storefront (cart, discount maths, login gate, FAQ and Privacy pages, language switch) and of all nine admin screens.

<br>

## 🧰 Tech Stack

| Layer | Choice | Why |
|---|---|---|
| UI | Vanilla JavaScript (ES2021), CSS custom properties, one HTML file | No build step, loads fast, easy to host anywhere |
| Fonts | Playfair Display, Inter, Hind Siliguri | Premium English look and a proper Bangla typeface |
| Maps | Leaflet 1.9 + OpenStreetMap | Free; no API key or billing |
| Charts | Chart.js 4.4 | Lightweight, covers all ten dashboard charts |
| Auth | Supabase Auth: Google OAuth (PKCE), email + password, email OTP | Secure sessions without running a server |
| Database | PostgreSQL: RLS policies, PL/pgSQL functions, triggers, JSONB | Business rules enforced next to the data |
| Realtime | Supabase Realtime + 30 s polling fallback | Live dashboard |
| Email | Brevo SMTP (auth codes) and Brevo API through `pg_net` (order alerts) | Free tier is enough for a farm |
| CI/CD | GitHub Actions → GitHub Pages | Secrets stay out of the repository |

<br>

## 📁 Project Structure

```
Chicken-Farm/
├── index.html                  the entire front end: storefront, account, admin, FAQ, policy
├── config.example.js           template for URL / anon key (copy to config.js, git-ignored)
├── database/
│   └── schema.sql              tables, RLS, functions, triggers, storage policies (idempotent)
├── docs/
│   ├── SETUP.md                full deployment guide
│   └── screenshots/            put your screenshots here
├── .github/workflows/
│   └── deploy.yml              writes config.js from secrets and publishes to Pages
├── .gitignore                  config.js, setup.sql, .env
└── LICENSE
```

<br>

## 🧩 Engineering Decisions

<details>
<summary><b>Why Supabase and database rules instead of a custom server?</b></summary>
<br>
A small shop should not need a server to patch and pay for. With Row-Level Security, SECURITY DEFINER functions and triggers, the database itself decides who may read or change what, so the static front end can stay simple and still be safe. The one write path customers need, <code>place_order()</code>, is a single audited function.
</details>

<details>
<summary><b>Why is the price calculated on the server, and why no stacking?</b></summary>
<br>
Anything computed in the browser can be changed by the user. The browser shows the price for speed, but the database recomputes and stores it. Offers do not stack because the owner can predict the result ("the best deal wins") and the customer gets a clear, explainable price.
</details>

<details>
<summary><b>Why is kg only a note, and stock counted in birds?</b></summary>
<br>
A bird's weight varies, so kilograms cannot be stock or an exact price. The customer states a wish; the owner confirms the real weight and final price by phone. This avoided a fragile two-unit stock system and matches how the farm already works.
</details>

<details>
<summary><b>Why email codes instead of SMS?</b></summary>
<br>
SMS verification needs a paid gateway. Email codes are free, still prove the account is real, and block most bots. The phone number is collected for delivery and verified by the owner's confirmation call.
</details>

<details>
<summary><b>Why can customers "clear" history but the owner never loses it?</b></summary>
<br>
Clearing sets a <code>user_hidden</code> flag on <em>delivered</em> orders and the customer policy filters it out. Accounting, revenue and the owner's customer view stay complete, while the customer gets a tidy list.
</details>

<details>
<summary><b>Why is admin tied to a Google login?</b></summary>
<br>
If admin were just "an account with this email", someone could register that email with a password before the owner. Requiring the Google provider in the JWT closes that hole, and the front end learns the result by asking the server, so the email never ships in the site.
</details>

<br>

## ⚠️ Known Limitations

- Phone numbers are not SMS-verified; the owner confirms orders by phone.
- bKash payments are matched by hand in the bKash app (no payment-gateway API).
- One admin account by design.
- The site is client-rendered, so search engines index it more slowly than a server-rendered shop; a custom domain and Search Console help.
- Product photos are not compressed automatically; keep them under 500 KB.
- Supabase's free plan pauses a project after a week of no activity (not an issue for a shop with daily traffic).

<br>

## 🗺️ Roadmap

- [ ] Online payment through the bKash merchant API with automatic confirmation
- [ ] SMS or WhatsApp order updates for customers
- [ ] Delivery zones with different charges and delivery time slots
- [ ] Coupon codes and first-order offers
- [ ] Multiple staff roles (packer, delivery rider)
- [ ] PDF invoices and receipts
- [ ] Automated test suite for RLS rules and pricing (SQL + Playwright)
- [ ] Installable PWA with order push notifications
- [ ] Reviews and ratings

<br>

## License & Copyright

Copyright © 2026 Md. Imranul Haque.

All Rights Reserved.

This project is proprietary software.
Unauthorized copying, modification, redistribution,
or commercial use is prohibited.

GitHub: https://github.com/mr-imran-haq

## 🌐 Live Website

Explore my personal website here:

👉 **[Visit My Website](https://imranulhaque613.github.io/)**

If you found this interesting, a ⭐ would be appreciated!

</div>
