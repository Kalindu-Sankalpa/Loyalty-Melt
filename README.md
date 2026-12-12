<div align="center">
  <img src="assets/img/logo.png" alt="Loyalty Melt Logo" width="160" />
  <h1>Loyalty Melt — Burger Shop Reward Programme</h1>
  <p><strong>Zero-framework PHP + MySQL points, tier, and reward redemption web application</strong></p>
  <p>
    <img src="https://img.shields.io/badge/PHP-8.x-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
    <img src="https://img.shields.io/badge/MySQL-8.x-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
    <img src="https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-F7DF1E?style=flat-square" alt="Vanilla Web" />
    <img src="https://img.shields.io/badge/Dependencies-None%20(Zero%20Libraries)-10B981?style=flat-square" alt="Zero Libraries" />
  </p>
</div>

**Loyalty Melt** is a lightweight, beginner-friendly customer loyalty and rewards platform built for a burger shop using **pure PHP, MySQL (`mysqli`), HTML, CSS, and vanilla JavaScript**—with no external frameworks or Composer/npm dependencies.

---

## Screenshots

| Featured Rewards Landing | Member Dashboard |
| :---: | :---: |
| ![Featured Rewards](docs/screenshots/landing-rewards.png) | ![Member Dashboard](docs/screenshots/member-dashboard.png) |

| Admin Dashboard | Manage Members |
| :---: | :---: |
| ![Admin Dashboard](docs/screenshots/admin-dashboard.png) | ![Manage Members](docs/screenshots/admin-members.png) |

| Admin Member Detail & Points Ledger |
| :---: |
| ![Admin Member Detail](docs/screenshots/admin-member-detail.png) |

---

## Core Features & Business Rules

### Member Portal (`/user/`)
- **Registration & Session Auth**: Sign up with name, email, phone (`10–15` digits), password, and date of birth (`user/register.php`, `user/login.php`).
- **Points Dashboard**: Displays current points balance, annual tier progress, recent ledger transactions, and active redemptions (`user/dashboard.php`).
- **Tiers & Multipliers**:
  - **Ketchup** (`0+` pts) — `1.0x` base multiplier
  - **Cheese** (`1,500+` annual pts) — `1.1x` multiplier + extra birthday bonus
  - **Bacon** (`4,000+` annual pts) — `1.25x` multiplier + priority support
  - **Grill Master** (`8,000+` annual pts) — `1.5x` multiplier + VIP perks
- **Earning & Redemption Rules**:
  - Base earn: `1 pt` per `$1` spent (capped at `1,000 pts` per receipt; points expire after `12 months`).
  - Redemptions generate unique `8`-character codes valid for `14 days` (max `2` redemptions per member per day).

### Admin Portal (`/admin/`)
- **KPI Overview**: Total members, monthly signups, total points issued, total redemptions, and outstanding points liability (`admin/dashboard.php`).
- **Member Management**: Search members by name/email/phone, inspect member profiles & points history, create/edit/delete members, and issue manual point adjustments (`admin/members.php`, `admin/member_detail.php`, `admin/member_edit.php`).

---

## Database Schema & Project Structure

```mermaid
erDiagram
  tier ||--o{ users : "assigns"
  users ||--o{ points_ledger : "earns / spends"
  users ||--o{ redemption : "claims"
  reward ||--o{ redemption : "redeemed as"
  users ||--o{ orders : "places"
```

```text
Loyalty-Melt/
├── index.php                  # Public landing page & featured rewards preview
├── help.php                   # Member help & FAQ page
├── admin/                     # Staff/Manager dashboard, login, member CRUD & ledger view
├── user/                      # Customer registration, login & dashboard
├── includes/
│   ├── config.php             # DB credentials, error constants & points configuration
│   ├── db.php                 # MySQL connection helper
│   ├── auth.php               # Session authentication guards
│   ├── points.php             # Points calculation & tier helpers
│   ├── validation.php         # Regex & form input validators
│   └── format.php             # Formatting utilities
├── assets/                    # Plain CSS, vanilla JS & brand images
├── sql/
│   ├── schema.sql             # 8 normalized tables (loyalty_db)
│   └── seed.sql               # Sample tiers, earning rules, rewards, members & admins
└── SETUP.md                   # Additional setup reference
```

---

## Local Setup & Running

### 1. Import the Database
Create the `loyalty_db` database and import both the schema and seed data:

```sh
mysql -u root -p < sql/schema.sql
mysql -u root -p < sql/seed.sql
```

### 2. Configure Credentials
Check `includes/config.php` (`DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`) and create or match the MySQL user (default config uses `loyalty_user` / `loyalty@1234` on `loyalty_db`).

### 3. Run Locally
Run directly with PHP's built-in development server (or place the folder under Apache/XAMPP `htdocs`):

```sh
php -S 127.0.0.1:8080
```

Then open [http://127.0.0.1:8080/index.php](http://127.0.0.1:8080/index.php).

### Demo Credentials (from `sql/seed.sql`)

| Portal | URL | Credentials |
| :--- | :--- | :--- |
| **Customer** | `/user/login.php` | `john@example.com` / `password123` |
| **Admin (Manager)** | `/admin/login.php` | `admin` / `admin123` |
| **Admin (Staff)** | `/admin/login.php` | `staff1` / `staff123` |
