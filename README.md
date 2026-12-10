# Chicken Farm Website

Static website (GitHub Pages) + Supabase (database, login, images). All free.

## What goes where (important)
| File | Push to GitHub? | Why |
|---|---|---|
| `index.html`, `README.md`, `.gitignore`, `.github/workflows/deploy.yml`, `config.example.js` | Yes | No keys, no personal data |
| `config.js` | **No** (git-ignored) | Your Supabase URL + key for local testing |
| `setup.sql` | **No** (git-ignored) | Contains the admin email; run it once in Supabase and keep it on your computer |

The live site gets its settings from **GitHub repository secrets** (a workflow writes `config.js` while deploying). The admin email is never in the website files: the server decides who is admin.

Note: the Supabase URL and anon key are *public by design* (every visitor's browser needs them). Your data is protected by the database rules in `setup.sql`. Never put a `service_role` key, database password, Brevo key or Google client secret in any website file.

## 1. Supabase
1. supabase.com → New project (Free, region Singapore). Save the database password.
2. SQL Editor → paste all of `setup.sql` → Run. (Safe to run again after updates.)
3. Project Settings → API: copy the **Project URL** and the **anon public key** (the long `eyJ…` key; if only a "publishable key" is shown, use that).

## 2. Email codes (sign-up verification and password reset)
1. Brevo (free): add and verify your sender email; SMTP & API → get the SMTP login/key and an API key.
2. Supabase → Authentication → Emails → SMTP Settings → custom SMTP: host `smtp-relay.brevo.com`, port `587`, Brevo login + SMTP key, your verified sender.
3. Authentication → Emails → Templates: **Confirm signup** body `<h2>Your verification code</h2><p>{{ .Token }}</p>`; **Reset Password** body `<h2>Your password reset code</h2><p>{{ .Token }}</p>`.
4. Authentication → Providers → Email: **Confirm email ON**.

## 3. Email to you for each new order
Run in the Supabase SQL Editor (do not save this with real values in any file you push):
```sql
insert into app_secrets(k,v) values
 ('brevo_key','YOUR_BREVO_API_KEY'),
 ('sender_email','your-verified-sender-email'),
 ('admin_email','where-alerts-should-go')
on conflict (k) do update set v=excluded.v;
```

## 4. Google login
1. Google Cloud → new project → OAuth consent screen (External; **Publish to production**) → Credentials → OAuth client ID (Web application).
   Authorized redirect URI: `https://YOUR-PROJECT-ID.supabase.co/auth/v1/callback`
2. Supabase → Authentication → Providers → Google → paste Client ID + Secret.

## 5. GitHub: push and deploy
1. Create a **public** repository. Push the files from the table above (config.js and setup.sql are ignored automatically).
2. Repository → Settings → **Secrets and variables → Actions → New repository secret**. Add:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
   - `GOOGLE_CLIENT_ID` (optional)
3. Settings → **Pages** → Build and deployment → Source: **GitHub Actions**.
4. Open the **Actions** tab, wait for "Deploy website to GitHub Pages" to turn green (about 1 minute). Your site: `https://USERNAME.github.io/REPO-NAME/`.
5. Supabase → Authentication → URL Configuration: Site URL = that address; add it (and the same address with `**` at the end) to Redirect URLs.

## 6. Test locally (optional)
Copy `config.example.js` to `config.js`, fill in URL and key, open the folder in VS Code and use the "Live Server" extension. Add `http://127.0.0.1:5500` to Supabase Redirect URLs for Google login to work locally.

## 7. Admin
Open `your-site/#/admin` (or the small "Admin" link in the footer) → Log in with Google using the admin email in `setup.sql`. Only that Google login is admin; the database enforces it.
Admin menu: Overview (live analytics), Orders, Delivery map, Stock, Products, Discounts, Revenue, Customers, Settings. Fill Settings first (farm name, phone, WhatsApp, Facebook, Instagram, bKash number, delivery charge as a plain number such as 60).

## How ordering works
- Anyone can browse; ordering needs login or sign-up (email verified by a code).
- Customers choose how many birds; the kg field is only a request, and you call to confirm weight and final price.
- Stock counts birds and drops automatically; cancelling returns it. Limit: 2 pending orders at a time, 5 per 24 hours per account.
- bKash: the customer enters the number they sent from and the TrxID. A TrxID works for one order only. You verify it in your bKash app, then confirm the order.
- Discounts: price cuts and buy-more offers; the best single offer applies; prices are recalculated on the server.
- Customers can cancel while an order is Placed or Confirmed, and clear delivered orders from their own history. You keep every order.

## Updating later
Change files and push to `main`; the site redeploys by itself. If `setup.sql` changes, run it again in Supabase.
