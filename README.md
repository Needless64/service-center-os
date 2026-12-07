# Service Center OS

A full-stack service center management platform built for automotive and general repair shops. Manages the complete service lifecycle — from customer intake and booking through workshop operations, staff coordination, and automated WhatsApp/SMS reminders.

**Live Demo:** *Deploy to Vercel/Cloudflare Pages and configure secrets to activate.*

---

## Architecture Overview

```
service-center-os/
├── Frontend (Next.js 15, App Router)
│   ├── Public dashboard — customer-facing booking & status
│   ├── Admin portal — authenticated operations center
│   └── Sanity Studio — embedded CMS for content
├── Backend (Next.js API Routes + GitHub Actions Cron)
│   ├── Sanity CMS — structured content & relational data
│   ├── WhatsApp Business API — conversational booking & notifications
│   ├── Google Sheets — lightweight reporting & ledger
│   └── GitHub Actions — serverless cron (every 15 min)
└── Infrastructure
    ├── Vercel/Cloudflare Pages — edge hosting
    ├── Sanity.io — headless CMS
    ├── Meta WhatsApp Cloud API — messaging
    └── GitHub Actions — scheduled jobs (no dedicated scheduler needed)
```

---

## Core Features

### Customer-Facing
- **Service booking flow** — multi-step form with vehicle details, preferred slots, service type
- **Real-time status tracking** — live updates via WhatsApp & dashboard
- **Service history** — complete record per vehicle/customer
- **WhatsApp conversation** — natural language booking, queries, cancellations

### Admin Portal (Role-Based Access)
| Module | Capabilities |
|--------|--------------|
| **Bookings** | Kanban board (Pending → Confirmed → In Progress → Ready → Delivered), drag-drop, bulk actions |
| **Calendar** | Weekly/monthly view, mechanic assignment, bay allocation, conflict detection |
| **Customers** | CRM with search, filters, tags, communication log, lifetime value |
| **Operations** | Inventory alerts, parts ordering, bay utilization, technician workload |
| **Staff** | Role management (Admin, Manager, Technician, Receptionist), shift scheduling, permissions |
| **Analytics** | Revenue trends, service mix, technician efficiency, customer retention, NPS |

### Automation & Integrations
- **WhatsApp Business API** — session-aware conversations, template messages, media support, flow builder for booking/cancellation/reminders
- **Automated reminders** — 24h, 2h, and overdue notifications via GitHub Actions cron (every 15 min)
- **Google Sheets sync** — append-only ledger for bookings, revenue, parts; schema auto-migration on column changes
- **Sanity CMS** — dynamic content (service catalog, pricing, FAQs, announcements) with live preview
- **Webhook handling** — WhatsApp status callbacks, inbound message processing, delivery receipts

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Framework** | Next.js 15 (App Router, React 19) | Full-stack React with server components |
| **Styling** | Tailwind CSS 3.4 + clsx | Utility-first, responsive, dark mode ready |
| **CMS** | Sanity.io (v3) + next-sanity | Structured content, real-time sync, custom studio |
| **Messaging** | WhatsApp Cloud API (Meta) | Business conversations, templates, webhooks |
| **Data/Reporting** | Google Sheets API (googleapis v144) | Zero-infra tabular storage, append-only |
| **Auth** | bcryptjs + custom session (httpOnly cookies) | Admin authentication, role gates |
| **Scheduling** | node-cron + GitHub Actions | Serverless cron, no persistent scheduler |
| **Validation** | Zod (via API routes) | Runtime type safety |
| **Icons** | lucide-react | Consistent icon system |
| **Date/Time** | date-fns | Lightweight date manipulation |
| **Testing** | Vitest (planned) | Unit & integration tests |
| **Deploy** | Vercel / Cloudflare Pages | Edge hosting, automatic HTTPS |

---

## Project Structure

