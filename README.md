# CineBook Theater Reservation

CineBook is a full-stack movie theater reservation system built with Laravel. It provides a customer booking experience, staff-side ticket admission tools, and an administration area for managing cinema operations.

Customers can browse movies and showtimes, select seats, temporarily hold them during checkout, pay with Stripe Checkout, view tickets, and cancel eligible bookings. Staff can inspect ticket validity and record admissions. Administrators can manage catalog data, screens and seats, showtimes, customers, staff, bookings, payments, refunds, reports, Stripe events, and audit records.

## Table of Contents

- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Architecture and Workflow](#architecture-and-workflow)
- [Screenshots](#screenshots)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Stripe Test Payments](#stripe-test-payments)
- [Testing](#testing)
- [Technical Highlights](#technical-highlights)
- [Current Limitations](#current-limitations)
- [Troubleshooting](#troubleshooting)
- [Contributors](#contributor)


## Key Features

### Customer

- Register, log in, verify email, and manage a profile.
- Browse published movies and genres.
- View upcoming showtimes and available seats.
- Hold one or more seats for checkout.
- Start Stripe-hosted Checkout for a booking.
- View payment processing, confirmation, booking details, and tickets.
- Cancel bookings that remain within the configured cancellation window.

### Staff

- Review today's shows and their roster.
- Scan or enter a ticket token.
- Admit valid tickets and record already-used, wrong-showtime, early, cancelled, and voided outcomes.
- Look up bookings and tickets.
- Review staff-side scan and roster information.

### Administrator

- Manage movies, genres, cinemas, screens, seats, and showtimes.
- Manage customers and staff accounts.
- Review and cancel bookings.
- Resend booking emails and void tickets.
- Review payments and initiate supported refunds.
- Export booking and payment data.
- View reports, Stripe events, failed jobs, audit logs, and application settings.

## Tech Stack

| Area | Technology |
| --- | --- |
| Backend | PHP 8.3+, Laravel 13 |
| Frontend | Blade, Tailwind CSS, Alpine.js |
| Asset build | Vite |
| Database | SQLite for local/testing use; MySQL-compatible configuration is supported |
| Payment | Stripe Checkout and Stripe PHP SDK |
| Ticket technology | QR-code tickets, random ticket tokens, and staff scan records |
| Authentication | Laravel Breeze-style authentication with role middleware |
| Testing | Pest 5 and PHPUnit |
| Queues | Laravel database queue configuration |
| Mail | Laravel Mail with local log delivery or an external provider |

Direct PHP dependencies include `laravel/framework`, `stripe/stripe-php`, `endroid/qr-code`, and `laravel/breeze`. Frontend dependencies include `tailwindcss`, `@tailwindcss/vite`, `alpinejs`, and `laravel-vite-plugin`.

## Architecture and Workflow

The application uses Laravel controllers, actions, services, Eloquent models, Blade views, jobs, listeners, mail classes, and role middleware.

### Booking workflow

1. A customer opens a showtime and selects seats.
2. `HoldSeatsAction` validates the showtime, seat limit, seat availability, and active holds.
3. The application creates a pending booking and short-lived active seat holds in a database transaction.
4. `CreateCheckoutAction` creates a Stripe Checkout Session and stores the session and payment attempt.
5. Stripe sends signed webhook events to `/stripe/webhook`.
6. `StripeWebhookController` validates and records the event, matches it to the local payment, and verifies the amount and currency.
7. `ConfirmBookingAction` converts active holds into booking items and tickets when payment is valid.
8. The customer can view or cancel the confirmed booking according to the configured rules.

### Seat availability

The database defines active seat holds with a uniqueness constraint that prevents the same seat on the same showtime from being actively held by two bookings. Holding logic also checks existing active holds and already-active booking items inside a transaction.

### Ticket admission

Staff submit a ticket token through the staff scan interface. The application records a scan attempt and evaluates ticket status, showtime, time window, and previous use. The ticket scan result is stored in `ticket_scans` for later review.

## Screenshots

Screenshots below show the current customer, staff, and admin interfaces using local demo data.

### Customer experience

| Storefront | Movie catalog |
| --- | --- |
| ![CineBook customer storefront](docs/screenshots/cinebook%20dashboard.png) | ![CineBook movie catalog](docs/screenshots/cinebook%20Movies.png) |

| Showtime seat selection | Seats held for checkout |
| --- | --- |
| ![CineBook showtime seat selection](docs/screenshots/cinebook%20shotimes.png) | ![CineBook checkout hold](docs/screenshots/cinebook%20checkout.png) |

### Staff

![CineBook staff dashboard showing no shows scheduled for the displayed day](docs/screenshots/staff%20Dashboard.png)

### Administration

| Admin dashboard | Movie management |
| --- | --- |
| ![CineBook admin dashboard](docs/screenshots/admin%20Dashboard.png) | ![CineBook admin movie library](docs/screenshots/admin%20movies.png) |

![CineBook cinema and screen management](docs/screenshots/admin%20screens.png)

The Stripe-hosted checkout screenshot is not included because it displays an email address. Redact personal information before publishing that image.

## Project Structure

```text
app/
  Actions/         Booking, hold, payment, refund, and ticket operations
  Console/         Artisan command classes
  Enums/           Booking, payment, hold, role, and ticket states
  Http/            Controllers, middleware, and form requests
  Jobs/            Queued background work
  Listeners/       Application event handlers
  Mail/            Booking and payment email templates
  Models/          Eloquent models
  Policies/        Authorization policies
  Services/        Cinema, staff, payment, settings, and lookup services
config/            Application and integration configuration
database/
  migrations/      Database schema
  seeders/         Local development and demonstration data
docs/              Additional implementation documentation
public/images/     Seeded movie poster and backdrop assets
resources/
  css/             Frontend styles
  js/              Alpine/Vite JavaScript
  views/           Blade templates
routes/            Web, authentication, staff, and administrator routes
tests/
  Feature/         Application workflow and authorization tests
  Unit/            Focused service and domain tests
```

Important route groups:

- Customer and public routes are registered in `routes/web.php`.
- Staff routes are registered in `routes/staff.php` under `/staff`.
- Administrator routes are registered in `routes/admin.php` under `/admin`.

## Getting Started

### Prerequisites

- PHP 8.3 or newer
- Composer
- Node.js and npm
- SQLite, or MySQL with the PDO MySQL PHP extension
- Stripe CLI only when testing payment webhooks locally

### Install dependencies

From the repository root:

```powershell
composer install
npm ci

if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
if (-not (Test-Path database\database.sqlite)) {
    New-Item -ItemType File database\database.sqlite | Out-Null
}

php artisan key:generate
php artisan migrate --seed
npm run build
```

For a one-command package setup, the Composer manifest also defines:

```powershell
composer run setup
```

The setup script copies `.env` when needed, generates the application key, migrates the database, installs frontend dependencies, and builds assets.

### Run locally

Start Vite and Laravel in separate terminals:

```powershell
npm run dev
```

```powershell
php artisan serve --host=127.0.0.1 --port=8000
```

Open `http://127.0.0.1:8000`.

The default mail transport is `log`, and the default queue connection is `database`. Start a queue worker for queued mail or job processing:

```powershell
php artisan queue:work
```

Clear cached configuration after changing environment values:

```powershell
php artisan optimize:clear
```

### Demo accounts

The database seeders create these accounts:

| Role | Email | Password |
| --- | --- | --- |
| Administrator | `admin@cinebook.test` | `password` or `SEED_PASSWORD` |
| Staff | `staff@cinebook.test` | `password` or `SEED_PASSWORD` |
| Customer | `customer@cinebook.test` | `password` or `SEED_PASSWORD` |

Set `SEED_PASSWORD` before seeding to replace the default password. Demo accounts and records are intended only for local development and demonstrations.

The staff demo seeder can be run separately:

```powershell
php artisan db:seed --class=StaffDemoSeeder
```

For a disposable local reset:

```powershell
php artisan migrate:fresh --seed
```

## Environment Configuration

The checked-in `.env.example` provides SQLite, database-backed sessions/cache, database queues, and log mail delivery. Add payment variables manually to your local `.env`.

| Variable | Purpose |
| --- | --- |
| `APP_URL` | Application URL |
| `APP_ENV` | Laravel environment |
| `DB_CONNECTION` | Database driver |
| `DB_DATABASE` | SQLite file or MySQL database |
| `DB_HOST` | MySQL host, when used |
| `DB_PORT` | MySQL port, when used |
| `DB_USERNAME` | MySQL username, when used |
| `DB_PASSWORD` | MySQL password, when used |
| `QUEUE_CONNECTION` | Queue backend |
| `MAIL_MAILER` | Mail transport |
| `STRIPE_SECRET_KEY` | Stripe test secret key |
| `STRIPE_SECRET` | Legacy fallback for the Stripe secret |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret |
| `SEED_PASSWORD` | Password used by development seeders |
| `CINEBOOK_CURRENCY` | Currency code; defaults to `usd` |
| `CINEBOOK_SAMPLE_TRAILER_URL` | Optional sample movie trailer URL |

Never commit `.env` or real credentials.

## Stripe Test Payments

The checkout implementation currently requires a test-mode Stripe secret key beginning with `sk_test_`. Live keys are intentionally rejected by `StripeGateway`.

```dotenv
STRIPE_SECRET_KEY=sk_test_replace_with_your_test_secret_key
STRIPE_WEBHOOK_SECRET=whsec_replace_with_your_webhook_signing_secret
```

Start the local listener:

```powershell
stripe login
stripe listen --events checkout.session.completed,checkout.session.expired,checkout.session.async_payment_succeeded,checkout.session.async_payment_failed,payment_intent.succeeded,refund.updated,refund.failed --forward-to http://127.0.0.1:8000/stripe/webhook
```

Copy the listener's `whsec_...` value into `.env`, then run:

```powershell
php artisan optimize:clear
```

Stripe's standard test card `4242 4242 4242 4242` can be used with a future expiration date and any valid CVC. Complete checkout through the application rather than sending standalone test events.

This version does not support live Stripe checkout or live refund processing.

## Testing

Pest is configured for Unit and Feature suites. PHPUnit's test environment uses an in-memory SQLite database, array sessions/cache, the array-style mail transport, and synchronous queues.

Run the complete suite:

```powershell
php artisan test --compact
```

Run a test file:

```powershell
php artisan test --compact tests\Feature\CustomerBookingPagesTest.php
```

Run by test name:

```powershell
php artisan test --compact --filter=TestName
```

Format changed PHP files with:

```powershell
vendor\bin\pint --dirty --format agent
```

The test suite includes customer booking flows, authentication, role access, staff admission, staff lookup and roster pages, admin catalog and operation pages, payments, refunds, and Stripe webhook behavior.

## Technical Highlights

- Database transactions and row locks protect seat-hold creation.
- Active-seat uniqueness rules prevent simultaneous active holds for the same showtime seat.
- Stripe events are stored by event ID and only processed once.
- Webhook amount and currency are checked against the saved payment.
- Checkout and refund operations use idempotency keys.
- Booking confirmation creates booking items and tickets only after validation.
- Ticket scans are persisted with the staff member, showtime, token hash, result, and timestamp.
- Role middleware separates customer, staff, and administrator access.
- Booking and cancellation rules are centralized in actions and services.
- Editable settings provide defaults for hold duration, seat limits, cancellation window, and premium surcharges.

## Current Limitations

- Live Stripe payments and refunds are not supported.
- `docs/how-double-booking-is-prevented.md` is currently a structural placeholder.
- `ExpireHoldsAction` and the referenced hold/reconciliation Artisan command classes are currently placeholders.
- The repository does not include a deployed demo URL or existing README UI screenshots.
- Demo seeders and accounts must not be used in production.
- Mail uses Laravel's log transport unless SMTP or another delivery service is configured.

## Troubleshooting

### Frontend assets do not load

Start Vite:

```powershell
npm run dev
```

Or rebuild and clear caches:

```powershell
npm run build
php artisan optimize:clear
```

### Artisan uses the wrong PHP version

Check the active executable:

```powershell
php -v
php --ini
```

Run Artisan with the required PHP executable explicitly if necessary.

### SQLite migration fails

Verify `database/database.sqlite` exists and `.env` contains:

```dotenv
DB_CONNECTION=sqlite
```

Then run:

```powershell
php artisan migrate
```

### Stripe checkout fails

- Confirm `STRIPE_SECRET_KEY` starts with `sk_test_`.
- Confirm the listener forwards to port `8000`.
- Confirm `STRIPE_WEBHOOK_SECRET` is the listener's current signing secret.
- Run `php artisan optimize:clear`.
- Inspect `storage/logs/laravel.log`.

### Queued work is not processed

Start a worker:

```powershell
php artisan queue:work
```

Restart workers after application deployments:

```powershell
php artisan queue:restart
```

## Contributor

- **GitHub:** [@moinuddin2003](https://github.com/moinuddin2003)
- **GitHub:** [@abdullahmansoor321](https://github.com/abdullahmansoor321)
- **GitHub:** [@AHM3D-RAZA](https://github.com/AHM3D-RAZA)
- **GitHub:** [@irfansdev](https://github.com/irfansfdev)

