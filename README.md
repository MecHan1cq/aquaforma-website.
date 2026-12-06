# AquaForma — client platform

AquaForma is a multilingual water-architecture website with a client portal, FastAPI backend and PostgreSQL database. The root of this folder is the deployable project. Older nested copies and ZIP archives are retained as source backups; Render uses the root files described below.

## What is included

The main landing page retains its RU / PL / EN / DE / FR language switcher. Existing portal pages remain in their supplied English copy. The dedicated checkout and payment-result pages follow the existing AquaForma visual system.

### Public website
- Existing AquaForma landing page, services, video and visual project section.
- A new explanation section: why a waterfall can add well-being, architectural, property and commercial value.
- Portfolio page with the supplied local reference images.
- Dedicated client pages:
  - `application.html` — private owner / investor waterfall application.
  - `courses.html` — Flowerbeds and Alpine Gardens, group and private formats.
  - `products.html` — product catalogue and invoice requests.
  - `checkout.html` — dedicated Stripe Checkout hand-off page (card entry is hosted by Stripe).
  - `payment-result.html` — displays payment state from the backend; it does not treat a browser redirect as proof of payment.
  - `consultation.html` — questions with an optional file attachment.

### Client records and database
- Project applications store first name, last name, email, phone / WhatsApp, street address, country / city, five project answers and optional additional information.
- Project photos, videos and PDFs are stored as binary attachments in the database and shown in the admin dashboard.
- Consultation questions and their optional attachment are saved in the database.
- Course enrolment requests, products, invoice requests and Stripe payment records are saved in the database.
- The existing general contact form and `enquiries` table are retained. A small startup migration adds the new `status` column to an existing database if needed.

### Admin dashboard
- Open `/admin.html` on the deployed website.
- Sign in with `ADMIN_USERNAME` and `ADMIN_PASSWORD` configured on the API service.
- Review project applications, attachments, consultations, course requests, products, invoice requests, payments and general enquiries.
- Update request statuses, download attachments and add / hide products.
- Admin API endpoints require HTTP Basic authentication and should only be used over HTTPS.

### Course prices
The current defaults are:
- Group course: **€2,500 per person**
- Private course: **€5,000**

These values can be changed with `GROUP_COURSE_PRICE_EUR` and `PRIVATE_COURSE_PRICE_EUR` environment variables.

### Stripe and invoices
- Stripe Checkout is available for products only in this release. Course registrations remain enquiry / invoice workflows.
- The default online payment limit is **€500 per checkout** (`STRIPE_MAX_ONLINE_AMOUNT_CENTS=50000`). This is a configurable starting threshold; change it to the business-approved limit.
- Orders above the online limit are routed to an invoice request.
- Course enrolments are requests for availability and invoice details, not automatic Stripe charges.
- Stripe stays unavailable until real `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` values are configured.
- The webhook endpoint is `/api/stripe/webhook`. Configure Stripe to send `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed` and `checkout.session.expired` events to that endpoint. Verified event IDs are stored to prevent duplicate processing.
- A payment is marked as paid only after a valid Stripe webhook confirms it. The website does not simulate successful payments.

## Project structure

- `index.html`, `styles.css`, `script.js` — main website
- `application.html`, `courses.html`, `products.html`, `consultation.html`, `portfolio.html`, `admin.html` — portal pages
- `application.js`, `courses.js`, `products.js`, `consultation.js`, `admin.js` — page behaviour
- `assets/` — images, videos and illustrations
- `app.py` — deployed FastAPI API, database models, upload handling, admin endpoints, Resend notifications and Stripe integration
- `backend/app.py` — synchronized copy of the root API for clarity; Render starts the root `app.py`
- `aquaforma_project/` and the ZIP files — older backups, not used by the root Render build
- `requirements.txt` — Python dependencies
- `scripts/build_static.py` — builds the static website and injects the API URL
- `render.yaml` — Render Blueprint

## Deploy with Render

1. Upload the **contents of this root folder** to the root of a GitHub repository. Do not upload the entire parent folder as an extra nested directory.
2. In Render, choose **New + → Blueprint**, connect the repository and deploy the `render.yaml` Blueprint.
3. Confirm the API and static-site URLs assigned by Render. If they differ from the example URLs in `render.yaml`, update:
   - API service `ALLOWED_ORIGINS` to the exact static-site URL (no trailing slash).
   - Static service `API_BASE_URL` to the API URL.
   - API service `FRONTEND_URL` to the static-site URL.
4. In the API service's **Environment** settings, set `ADMIN_USERNAME` and `ADMIN_PASSWORD` to private values. Do not commit credentials.
5. Set email variables in the API service: `RESEND_API_KEY`, `OWNER_EMAIL`, and `EMAIL_FROM`. Verify the sending domain in Resend before using a branded sender address.
6. For payments, add Stripe **test-mode** `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET`. In Stripe Workbench / Developers → Webhooks, add `https://YOUR-API-URL/api/stripe/webhook` and subscribe to `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed`, and `checkout.session.expired`. Use Stripe CLI for local webhook forwarding if needed.
7. Confirm `API_BASE_URL` on the Static Site equals the actual API service URL shown by Render. The archive's existing value is `https://aquaforma-api-qoaz.onrender.com`; retain it only if that is still the deployed API URL. `ALLOWED_ORIGINS` and `FRONTEND_URL` must contain the exact public static-site origin, without a trailing slash.
8. Deploy both services. Check `/health/live` for process liveness and `/health` for database readiness (`healthy`, `database: connected`).
9. Submit a project application, consultation, course request and invoice request. Confirm the rows appear in `/admin.html`. Add a test product and complete a Stripe test-mode checkout. Do not use live keys for testing.
10. The Render Blueprint sets the API to the Starter instance class to avoid free-instance cold starts. This is a paid Render service. The PostgreSQL resource remains on the free plan in this template; check Render's current free-database expiry, backup and persistence terms before storing real customer records. Set a persistent database plan and backups for production.