```
src/
├── app/
│   ├── (public)/
│   │   ├── layout.tsx           # Public shell, SEO metadata
│   │   ├── page.tsx             # Landing page
│   │   ├── book/                # Booking flow (multi-step)
│   │   ├── status/[id]/         # Public status lookup
│   │   └── globals.css          # Tailwind + design tokens
│   ├── (admin)/
│   │   ├── layout.tsx           # Auth guard, sidebar shell
│   │   ├── login/               # Admin auth (email + password)
│   │   ├── dashboard/           # Analytics overview
│   │   ├── bookings/            # Kanban + list views
│   │   ├── calendar/            # Weekly/monthly scheduler
│   │   ├── customers/           # CRM table + detail
│   │   ├── operations/          # Inventory, bays, workload
│   │   ├── staff/               # User management, roles
│   │   └── studio/              # Embedded Sanity Studio
│   ├── api/
│   │   ├── auth/                # Login, logout, session check
│   │   ├── bookings/            # CRUD, status transitions
│   │   ├── calendar/            # Slot generation, conflicts
│   │   ├── cron/reminders/      # GitHub Actions target (secured)
│   │   ├── sheets/              # Sync, webhook from Apps Script
│   │   ├── webhook/whatsapp/    # Meta webhook (verify + receive)
│   │   └── whatsapp/            # Send template, session messages
│   └── privacy/                 # GDPR/privacy page
├── components/
│   ├── ui/                      # Reusable primitives (Button, Card, Table, Modal, Select, DatePicker)
│   ├── blocks/                  # Composed sections (Hero, StatsGrid, ServiceCard)
│   ├── admin/                   # Admin-specific (KanbanColumn, CalendarWeek, CustomerRow)
│   └── dashboard/               # Charts, KPI cards, trend lines
├── lib/
│   ├── sanity/
│   │   ├── client.ts            # Sanity client (CDN + write)
│   │   ├── queries.ts           # GROQ queries (typed)
│   │   ├── mutations.ts         # Sanity writes (typed)
│   │   └── types.ts             # Sanity schema → TS types
│   ├── whatsapp/
│   │   ├── client.ts            # Meta Graph API wrapper
│   │   ├── conversationHandler.ts # Flow state machine
│   │   ├── intentParser.ts      # NLP-lite for booking intents
│   │   ├── messages.ts          # Template library
│   │   ├── sessionManager.ts    # 24h session window tracking
│   │   ├── slotHelper.ts        # Availability formatting
│   │   ├── locks.ts             # Per-user concurrency
│   │   └── language.ts          # i18n helpers
│   ├── sheets/
│   │   └── client.ts            # Google Sheets append + schema sync
│   ├── adminAuth.ts             # Session verification, role guards
│   ├── requireAdminSession.ts   # HOC for protected routes
│   ├── adminFetch.ts            # Authenticated fetch wrapper
│   ├── security.ts              # CSP, headers, rate limit helpers
│   └── utils.ts                 # Formatting, validation, constants
├── middleware.ts                # Auth redirect, CORS, security headers
└── sanity.config.ts             # Sanity schema, plugins, studio config
```

---

## Getting Started

### Prerequisites
- Node.js 20+
- Sanity.io account (free tier)
- Meta Developer account + WhatsApp Business API access
- Google Cloud project with Sheets API enabled
- GitHub repository (for Actions cron)

### 1. Clone & Install
```bash
git clone https://github.com/Needless64/service-center-os.git
cd service-center-os
npm install
```

### 2. Environment Variables
Copy `.env.local.example` to `.env.local` and fill:

