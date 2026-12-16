# rouh perfumes — E-Commerce Platform

Complete Arabic RTL e-commerce platform for **rouh perfumes**, specializing in authentic Arabian, Oriental, and international fragrances across all governorates of Iraq.

## Tech Stack
- **Frontend:** Semantic HTML5, CSS3 (RTL + Light/Dark Themes + CSS Custom Properties), Vanilla JavaScript (ES Modules, zero frameworks).
- **Backend:** Node.js (v22.13+ / v26 LTS) + Express.
- **Database:** SQLite via built-in `node:sqlite` (WAL mode & foreign keys) — zero native compilation, ACID transactions, and historical order snapshots.
- **Notifications:** Server-side Meta WhatsApp Business Cloud API integration with idempotency keys & failure logging.

## Folder Structure
- `backend/` — Express API, SQLite schema, authentication, image upload validation, WhatsApp service, analytics, and automated tests.
- `frontend/` — Arabic RTL storefront pages, cart/wishlist (localStorage), COD checkout, and secure Admin Dashboard.
- `docs/` — Deployment & hosting budget analysis, store operations manual, and security checklist.

## Quick Start (Local Development)
1. Ensure **Node.js 20+ LTS** is installed.
2. Navigate to `backend/` and install dependencies:
   ```powershell
   cd backend
   npm install
   ```
3. Copy `.env.example` to `.env` and configure `SESSION_SECRET` and your initial administrator credentials:
   ```powershell
   Copy-Item .env.example .env
   ```
4. Seed the single administrator account (if not already auto-seeded from `.env`):
   ```powershell
   npm run seed:admin -- admin "YourStrongPasswordHere"
   ```
5. Start the server:
   ```powershell
   npm start
   ```
6. Open `http://localhost:3000` for the storefront and `http://localhost:3000/admin/login` for the Admin Dashboard.
7. Run automated backend tests:
   ```powershell
   npm test
   ```