**Database retention:** Render's free PostgreSQL option is intended for testing and may expire or have limited storage/backup guarantees. Choose a persistent database plan and configure backups before collecting real client data. File attachments are stored in PostgreSQL in this initial implementation, so database capacity and backups matter.

## Local development

Python 3.11+:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Run the API:

```bash
# Windows PowerShell:
$env:ADMIN_USERNAME="admin"
$env:ADMIN_PASSWORD="replace-with-a-long-password"
uvicorn app:app --reload
```

The local database defaults to SQLite (`aquaforma.db`). Open `http://127.0.0.1:8000/docs` for API documentation. For local static-site testing, set `API_BASE_URL` in the frontend JavaScript files to `http://127.0.0.1:8000`, or build with:

```bash
# macOS / Linux:
API_BASE_URL=http://127.0.0.1:8000 python scripts/build_static.py

# Windows PowerShell:
$env:API_BASE_URL="http://127.0.0.1:8000"
python scripts/build_static.py
```

## Upload limits and storage

- Up to 25 MB per file.
- Up to 50 MB total across one project application.
- Consultation attachment: one file up to 25 MB.
- Accepted formats: JPG, PNG, WEBP, GIF, HEIC, HEIF, MP4, MOV, WEBM and PDF.
- Files are stored in the database, not in the temporary web-service filesystem. For a high-volume production portfolio or large video uploads, move binary files to private object storage (for example, S3 or Cloudflare R2) and keep only file metadata in PostgreSQL.

## Before public launch

- Confirm that the supplied portfolio images may be used and label illustrative images accurately. Do not present reference images as completed client projects unless verified.
- Replace placeholder contact details and confirm the business identity.
- Publish a privacy notice and terms appropriate to the business location and target markets. The consent text in the forms is a basic starting point, not a substitute for a reviewed privacy policy.
- Set a persistent database plan, backups, monitoring and anti-spam / rate limiting.
- Set a strong unique admin password. Keep all Stripe and database credentials private.
- Confirm the group / private course prices and the €500 default online payment threshold before accepting orders.


## Environment variables

See `.env.example` for a secret-free template. Required production settings:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string supplied by Render |
| `ALLOWED_ORIGINS` | Comma-separated exact frontend origins |
| `FRONTEND_URL` | Public static-site base URL used for Stripe return URLs |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | Admin HTTP Basic credentials; keep private |
| `RESEND_API_KEY` | Resend server-side API key |
| `OWNER_EMAIL` | Destination for owner notifications |
| `EMAIL_FROM` | Verified Resend sender, e.g. `AquaForma <notifications@your-domain.com>` |
| `STRIPE_SECRET_KEY` | Stripe secret key; use `sk_test_...` while testing |
| `STRIPE_WEBHOOK_SECRET` | Signing secret for the configured webhook endpoint |
| `STRIPE_MAX_ONLINE_AMOUNT_CENTS` | Maximum Stripe checkout total in euro cents; `50000` = €500 |

## Email behaviour

After a record is committed to PostgreSQL, the API attempts an owner notification and a client confirmation through Resend's HTTPS API. Email delivery errors are logged and do not roll back the saved request. The notification helper uses a shared branded HTML layout with request-type-specific subject and content fields. If `RESEND_API_KEY` is absent, email is skipped. A verified sending domain and valid `EMAIL_FROM` are required for production delivery.

## Database changes

Startup uses SQLAlchemy `create_all` for new tables and additive checks for the new invoice billing fields and payment metadata. The migration does not drop or rewrite existing rows. A `stripe_webhook_events` table records processed Stripe event IDs. Back up the production database before deployment and validate the migration against a staging copy first.

## API diagnostics and security

- `/health/live` confirms the process is running without querying PostgreSQL.
- `/health` performs a database connectivity check and returns HTTP 503 when the database is unavailable.
- Admin endpoints use HTTP Basic credentials and constant-time comparisons. Use HTTPS only; the browser stores the Basic credential in session storage for the active tab.
- `/api/admin/verify` has a lightweight per-process login-attempt limit. For multiple API instances, use a shared rate-limit service or gateway-level protection.
- CORS is restricted to `ALLOWED_ORIGINS`; do not use `*` in production.
- Stripe payment records become `paid` only after a valid signed webhook. Duplicate event IDs are ignored. The payment-result page reads the API status and does not mark a payment successful by itself.

## Test / verification notes

The source was syntax-checked and the API was exercised locally against a temporary SQLite database: health checks, admin authentication, contact submission, course enrolment, invoice submission, and admin overview returned expected responses. JavaScript files passed Node syntax checks and the static build was checked separately. This environment had no outbound network access and no Stripe credentials, Resend key, or live Render/PostgreSQL access, so external email delivery, Stripe Checkout creation, webhook signature verification against Stripe, and deployed admin login cannot be truthfully reported as end-to-end tested.