```env
# --- Sanity CMS ---
NEXT_PUBLIC_SANITY_PROJECT_ID=your_project_id
NEXT_PUBLIC_SANITY_DATASET=production
SANITY_API_TOKEN=skxxx_write_token_for_mutations
NEXT_PUBLIC_SANITY_STUDIO_URL=https://your-studio.sanity.studio

# --- WhatsApp Business API ---
WHATSAPP_PHONE_NUMBER_ID=1234567890
WHATSAPP_ACCESS_TOKEN=EAAxxx_long_lived_token
WHATSAPP_APP_SECRET=your_app_secret
WHATSAPP_VERIFY_TOKEN=your_webhook_verify_token
WHATSAPP_TEMPLATE_NAMESPACE=your_template_namespace

# --- Google Sheets ---
GOOGLE_SERVICE_ACCOUNT_EMAIL=service-account@project.iam.gserviceaccount.com
GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
GOOGLE_SHEETS_SPREADSHEET_ID=1abc...
GOOGLE_SHEETS_SHEET_NAME=Bookings

# --- Admin Auth ---
ADMIN_SESSION_SECRET=openssl_rand_base64_32
ADMIN_EMAIL=admin@yourshop.com
ADMIN_PASSWORD_HASH=bcrypt_hash_of_password

# --- GitHub Actions Cron ---
APP_URL=https://your-domain.vercel.app
CRON_SECRET=openssl_rand_base64_32

# --- App ---
NEXT_PUBLIC_APP_URL=https://your-domain.vercel.app
NEXT_PUBLIC_SHOP_NAME="Your Service Center"
NEXT_PUBLIC_SHOP_PHONE="+15551234567"
NEXT_PUBLIC_SHOP_ADDRESS="123 Main St, City, State"
```

### 3. Sanity Studio Setup
```bash
# Deploy Sanity schema
npx sanity deploy --project-id YOUR_PROJECT_ID

# Or run locally
npx sanity dev --port 3333
```
The studio is embedded at `/admin/studio` when authenticated.

### 4. WhatsApp Business API
1. Create Meta App → Add WhatsApp Business API product
2. Configure webhook: `https://your-domain.vercel.app/api/webhook/whatsapp`
3. Set verify token = `WHATSAPP_VERIFY_TOKEN`
4. Subscribe to: `messages`, `message_template_status_update`
5. Create message templates in Meta console (booking_confirmed, reminder_24h, reminder_2h, status_update)

### 5. Google Sheets
1. Create Google Cloud project → Enable Sheets API
2. Create service account → Grant Editor access to target spreadsheet
3. Download JSON key → Extract `client_email` and `private_key`
4. Spreadsheet columns managed automatically via `lib/sheets/client.ts`

### 6. GitHub Actions Cron
Add repository secrets (Settings → Secrets → Actions):
- `APP_URL` — your production URL
- `CRON_SECRET` — matches `CRON_SECRET` in `.env.local`

Workflow runs every 15 minutes, calls `/api/cron/reminders` with `x-cron-secret` header.

### 7. Run Locally
```bash
npm run dev          # Next.js on :3000
npm run sanity       # Sanity Studio on :3333 (separate terminal)
```

### 8. Deploy
**Vercel (recommended):**
```bash
npx vercel --prod
# Add all env vars in Vercel dashboard
# Add GitHub Actions secrets
```

**Cloudflare Pages:**
```bash
npm run build
# Connect repo in Cloudflare Pages dashboard
# Set build command: npm run build
# Set output directory: .vercel/output/static (or configure for Next.js)
# Add env vars and secrets
```

---

## API Reference

### Public Endpoints
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/bookings/availability?date=2026-01-15` | Available slots for date |
| POST | `/api/bookings` | Create booking (customer) |
| GET | `/api/bookings/[id]/status` | Public status lookup |

### Admin Endpoints (Require Auth)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/admin/bookings` | List with filters, pagination |
| PATCH | `/api/admin/bookings/[id]` | Update status, assign tech, notes |
| GET | `/api/admin/calendar?week=2026-W03` | Weekly schedule |
| POST | `/api/admin/calendar/assign` | Assign booking to bay/tech |
| GET | `/api/admin/customers` | Search, filter, export |
| GET | `/api/admin/analytics?range=30d` | KPIs, charts data |
| POST | `/api/admin/staff` | Create staff account |
| PATCH | `/api/admin/staff/[id]` | Update role, permissions |

