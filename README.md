# Brew & Bite

**A full-stack cafe and bakery ordering website: browse the menu, order online, and manage everything from an admin dashboard.**

Brew & Bite is a warm, cinematic cafe concept set in Deolai, Swat. It started as a static frontend and now runs on Supabase, with customer accounts, a cart and checkout, live order tracking, and an admin panel protected by roles and row-level security.

**CloudExify Summer Internship 2026 · Full-Stack Web Development · Project 4**

> 📸 _Screenshots coming soon. Add images to `assets/screenshots/` and link them here._

## ✨ Features

### Customers
- Interactive 3D tilt hero section that follows the pointer
- Menu loaded live from the database
- Cart with quantity controls and checkout
- Register and log in with Supabase Auth (email confirmation supported)
- Order history with live status updates

### Admin
- Role-based access: only `admin` profiles can open the dashboard
- Dashboard statistics
- Add, edit and remove menu items
- See incoming orders in real time and update their status

### Backend
- PostgreSQL tables: `profiles`, `menu_items`, `orders`, `order_items`
- Row Level Security policies on every table
- Checkout handled by a database function (RPC), so totals are calculated on the server
- Trigger that creates a profile for every new user
- Versioned SQL migrations in `supabase/migrations/`

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Frontend | HTML5, CSS3, Bootstrap 5, Vanilla JavaScript |
| Backend | Supabase (Auth, PostgreSQL, Realtime, RLS, RPC) |
| Hosting | Vercel (static frontend) |

## 📂 Project Structure
```
├── index.html        # Home, menu and cart
├── login.html        # Customer login
├── register.html     # Customer sign-up
├── admin.html        # Admin dashboard
├── css/
├── js/
│   ├── supabase.js   # Supabase client setup
│   ├── auth.js       # Login, register, role-based redirects
│   ├── menu.js       # Menu rendering
│   ├── cart.js       # Cart and checkout
│   ├── orders.js     # Order history and realtime updates
│   ├── admin.js      # Admin stats and menu management
│   └── three-scene.js  # 3D hero tilt effect
├── assets/
└── supabase/migrations/
```

## 🚀 Run Locally

1. Clone the repo:
   ```bash
   git clone https://github.com/NumanSultan1/cloudexify-web-p4-SyedNumanShah.git
   cd cloudexify-web-p4-SyedNumanShah
   ```
2. Create a Supabase project and run the SQL files in `supabase/migrations/` in date order (SQL editor or `supabase db push`).
3. Put your project URL and publishable (anon) key in `js/supabase.js`, or set `window.BREWBITE_SUPABASE_URL` and `window.BREWBITE_SUPABASE_ANON_KEY` before the script loads.
4. Serve the folder with any static server:
   ```bash
   npx serve .
   ```
5. To make yourself an admin, set `role = 'admin'` on your row in the `profiles` table.

## 👤 Author
**Syed Numan Shah**, BS Computer Science, COMSATS University Islamabad (Wah Campus)
GitHub: [@NumanSultan1](https://github.com/NumanSultan1)
