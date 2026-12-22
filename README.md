# Mensa — University Canteen & Scholarship Management System

A full-stack web application simulating the **University of Messina Canteen (Mensa)** and **ERSU** ecosystem, built with **Laravel**, **Blade**, **Bootstrap**, and **MySQL**.

The platform unifies regional scholarship administration, multi-canteen operations, digital wallets, meal reservations, demand forecasting, and built-in cryptographic security into a single cohesive system.

---

## Roles & Core Capabilities

### 1. ERSU Administrator (Central Administration)

* **Scholarship Management:** Manage student eligibility, applications, and scholarship tiers.
* **Canteen Oversight:** Oversee multiple university canteens (Mensas), menus, and operational rules.
* **Dynamic Pricing & Analytics:** Configure dynamic meal pricing and track historical demand forecasting to optimize food preparation and minimize waste.
* **Financial Auditing:** Verify the integrity of the entire system's financial ledger via built-in audit tools.

### 2. Canteen Manager / Operator

* **Meal Delivery & Verification:** Scan and validate students' dynamic meal barcodes at the counter.
* **Queue & Reservation Control:** Track active reservations, prevent cross-canteen misuse, and mark meals as delivered in real time.

### 3. Student

* **Meal Reservations & Waitlist:** Browse canteen menus, reserve meals, and automatically join an event-driven waitlist when slots are full.
* **Digital Wallet & P2P Transfers:** Top up wallet balance, pay for reservations, view transaction history, and transfer funds securely to other students via matricola.
* **Smart Barcode Pass:** Generate live, time-sensitive barcodes for meal pickup.
* **Telegram Integration & Profile:** Link a personal Telegram account for two-factor transfer confirmations and manage account settings.

---

## Built-in Security Architecture

Security is integrated directly into the platform's core financial and operational workflows:

* **Cryptographic Ledger Hash Chain:** Every wallet transaction is chained into an append-only ledger using `HMAC-SHA256` (`prev_hash` + transaction payload + server-side `LEDGER_KEY`). Application-level updates and deletions are disabled on the `Transaction` model. The `ledger:verify` command audits chain continuity, hash validity, and wallet balance consistency to detect direct database tampering.
* **Telegram-Based 2FA for Transfers:** Peer-to-peer wallet transfers require an out-of-band 6-digit OTP sent to the student's linked Telegram account. Codes are generated with `random_int()`, stored only as `HMAC-SHA256` hashes, verified with `hash_equals()`, expire after 5 minutes (max 3 attempts), and are consumed atomically inside a database transaction to prevent race conditions. Transfer details are read strictly from the server-side OTP record to prevent payload tampering.
* **TOTP Dynamic Meal Barcodes:** Meal pickup barcodes rotate every 60 seconds using `HMAC-SHA256(floor(time() / 60), reservation_secret)` (formatted as `[ReservationID]-[6DigitCode]`). Each reservation has its own server-only secret key, preventing screenshot sharing, replay attacks, and guessing.

---

## Tech Stack

* **Backend:** PHP, Laravel
* **Frontend:** Blade Templates, Bootstrap
* **Database:** MySQL / MariaDB
* **Integrations:** Telegram Bot API (custom `TelegramService` using Laravel's `Http` client with Long Polling)
* **Security Primitives:** `HMAC-SHA256`, `random_int()`, `hash_equals()`, atomic DB transactions, and route rate limiting (`throttle`)

---

## Local Setup & Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   cd YOUR_REPO_NAME
   ```

2. **Install dependencies**

   ```bash
   composer install
   ```

3. **Environment configuration**

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

   Configure your database connection and add the required application keys to `.env`:

   ```env
   LEDGER_KEY=your_long_random_secret_ledger_key
   TELEGRAM_BOT_TOKEN=your_botfather_token
   TELEGRAM_BOT_USERNAME=your_bot_username_without_at
   ```

4. **Run database migrations**

   ```bash
   php artisan migrate
   ```

5. **Start the application**

   ```bash
   php artisan serve
   ```

---

## Custom Artisan Commands

| Command | Description |
| :--- | :--- |
| `php artisan telegram:poll` | Runs Long Polling to listen for `/start` commands when students link their Telegram accounts (no public HTTPS domain or Webhook required). |
| `php artisan ledger:verify` | Audits all wallet transactions for hash-chain continuity, HMAC integrity, and balance consistency. |
| `php artisan ledger:seal` | One-time command to cryptographically seal pre-existing unhashed transactions into the ledger chain. |

---

## Known Limitations & Future Roadmap

* **Key Management:** Move `LEDGER_KEY` to a dedicated secrets vault in production and anchor the latest ledger hash off-site periodically.
* **Telegram Transport:** Switch from Long Polling (`getUpdates`) to an HTTPS Webhook when deployed on a public domain.
* **Reservation Identifiers:** Transition from sequential reservation IDs to UUIDs and apply stricter rate limiting on the barcode scan endpoint.

---

## License

This project is an academic and portfolio application simulating the University of Messina canteen system.