### Webhooks
| Method | Path | Source | Description |
|--------|------|--------|-------------|
| GET | `/api/webhook/whatsapp` | Meta | Webhook verification |
| POST | `/api/webhook/whatsapp` | Meta | Inbound messages, status |
| POST | `/api/cron/reminders` | GitHub Actions | Trigger reminder job |

### WhatsApp Conversation Flow
```
User → "Book service" 
  → Intent: booking_request
  → Ask: vehicle, service type, preferred date/time
  → Check availability (Sanity + Sheets)
  → Offer slots → User picks
  → Create booking → Send template: booking_confirmed
  → Schedule reminders (cron picks up)
  → 24h before → Send template: reminder_24h
  → 2h before → Send template: reminder_2h
  → On arrival → Staff updates status → Send: status_update
```

---

## Security

- **Admin auth** — bcrypt password hash, httpOnly secure cookies, 7-day session, CSRF via SameSite=Strict
- **Role-based access** — Admin, Manager, Technician, Receptionist with granular permissions
- **Webhook verification** — HMAC-SHA256 validation of Meta signatures
- **Cron endpoint** — Shared secret header (`x-cron-secret`), rate-limited
- **Rate limiting** — Per-IP on public endpoints (booking, status lookup)
- **CSP & headers** — `middleware.ts` sets strict CSP, HSTS, X-Frame-Options, Referrer-Policy
- **Input validation** — Zod schemas on all API routes
- **Secrets management** — All credentials in environment variables / platform secrets, never in code

---

## Data Model (Sanity)

Key document types:
- `service` — name, description, basePrice, estimatedDuration, category
- `booking` — customer (ref), vehicle, service (ref), status, assignedTech, bay, slots, timestamps
- `customer` — name, phone, email, vehicles[], tags, notes, createdAt
- `staff` — name, email, role, permissions[], shiftSchedule, active
- `bay` — name, type (lift/flat/tyre), equipment[], active
- `inventoryItem` — name, sku, minStock, currentStock, supplier, unitCost
- `reminderLog` — booking (ref), type, sentAt, status, messageId

---

## Extending the System

### Add a New WhatsApp Flow
1. Add template in Meta console
2. Add message key in `lib/whatsapp/messages.ts`
3. Extend `conversationHandler.ts` state machine
4. Add intent patterns in `intentParser.ts`

### Add a New Admin Module
1. Create route under `src/app/admin/[module]/`
2. Add API routes under `src/app/api/admin/[module]/`
3. Add components in `src/components/admin/`
4. Update sidebar navigation in `AdminLayoutClient.tsx`
5. Define permissions in `lib/adminAuth.ts`

### Custom Analytics
- Query `usage_logs` in Google Sheets or Sanity
- Add chart components in `src/components/dashboard/`
- Wire into `/api/admin/analytics`

---

## Testing

```bash
npm run test         # Vitest (unit + integration)
npm run test:watch   # Watch mode
npm run lint         # ESLint + TypeScript check
npm run typecheck    # tsc --noEmit
```

---

## Deployment Checklist

- [ ] All environment variables set in hosting platform
- [ ] Sanity project deployed with production dataset
- [ ] WhatsApp webhook URL updated to production domain
- [ ] WhatsApp templates approved in Meta console
- [ ] Google Sheets service account has Editor access
- [ ] GitHub Actions secrets configured
- [ ] Admin credentials rotated from defaults
- [ ] CSP allows your Sanity Studio domain
- [ ] Custom domain configured with HTTPS
- [ ] Backup strategy for Google Sheets / Sanity export

---

## License

MIT — Free for commercial and private use.

---

## Support & Contributing

- **Issues:** [GitHub Issues](https://github.com/Needless64/service-center-os/issues)
- **Discussions:** [GitHub Discussions](https://github.com/Needless64/service-center-os/discussions)
- **Security:** Email security@yourdomain.com (not public)

---

*Built with Next.js 15, Sanity, WhatsApp Cloud API, and GitHub Actions. Designed for real-world service centers — reliable, observable, and extensible.*