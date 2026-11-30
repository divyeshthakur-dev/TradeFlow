# TradeFlow Lite – Simplified Project Practice Guide

**Project type:** Multi-tenant B2B procurement SaaS (RFQ → Offer → Order → Stock → Invoice → Payment)  
**Target level:** Full Stack / MERN developer preparing for 2+ years of experience interviews  
**Implementation style:** Frontend + Backend together, 10 short phases  
**Estimated effort:** about 25–30 focused working days (about 5–6 weeks at 4–5 hours a day)  
**Status:** Planning and practice guide only — no application code is included

---

## 0. What changed from the original plan (read this first)

The original plan was a complete SaaS with 14 phases. TradeFlow Lite keeps the same business story and the **same full technology stack**, but removes repeated CRUD, extra tables and duplicate screens.

| Area | Original | Lite |
|---|---|---|
| Phases | 14 | 10 (Phase 0–9) |
| User roles | 9 | 6 |
| Frontend apps | 2 | 2 (both needed for React + Next.js practice) |
| MySQL tables | 21 | 13 |
| MongoDB collections | 6 | 6 (offer revisions are embedded; notifications are now core) |
| API endpoints | about 67 | about 50 |
| Separate phases for UI system, testing, directories, discovery | 4 phases | Merged into other phases |

### What was removed or merged, and where the learning moved

Nothing in this table is a lost topic. Each removed item has a new home.

| Removed / merged | Learning topic you still practise | Where it lives now |
|---|---|---|
| Customer and Supplier directory CRUD (old Phase 4) | CRUD, reusable table, server-side filter/sort/pagination, debounce, stale-request race, soft delete | Members table (Phase 2), Product catalog (Phase 3), Orders list (Phase 5). A "customer" or "supplier" is simply an organization with type `BUYER` or `SUPPLIER`. |
| `roles`, `permissions`, `role_permissions` tables | RBAC vs permission-based authorization, `requirePermission` middleware | Role enum on membership + a permission map in code (Phase 2). Explain the database-driven version as an interview answer. |
| Sales Manager, Procurement Manager, Buyer User (3 roles) | Role-based UI, least privilege | One **Buyer** role |
| Owner and Organization Admin (2 roles) | Admin permissions, last-owner protection | One **Org Admin** role (creator is the first admin) |
| `warehouses` and `stock_reservations` tables | Transactions, atomic reservation, concurrency, "release exactly once" | `inventory_items.reserved` + `stock_movements` + order-status guards (Phase 5) |
| `invoice_items` table, discounts, printable invoice | Money precision, snapshots, immutable financial records | Invoice reuses the order-item snapshot; one flat tax rate; print stylesheet is Stretch (Phase 6) |
| Payment-intent flow with a sandbox provider | Webhooks, signature verification, idempotency, out-of-order events | A small mock-provider script sends signed webhooks (Phase 6) |
| Reconciliation screen | Retry and reconciliation | "Failed webhook events" list with a Retry button (Phase 6) |
| Presence indicator, order-linked chat | Socket auth, rooms, dedup, reconnect | One chat thread per RFQ + supplier; typing indicator kept (Phase 7) |
| Five analytics endpoints, one dashboard per role | SQL aggregates, Mongo aggregation, N+1, caching, partial failure | Two endpoints and one dashboard with role-based widgets (Phase 8) |
| Separate UI-system phase | Reusable components, accessibility, responsive design, shadcn/ui, GSAP | Components built in Phase 0 and as needed; accessibility and GSAP in Phase 8 |
| Separate testing phase | Vitest, React Testing Library, Supertest, Playwright | A "Tests" task in every phase; Playwright in Phase 8 |
| Separate discovery phase with wireframes for every screen | Requirements, state machines, ADRs | One-page decisions in Phase 0 (3 ADRs) |
| Bulk status change, `business_contacts`, extra supplier-only routes | — | Dropped (repetition only) |

---

## 1. How to use this guide

### Core and Stretch

- Everything is **Core** unless it is marked **(Stretch)**.
- If you run out of time, skip Stretch items first.
- Never skip these: tenant isolation, transactions, idempotency, validation and tests. They are what interviewers probe.

### Daily loop for every feature

1. Write the API contract and the UI states first (loading, empty, error, forbidden).
2. Build the backend rule and database change. The frontend is never the security layer.
3. Build the frontend against the real API (no mock-only screens).
4. Write the tests listed for the phase.
5. Do one practice challenge (machine-coding, debug drill or scenario) from the phase.

### Definition of done

A feature is done only when it works end to end, validates input, handles errors, enforces permissions on the API and has at least the relevant tests.

### Time-boxing tip

Machine-coding rounds are usually 60–90 minutes. Each phase has timed challenges. Do them **after** the phase, from a blank folder, without copying your own project code. That is the real interview practice.

---

## 2. Product definition

### 2.1 What is TradeFlow Lite?

Buyer organizations ask for quotes, supplier organizations respond, and an accepted offer becomes an order that reserves stock, gets fulfilled, is invoiced and is paid.

**Core journey:**

**Buyer creates RFQ → Suppliers submit offers → Buyer accepts one offer → Order is created and stock reserved → Warehouse fulfils → Finance issues invoice → Payment arrives by webhook → Users get notifications and can chat throughout.**

Every organization has a type: `BUYER` or `SUPPLIER`. One person can belong to several organizations with a different role in each.

### 2.2 Roles (6)

| Role | App | What they can do |
|---|---|---|
| Platform Admin | Dashboard | List organizations, suspend/reactivate a workspace. Cannot read private business data. Assigned securely in the database, never self-assigned. |
| Org Admin | Dashboard | Manage members, invitations and roles; see all modules of their own organization and analytics. |
| Buyer | Portal | Browse catalog, create RFQs, compare offers, accept/reject, track orders and invoices, chat with suppliers. |
| Supplier | Portal | Manage own products, see only RFQs assigned to them, submit/revise/withdraw offers, see orders from their offers, chat. |
| Warehouse Operator | Dashboard | Inventory, stock adjustments, order fulfilment, stock movements. Cannot touch invoices or payments. Belongs to a supplier organization. |
| Finance Officer | Dashboard | Invoices, payments, failed webhook events. Read-only orders. Cannot change stock or products. Belongs to a supplier organization. |

### 2.3 Permission map (implemented in Phase 2)

The organization type also restricts actions (a `BUYER` organization cannot submit offers).

| Permission | Admin | Buyer | Supplier | Warehouse | Finance |
|---|:-:|:-:|:-:|:-:|:-:|
| `members:manage` | ✓ | | | | |
| `catalog:write` | ✓ | | ✓ | | |
| `rfq:create` | ✓ | ✓ | | | |
| `offer:submit` | ✓ | | ✓ | | |
| `offer:accept` | ✓ | ✓ | | | |
| `order:read` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `order:fulfil` | ✓ | | | ✓ | |
| `inventory:manage` | ✓ | | | ✓ | |
| `invoice:manage` | ✓ | | | | ✓ |
| `invoice:read` | ✓ | ✓ | ✓ | | ✓ |
| `chat:use` | ✓ | ✓ | ✓ | | |
| `analytics:read` | ✓ | ✓ | ✓ | ✓ | ✓ |

**Authorization rule:** the UI may hide actions, but the Express API must independently check the authenticated user, organization membership, permission and ownership of the requested record. Hiding a button is not security.

### 2.4 Scope and non-goals

**In scope:** multi-tenancy, RBAC, catalog, RFQ/offer lifecycle, orders and inventory, invoices and webhook payments, real-time chat and notifications, dashboards, validation, testing, deployment.

**Out of scope:** microservices, Kubernetes, accounting/tax engines, real bank or card integration, recommendation engines, native apps, AI features.

Build a **modular monolith**: one Express API split into business modules, two frontends and clear database boundaries.

---

# 3. Technology architecture

## 3.1 Applications

| Application | Technology | Responsibility | Users |
|---|---|---|---|
| Operations Dashboard | React + TypeScript + Vite | Internal authenticated dashboard | Platform Admin, Org Admin, Warehouse, Finance |
| Buyer & Supplier Portal | Next.js (App Router) + TypeScript | Public catalog (SSR, metadata) and authenticated buyer/supplier workflows | Buyer, Supplier |
| API Server | Node.js + Express + TypeScript | Token verification, authorization, business rules, REST, webhooks, Socket.IO | Both frontends, payment provider |

Both frontends use the same API contracts. Do not duplicate business rules in them.

**Next.js guideline:** use Server Components for server-rendered data and pages; use Client Components only for interaction (forms, filters, sockets). A server-rendered page is not a substitute for API authorization.

## 3.2 Technology-to-phase map

Every technology from your resume analysis is used. Testing tools are additions, not resume claims.

| Technology | Where it is used | Phase |
|---|---|---|
| JavaScript (ES6+) | Utility exercises, async flows, closures, data transforms | All (see section 7) |
| TypeScript | Both frontends, API, shared contracts | 0 onward |
| React.js | Dashboard, forms, tables, wizards, chat UI | 0 onward |
| Next.js | Portal, public catalog, metadata, server/client components | 0, 3 |
| HTML5 | Semantic forms, tables, landmarks, accessibility | 0, 8 |
| CSS3 | Grid, Flexbox, responsive behaviour, print styles | 0, 8 |
| Tailwind CSS | Styling in both frontends | 0 onward |
| shadcn/ui | Dialog, Table, Tabs, Dropdown, form controls | 0 onward |
| GSAP | Landing hero and onboarding transition only | 8 |
| Vite | Dashboard dev server and build | 0, 8 |
| Node.js | API runtime, outbox worker job | 0, 5 |
| Express.js | Routing, middleware, error handling | 0 onward |
| MVC Architecture | Route → controller → service → repository | 0 onward |
| REST APIs | Frontend ↔ backend contract | All |
| MongoDB + Mongoose | Products, RFQs, offers, conversations, messages, notifications | 3, 4, 7 |
| MySQL + Prisma ORM | Users, orgs, orders, inventory, invoices, payments | 1, 2, 5, 6 |
| Supabase / Supabase Auth | Identity, email/password, OAuth, reset, sessions | 1 |
| JWT | API verifies Supabase access tokens | 1 |
| OAuth | Google sign-in | 1 |
| Redux | Classic reducer/store exercise (separate small task) | 4 |
| Redux Toolkit | Unsaved RFQ wizard draft, offer comparison selection | 4 |
| TanStack Query | All server data: fetching, caching, mutations, invalidation | 2 onward |
| Socket.IO | Authenticated chat, typing, notifications | 7 |
| Webhooks | Signed payment events, idempotent processing | 6 |
| Git / GitHub | Branches, PRs, merge conflicts, reverts | 0 onward |
| Postman | Collection, environments, negative tests | 0 onward |
| VS Code | Debugger launch configs, breakpoints, refactoring | 0 onward |
| Vercel / Render | Deploy portal + dashboard / API | 9 |
| Data Structures & Algorithms | Business utility exercises with tests | All (section 7) |
| Vitest, React Testing Library, Supertest, Playwright | Unit, component, API and end-to-end tests | Every phase; Playwright in 8 |
| Zod (optional) | Shared runtime validation | 1 onward (Stretch) |

## 3.3 State management rules

| Tool | Use it for |
|---|---|
| Local React state | Field values, dialog open/closed, tabs |
| React Context | Theme, active-organization context, small UI config |
| Redux Toolkit | Client-only workflow state spanning components (unsaved RFQ draft, comparison selection) |
| TanStack Query | Everything that comes from the server (products, RFQs, orders, invoices) |

Never keep the same server record in both Redux and TanStack Query.

## 3.4 Database ownership

- **Supabase Auth** owns passwords, sessions, OAuth and token issuance. Store only the Supabase user UUID in `app_users`. Never store passwords or hashes yourself.
- **MySQL + Prisma** owns relational and financial records that need transactions: users, organizations, memberships, invitations, orders, inventory, invoices, payments, webhook events, audit logs, outbox.
- **MongoDB + Mongoose** owns flexible/document records: products, RFQs, offers, conversations, messages, notifications.

**Cross-database rule:** MongoDB and MySQL cannot share one transaction. Store the other database's ID as a plain string, validate it in the service layer, and use an explicit state, an idempotency key and an outbox/retry record for workflows touching both. Never call MongoDB or the network inside a long MySQL transaction.

## 3.5 Repository and backend layout

```text
tradeflow/
  apps/
    dashboard/     # React + Vite + TypeScript
    portal/        # Next.js + TypeScript
    api/           # Node + Express + TypeScript
  packages/
    contracts/     # Shared DTOs, enums, permission keys
  docs/
    architecture.md   # diagram, state machines, 3 ADRs
  postman/
  README.md
```

```text
apps/api/src/
  config/  middleware/  shared/  sockets/  jobs/
  modules/
    auth/ organizations/ catalog/ rfqs/ orders/
    invoices/ chat/ notifications/ analytics/
  database/ (mysql/, mongodb/)
  app.ts  server.ts
```

Inside each module keep: **route → controller (HTTP only) → service (business rules) → repository (Prisma/Mongoose) → validation → tests**.

## 3.6 API conventions

- Versioned prefix `/api/v1`; nouns for resources, HTTP verbs for actions.
- Consistent success envelope and error shape with a stable `code`; include a request ID.
- Correct status codes: 200, 201, 204, 400, 401, 403, 404, 409, 422, 500.
- Filters, sorting and pagination via query params. Paginated response: `items, page, pageSize, totalItems, totalPages`.
- Validate params, query and body. Sort fields come from an allowlist.
- `organizationId` from the client is a request, not proof. Verify membership on every call and scope every query by tenant.
- Define idempotency for retried operations: order creation, payments, webhooks, messages.
- Never expose stack traces, secrets or internal errors to the browser.

---

# 4. Data model blueprint

Create each model only when its phase starts.

## 4.1 MySQL tables (Prisma) – 13

| Table | Key fields / purpose | Key constraints |
|---|---|---|
| `app_users` | `id`, `supabase_user_id`, `email`, `display_name`, `is_platform_admin`, timestamps | Unique `supabase_user_id`; no password |
| `organizations` | `id`, `name`, `slug`, `type` (BUYER/SUPPLIER), `status`, timestamps | Unique slug |
| `memberships` | `id`, `organization_id`, `user_id`, `role`, `status` | Unique (organization, user) |
| `invitations` | `id`, `organization_id`, `email`, `role`, `token_hash`, `expires_at`, `accepted_at`, `status` | Token stored hashed; one-time use |
| `orders` | `id`, `order_number`, `buyer_org_id`, `seller_org_id`, `source_offer_id`, `status`, `currency`, totals, timestamps | Unique order number; **unique `source_offer_id`** (idempotency) |
| `order_items` | `id`, `order_id`, `product_id`, SKU/name/unit price/quantity snapshots | Snapshot is immutable |
| `inventory_items` | `id`, `seller_org_id`, `product_id`, `sku`, `on_hand`, `reserved` | Unique (org, product); `on_hand >= reserved >= 0` |
| `stock_movements` | `id`, `inventory_item_id`, `type`, `quantity_delta`, `reference_type`, `reference_id`, `created_by` | Append-only |
| `invoices` | `id`, `invoice_number`, `order_id`, totals, tax, `status`, `issued_at`, `due_at` | Unique invoice number; one invoice per order |
| `payments` | `id`, `invoice_id`, `provider`, `provider_reference`, `amount`, `currency`, `status`, `paid_at` | Unique provider reference |
| `webhook_events` | `id`, `provider`, `provider_event_id`, `type`, `status`, `received_at`, `processed_at`, `payload_hash` | Unique (provider, event id) |
| `audit_logs` | `id`, `organization_id`, `actor_user_id`, `action`, `resource_type`, `resource_id`, safe metadata | Append-only |
| `outbox_events` | `id`, `type`, `aggregate_id`, `payload`, `status`, `attempts`, `next_retry_at` | Durable retry record |

## 4.2 MongoDB collections (Mongoose) – 6

| Collection | Key fields / purpose | Indexes / notes |
|---|---|---|
| `products` | `sellerOrganizationId`, `sku`, `name`, `category`, `specifications` (flexible), `unitPrice`, `currency`, `unit`, `status` | Unique (seller, SKU); text index; status + category |
| `rfqs` | `buyerOrganizationId`, `createdBy`, `title`, `items[]`, `invitedSupplierOrgIds[]`, `deliveryDate`, `status` | Buyer + status + date; invited supplier + status |
| `offers` | `rfqId`, `supplierOrganizationId`, `items[]`, `leadTimeDays`, `validUntil`, `revision`, `revisions[]`, `status` | RFQ + supplier unique; status |
| `conversations` | `rfqId`, `buyerOrganizationId`, `supplierOrganizationId`, `participantUserIds[]` | Unique (rfq, supplier) |
| `messages` | `conversationId`, `senderUserId`, `body`, `clientMessageId`, `createdAt` | Conversation + date; unique (conversation, sender, clientMessageId) |
| `notifications` | `recipientUserId`, `organizationId`, `type`, safe payload, `readAt` | Recipient + readAt + date |

## 4.3 Integrity rules

- Money is stored as **integer minor units** (for example paise) with a currency code. Never use floating point for authoritative money.
- Store timestamps in UTC; format in the browser.
- Preserve product, price and tax snapshots on orders and invoices.
- Use unique keys for retryable creates; use constraints plus transactions, not application checks alone.
- Status changes go through a service that validates allowed transitions.
- Add indexes for real query patterns only.
- IDs are not secrets. Never use "hard to guess" as authorization.

## 4.4 State machines

| Entity | States and transitions |
|---|---|
| RFQ | `DRAFT → OPEN → AWARDED` or `CANCELLED` |
| Offer | `SUBMITTED` (revisions stay here, `revision++`) `→ WITHDRAWN` or `→ ACCEPTANCE_REQUESTED → ACCEPTED`; `REJECTED`; back to `SUBMITTED` if order creation fails for stock |
| Order | `CONFIRMED → PICKING → DISPATCHED → DELIVERED`; `CANCELLED` allowed from `CONFIRMED` or `PICKING` |
| Invoice | `DRAFT → ISSUED → PARTIALLY_PAID → PAID`, or `VOID`. "Overdue" is derived from `due_at`, not stored. |
| Payment | `PENDING → SUCCEEDED` or `FAILED` |

---

# 5. Phase plan overview

| Phase | Title | Effort | You finish with |
|---|---|---|---|
| 0 | Plan and skeleton | 2–3 days | Decisions page, monorepo, both frontend shells, Express foundation, UI primitives |
| 1 | Authentication and onboarding | 3–4 days | Supabase login, OAuth, JWT verification, `/me`, create organization |
| 2 | Multi-tenancy, roles and members | 4 days | Tenant isolation, permission middleware, invitations, members table, platform admin |
| 3 | Product catalog and search | 3–4 days | MongoDB catalog, SSR public pages, supplier product management |
| 4 | RFQs and offers | 4–5 days | Redux Toolkit wizard, offers, comparison, accept flow |
| 5 | Orders and inventory | 4–5 days | Transactions, no overselling, outbox, fulfilment |
| 6 | Invoices, payments and webhooks | 3–4 days | Money logic, signed idempotent webhooks, retry |
| 7 | Real-time chat and notifications | 3 days | Authenticated Socket.IO, persisted messages and notifications |
| 8 | Dashboard, hardening and polish | 4 days | Role dashboard, Playwright, security, performance, accessibility, GSAP |
| 9 | Deployment and interview packaging | 2–3 days | Live deployment, README, demo script |

**If you only have 3 weeks:** do Phases 0–6 fully, then a reduced Phase 7 (messages only) and Phase 9. Phase 8 can shrink to the tenant-isolation, concurrency and webhook tests plus one Playwright journey.

---

# 6. Phase-by-phase plan

Each phase uses the same layout: Goal → Features → Roles & UI → Frontend → Backend → Database → Tests → Topics → Practice challenges → Checklist.

---

## Phase 0 – Plan and skeleton (2–3 days)

**Goal:** Decide the boundaries on one page, then create a working skeleton in which both frontends call one Express API.

### Features

- One-page requirements, roles and permission map (copy section 2.3), state machines (section 4.4) and data ownership (section 3.4).
- Three short ADRs: modular monolith vs microservices; why MongoDB + MySQL; why Supabase Auth owns passwords.
- Monorepo, Git/GitHub workflow, Postman collection and VS Code debug configuration.
- React + Vite dashboard shell, Next.js portal shell, Express API with `/api/v1/health`.
- Reusable UI primitives that every later phase reuses.

### Roles & UI

No business actions yet. Placeholder dashboard for staff roles; public landing and sign-in entry for the portal.

### Frontend tasks

**Dashboard (Vite):** app shell, routing, responsive sidebar, header, page container; typed API client with a configurable base URL; global loading and error fallback.

**Portal (Next.js):** App Router layout, public home and catalog placeholder, metadata, one Server Component and one Client Component with a written reason for each; API client safe for server and browser.

**Shared primitives (build once, reuse everywhere):** Button, Input, Select, Dialog, Dropdown, Tabs, Table, Pagination, Skeleton, Toast, StatusBadge, EmptyState, ErrorState. Use shadcn/ui plus Tailwind. Use semantic HTML5, CSS Grid and Flexbox.

### Backend tasks

- Express app and server entry; request logging with request ID; not-found handler; centralized error middleware with a stable error shape.
- Environment-variable validation at startup; CORS for known origins; graceful shutdown.
- Route/controller/service/repository folder structure; TypeScript strict mode, lint and format rules.

### Database

None yet. Create Prisma and Mongoose connection placeholders only.

### Tests

- Vitest and Supertest set up; one test for `/health` and one for the error middleware.

### Topics to practise

JS modules and async functions · TypeScript unions and narrowing · React composition and routing · Next.js Server vs Client Components · Vite role · Express middleware order · env vars · HTTP methods and status codes · Git branches, PRs and merge conflicts · VS Code debugging.

### Practice challenges

| Type | Challenge |
|---|---|
| Machine-coding (45 min) | Responsive layout with sidebar, header and content area, from a blank project |
| Machine-coding (30 min) | Typed `apiFetch` helper that handles non-2xx, JSON errors and timeouts consistently |
| Debug drill | The dashboard shows a CORS error: find the cause and explain why CORS is not authentication |
| Debug drill | Resolve a deliberate Git merge conflict without losing either change |
| Scenario | Explain liveness vs readiness for `/health`, and why you start with a monolith |

### Checklist

- [ ] One-page decisions document and 3 ADRs written.
- [ ] Dashboard, portal and API start locally.
- [ ] Both frontends call the health endpoint.
- [ ] Primitive components exist and are used by both apps.
- [ ] Strict TypeScript, lint and format configured; secrets not committed.
- [ ] Postman collection and debug configuration exist.

---

## Phase 1 – Authentication and organization onboarding (3–4 days)

**Goal:** A person can sign up, sign in and create a workspace. The API trusts only a verified token.

### Features

- Email/password sign-up and sign-in, Google OAuth, forgot/reset password, sign-out, session restore.
- Profile sync into `app_users` (idempotent) and `GET /me`.
- Create an organization (choose type `BUYER` or `SUPPLIER`); creator becomes Org Admin.
- Select active organization when a user belongs to several.

### Roles & UI

- Visitor: landing, sign-up, sign-in.
- Signed-in user with no workspace: onboarding wizard.
- Existing member: organization selector and workspace home.
- Platform Admin is a database flag set by the platform, not by sign-up.

### Frontend tasks

**Portal:** sign-up, sign-in, forgot/reset, OAuth callback pages using the supported Supabase Next.js server/client approach; cookie sessions for server-rendered pages; no server-only keys in browser bundles; onboarding flow.

**Dashboard:** sign-in entry, session restore with a clear loading state, expired-session handling, redirect to onboarding when there is no active organization.

**Forms:** validate required fields, email format and workspace name in the UI and again on the API. Keep the auth session in the Supabase client, not in Redux.

### Backend tasks

- Bearer-token middleware that verifies the Supabase JWT with the official SDK or signing keys: signature, expiry, issuer and audience.
- `GET /me` and `PATCH /me` with idempotent profile sync (a retried callback must not create a second row).
- `POST /organizations` (organization + admin membership in one transaction), `GET /organizations`, `GET /organizations/:id` with membership authorization.

### Database (MySQL)

`app_users`, `organizations`, `memberships`. No password or hash anywhere in your databases.

### Tests

Supertest: missing, invalid and expired token; duplicate profile sync; non-member reading an organization. React Testing Library: login form validation and error states.

### Topics to practise

Authentication vs authorization · OAuth/PKCE concept · access vs refresh token · JWT header, payload, signature, claims, expiry · "decoding is not verifying" · password hashing concepts and why a managed identity provider means no second password store · server-side vs client-side route protection · idempotent upsert.

### Practice challenges

| Type | Challenge |
|---|---|
| Machine-coding (45 min) | Sign-up/sign-in form with validation, loading and error states, plus a protected route |
| Machine-coding (30 min) | Express `requireAuth` middleware that verifies a token and attaches the user |
| Debug drill | Protected content flashes before the session check finishes: fix it |
| Debug drill | The auth callback runs twice and creates two profiles: fix it |
| Scenario | What does a JWT signature prove, and what does it not prove? Why can frontend route guards not protect an API? |

### Checklist

- [ ] Email/password, Google OAuth and password reset work.
- [ ] Session survives reload; sign-out and expired session handled.
- [ ] Express verifies signature and claims; `/me` returns the profile.
- [ ] Profile sync is idempotent.
- [ ] A user can create and select an organization.
- [ ] No password or hash stored in MySQL or MongoDB.

---

## Phase 2 – Multi-tenancy, roles and members (4 days)

**Goal:** Every organization sees only its own data, and each role can do only what it should. This is the most important production-readiness phase and every later phase reuses it.

### Features

- Resolve and validate the active organization on every request.
- Role-based and permission-based access using the permission map (section 2.3).
- Members table with server-side search, sort and pagination.
- Invite by email with a role; accept with an expiring, single-use token; change role; remove member.
- Audit log for sensitive changes (invites, role changes, removals, ownership).
- Permission-aware navigation and actions; access-denied page.
- Platform Admin screen: list organizations, suspend/reactivate (a suspended organization is blocked by the API).

### Roles & UI

Admin manages members and invitations. All other roles see only the navigation and actions their permissions allow. Platform Admin sees a single organizations screen and no business data.

### Frontend tasks

- **Reusable `DataTable`** with server-side pagination, sorting, debounced search, loading, empty and error states. Reuse it in every later phase.
- Members page, invite dialog (email + role), pending invitations list, invitation-accept page with expired / invalid / already-used states.
- `usePermission` hook and `<Can>` component; permission-aware sidebar; organization switcher; 403 page.
- TanStack Query for lists and mutations with targeted invalidation; local state for dialogs and form fields.
- Platform Admin organizations page (Dashboard).

### Backend tasks

- `requireAuth`, `requireOrganizationMembership` and `requirePermission(permission)` middleware. Membership is re-checked on every request so a removed member loses access immediately.
- Role → permissions map in `packages/contracts`, used by API and UI.
- `GET /organizations/:id/members`, `GET /organizations/:id/invitations`, `POST /organizations/:id/invitations`, `POST /invitations/:token/accept`, `PATCH .../members/:memberId/role`, `DELETE .../members/:memberId`.
- Invitation token: random, stored hashed, expiry checked, accepted once, matched to the intended email.
- Block removing or demoting the last admin.
- Audit helper that writes `audit_logs`.
- Platform endpoints: `GET /platform/organizations`, `PATCH /platform/organizations/:id/status`.
- Pagination query parser with a sort allowlist.

### Database (MySQL)

Add `invitations` and `audit_logs`; extend `memberships` status. Unique `(organization_id, user_id)` stays.

### Tests

- **Tenant-isolation harness:** two organizations × every role. Build it now and reuse it in every later phase.
- Permission middleware unit tests; invitation replay and wrong-email tests; last-admin protection; removed-member access.
- React Testing Library: permission-aware navigation.

### Topics to practise

Multi-tenant design · RBAC vs permission-based authorization (and how you would store it in the database) · tenant isolation and object-level authorization (IDOR/BOLA) · least privilege · token hashing and replay prevention · audit logging · debounce and stale-request handling · server-side pagination and safe sorting · query keys and invalidation · double-click and retry idempotency · soft delete vs hard delete.

### Practice challenges

| Type | Challenge |
|---|---|
| Machine-coding (60 min) | Reusable data table with server-side pagination, sort and debounced search |
| Machine-coding (45 min) | Permission-aware navigation and a `<Can>` component |
| Machine-coding (30 min) | `requireOrganizationMembership` and `requirePermission` middleware |
| Debug drill | A user changes `/orders/123` to `/orders/124` from another tenant and sees data: find the missing tenant filter |
| Debug drill | An old search response overwrites the newest results: fix with cancellation or request-ID checks |
| Debug drill | A removed member keeps working because the app trusts a cached role: fix it |
| Scenario | How would you test tenant isolation systematically? How would you add a new role without redeploying? |

### Checklist

- [ ] Members table, invitations and role changes work end to end.
- [ ] Invitations expire, are single-use and are stored hashed.
- [ ] Active organization validated on the server for every request.
- [ ] Every sensitive action checks a permission.
- [ ] Removed members lose access on the next request.
- [ ] Last-admin protection works; audit logs are written.
- [ ] Platform Admin can suspend an organization and the API blocks it.
- [ ] Cross-tenant negative tests pass.

---

## Phase 3 – Product catalog and search (3–4 days)

**Goal:** Suppliers publish products and everyone can find them quickly. This is your main MongoDB/Mongoose and Next.js server-rendering phase.

### Features

- Supplier product create, edit and archive; SKU, unit, unit price, currency, status.
- Category-specific flexible specifications.
- Public catalog list and product detail pages (server rendered with metadata).
- Search, category filter, sort and pagination.
- Public vs owner-only fields.

### Roles & UI

- Supplier / Org Admin (supplier org): manage own products in the Portal.
- Buyer: browse and view product details.
- Everyone else: read-only access where needed (inventory screens pick a SKU from the catalog).

### Frontend tasks

**Portal – public:** catalog list page (Server Component for first render; search and filters as Client Components), product detail page with `generateMetadata`, lazy-loaded images, supplier info without private data.

**Portal – supplier:** "My products" table (reuse `DataTable`), create/edit form with category-dependent specification fields, archive confirmation, status badge.

**State and performance:** TanStack Query for lists and mutations, debounced search with cancellation of stale requests, pagination instead of loading the whole catalog. Redux is not needed here; local state is enough.

### Backend tasks

- Product Mongoose model with validation; routes, controller, service and repository.
- `GET /products`, `GET /products/:id`, `POST /products`, `PATCH /products/:id`, `DELETE /products/:id` (archive).
- Ownership check: only the seller organization can write.
- Safe sort allowlist and **stable pagination** (sort plus `_id` tiebreaker).
- Return public fields to anonymous/buyer callers and extra fields to the owner.
- Archived products stay readable from old RFQs and orders.

### Database (MongoDB)

`products` collection. Unique index on `(sellerOrganizationId, sku)`, a text index for search, and indexes for status/category/date. Decide embedded vs referenced category data from real needs.

### Tests

Mongoose validation and unique-SKU tests; product ownership tests (reuse the tenant harness); RTL test for the dynamic specification form; Playwright is added later.

### Topics to practise

Document modelling and embedded vs referenced data · Mongoose schemas, validation, middleware and indexes · query design · offset vs cursor pagination · search debounce and cancellation · Next.js Server/Client boundaries and metadata · TanStack Query caching · lazy loading · archived-record handling.

### Practice challenges

| Type | Challenge |
|---|---|
| Machine-coding (90 min) | Product catalog with search, category filter, sort and server-side pagination |
| Machine-coding (45 min) | Dynamic form whose fields change by product category |
| Machine-coding (45 min) | Backend: paginated list API with a safe sort allowlist and tenant scoping |
| Debug drill | Search results flicker or show stale data: find and fix the race |
| Debug drill | A product list query is slow: use `explain` and add the right index |
| Scenario | A supplier changes a price after an RFQ was sent: how do you preserve the quoted price? How would you paginate a million products? |

### Checklist

- [ ] Product CRUD works with MongoDB/Mongoose.
- [ ] SKU is unique per seller organization.
- [ ] Specifications vary by category.
- [ ] Ownership enforced on the server; public vs private fields separated.
- [ ] Search, filter, sort and pagination work on the server.
- [ ] Next.js detail page metadata is correct.
- [ ] Old records will use snapshots, not live prices.

---

## Phase 4 – RFQs and offers (4–5 days)

**Goal:** Build the core buyer/supplier workflow. This phase is where Redux Toolkit, TanStack Query and state machines come together.

### Features

- Buyer creates an RFQ with multiple line items, invites suppliers, saves a draft and submits.
- Supplier sees only RFQs assigned to their organization.
- Supplier submits, revises and withdraws an offer (revisions kept in an embedded array).
- Buyer compares offers, accepts one or rejects offers.
- Status timeline and audit events.
- **Accept** moves the offer to `ACCEPTANCE_REQUESTED`; Phase 5 completes the order conversion.

### Roles & UI

- Buyer: RFQ list (role-scoped), wizard, drafts, offer comparison, decision history.
- Supplier: assigned RFQ inbox with status tabs, RFQ detail, offer form with revision history.
- Org Admin: can act as either side within their organization type.
- `GET /rfqs` returns role-scoped results, so no separate supplier route is needed.

### Frontend tasks

**Redux fundamentals first (1–2 hours):** build a small classic Redux reducer/store exercise (for example a cart) to understand store, actions, reducers and selectors. Do not create a second legacy Redux setup in the app.

**Buyer (Portal):** multi-step RFQ wizard (requirements → items → suppliers → delivery → review), add/remove items with quantity validation and a live total, draft saving and resuming, RFQ detail with timeline, offer comparison table (sort by price, lead time, validity; select), accept/reject confirmation dialog.

**Supplier (Portal):** assigned RFQ inbox, RFQ detail with buyer-visible information only, offer form, revision history, expiry display.

**State:** Redux Toolkit holds the unsaved wizard draft and comparison selection. TanStack Query holds persisted RFQs and offers. Implement one **optimistic offer revision with rollback**.

### Backend tasks

- RFQ and offer Mongoose models; endpoints for RFQ create/update/submit/list/detail, offer create/revise/withdraw/list-for-RFQ, and accept/reject.
- Supplier can read and respond only to RFQs that invite their organization, and never sees other suppliers' offers.
- Validate quantities, prices (integer minor units), currency, lead time and validity date.
- Enforce transitions with atomic conditional updates (for example update only where status is `OPEN`) so two simultaneous accept requests produce one winner.
- Write audit events for submit, revise and decision actions.

### Database (MongoDB)

`rfqs` and `offers` with the indexes in section 4.2.

### Tests

State-transition unit tests; supplier-privacy and cross-tenant tests; concurrent-accept test; RTL test for the wizard and the live total; Redux slice and selector tests.

### Topics to practise

React multi-step forms · Redux store, slices, reducers, actions · RTK selectors and derived state · TanStack Query mutations, query keys, invalidation, optimistic updates · embedded line items and revision history · state machines · data exposure control · money in minor units.

### Practice challenges

| Type | Challenge |
|---|---|
| Machine-coding (90 min) | Multi-step RFQ builder with add/remove items, live total and draft save |
| Machine-coding (45 min) | Offer comparison table with sorting and row selection |
| Machine-coding (60 min) | Optimistic update with rollback on API failure |
| Debug drill | A supplier can see another supplier's price through an API response: find the leak |
| Debug drill | Two users accept different offers at the same time and both succeed: fix with an atomic transition |
| Scenario | Why are Redux Toolkit and TanStack Query not interchangeable? When would you not use Redux at all? |

### Checklist

- [ ] Buyer can create, save, resume and submit an RFQ.
- [ ] Suppliers see only assigned RFQs and only their own offers.
- [ ] Offers can be submitted, revised and withdrawn.
- [ ] Buyer can compare, accept and reject.
- [ ] Transitions are validated and race-safe on the backend.
- [ ] Redux Toolkit owns only client workflow state; TanStack Query owns server data.
- [ ] Audit/history is visible.

---

## Phase 5 – Orders and inventory (4–5 days)

**Goal:** Convert an accepted offer into a durable order and reserve stock without overselling. This is your main MySQL, Prisma, transaction and cross-database phase.

### Features

- Accepting an offer creates an order (snapshots, order number) and reserves stock in one MySQL transaction.
- Inventory per supplier organization: on-hand, reserved, available.
- Stock adjustments and append-only stock movements.
- Order list/detail with status timeline and pagination.
- Fulfilment: `CONFIRMED → PICKING → DISPATCHED → DELIVERED`.
- Cancellation releases stock exactly once.
- Outbox job finishes the MongoDB side (offer `ACCEPTED`, RFQ `AWARDED`) and queues notifications.
- Insufficient stock handled as a compensating action: offer returns to `SUBMITTED` and the buyer sees a clear error.

### Roles & UI

- Buyer: order list/detail and status timeline (Portal).
- Supplier: orders from their offers, fulfilment progress (Portal).
- Warehouse Operator and Org Admin: inventory table, adjustments, order queue, pick/dispatch actions (Dashboard).
- Finance: read-only orders and an "Issue invoice" entry point.

### Frontend tasks

- **Dashboard:** inventory table with adjust dialog (reuse `DataTable`), stock-movement table, order queue with fulfilment actions and confirmation dialogs.
- **Portal:** order list/detail with timeline; accept-offer confirmation showing the "not enough stock" conflict.
- TanStack Query invalidation after every mutation; show stale-availability conflicts clearly.

### Backend tasks

- Prisma schema and migrations for orders, order items, inventory items, stock movements and outbox events.
- `createOrderFromOffer` service: copies offer and product data into immutable snapshots; unique `source_offer_id` makes duplicate accepts safe.
- Reserve stock with an atomic conditional update (for example update where `on_hand - reserved >= quantity` and check the affected-row count) or row locking. Available stock can never go below zero.
- Cancellation and fulfilment use conditional status updates so a retry cannot release or advance twice. Every change appends a stock movement.
- Endpoints: `GET /orders`, `GET /orders/:id`, `POST /orders/:id/cancel`, `POST /orders/:id/fulfilment-events`, `GET /inventory`, `POST /inventory/adjustments`, `GET /inventory/movements`.
- Outbox processor: a small job that claims pending events, retries with backoff and records attempts. Never call MongoDB or the network inside the MySQL transaction.
- Failure handling: technical failure → outbox retry; business failure (not enough stock) → compensating update on the offer.

### Database

**MySQL:** `orders`, `order_items`, `inventory_items`, `stock_movements`, `outbox_events` with the uniqueness and non-negative constraints in section 4.1.  
**MongoDB:** idempotent offer/RFQ state updates; store the MySQL order ID as a plain string.

### Tests

Concurrent reservation (two buyers, last units); duplicate accept; cancel twice restores stock once; invalid status transition; outbox retry after a simulated MongoDB failure; tenant isolation on orders.

### Topics to practise

Relational schema design · joins, indexes and constraints · Prisma migrations, relations and transactions · atomic updates and concurrency control · isolation levels and deadlock awareness · idempotency · inventory equation (on-hand, reserved, available) · state machines · outbox pattern and compensating actions · immutable snapshots.

### Practice challenges

| Type | Challenge |
|---|---|
| Machine-coding (60 min) | Backend: reserve-stock endpoint that cannot oversell |
| Machine-coding (60 min) | Order form with multiple line items and calculated totals |
| Machine-coding (45 min) | Backend: idempotent "create order from offer" |
| Debug drill | A double-click or network retry creates two orders: find and fix |
| Debug drill | Stock goes negative under load: reproduce with `Promise.all` and fix |
| Debug drill | A cancellation retry restores stock twice: fix with a conditional transition |
| Scenario | Offer acceptance succeeded in MongoDB but order creation failed. What is the recovery? How does a transaction differ from an outbox or saga? |

### Checklist

- [ ] Prisma schema and migrations are version-controlled.
- [ ] Order creation snapshots offer and product data.
- [ ] Duplicate order conversion is impossible.
- [ ] Reservation is atomic; concurrent tests pass.
- [ ] Cancellation releases stock exactly once.
- [ ] Every stock change appends a movement.
- [ ] Fulfilment transitions are validated.
- [ ] MongoDB/MySQL workflow has retry and compensation logic.

---

## Phase 6 – Invoices, payments and webhooks (3–4 days)

**Goal:** Create reliable financial records and process payment events safely.

### Features

- Issue one invoice per order (immutable snapshot, one flat tax rate, due date).
- Partial and full payments, outstanding balance, payment history.
- Mock payment provider script that sends signed webhook events (HMAC with timestamp).
- Webhook endpoint with signature verification, event persisted before processing, idempotent processing.
- Failed/unprocessed events list with a Retry button.
- "Overdue" derived from the due date.
- Buyer pays through a simulated provider; the invoice changes only when the webhook arrives, never from a browser redirect.

### Roles & UI

- Finance Officer / Org Admin: invoice list and detail, issue invoice, payment history, outstanding balance, failed events (Dashboard).
- Buyer: invoice detail and a Pay button (Portal).
- Supplier: read-only invoice status.
- Warehouse: no access.

### Frontend tasks

- Invoice list with filters and status badges (pending, partially paid, paid, overdue).
- Invoice detail with line items, totals, payment timeline and outstanding balance; issue-invoice form with review step.
- Failed-events screen with Retry.
- Buyer invoice page with Pay button and a pending state while waiting for the webhook.
- Print stylesheet for the invoice **(Stretch)**.
- TanStack Query for all data; invalidate invoice, payment and dashboard queries after payment changes.

### Backend tasks

- Create invoice from an order's immutable snapshot; compute totals with integer arithmetic and a stated rounding rule; never silently edit an issued invoice (use `VOID` and reissue).
- `POST /orders/:id/invoices`, `GET /invoices`, `GET /invoices/:id`, `POST /invoices/:id/payments`.
- `POST /webhooks/payments/:provider`: **raw body** signature check, timestamp tolerance, unique `(provider, event_id)`, store first and process after.
- Process in a MySQL transaction; do not move an invoice backwards on out-of-order events; ignore duplicates safely.
- `GET /finance/webhook-events` and `POST /finance/webhook-events/:id/retry`.
- Safe logging: never log secrets or unnecessary personal data.

### Database (MySQL)

`invoices`, `payments`, `webhook_events`, plus audit entries. Unique invoice number, unique provider event ID, unique provider payment reference.

### Tests

Invalid signature; same event sent three times (one payment); out-of-order events; crash after receipt then retry; money rounding unit tests; buyer cannot read another tenant's invoice.

### Topics to practise

Financial modelling and rounding · invoice and payment state machines · HMAC signature verification and raw body handling · idempotency and event deduplication · retry with backoff and review queue · out-of-order events · transaction boundaries · reconciliation · auditability.

### Practice challenges

| Type | Challenge |
|---|---|
| Machine-coding (60 min) | Backend: webhook handler that rejects a bad signature and is idempotent |
| Machine-coding (45 min) | Invoice detail page with line items, tax and totals |
| Machine-coding (30 min) | Pure function to compute totals with integer money and tests |
| Debug drill | Signature check always fails because the body was parsed before verification: fix it |
| Debug drill | "Paid" arrives before "pending" and the invoice goes backwards: fix it |
| Scenario | The provider confirms payment but your app crashed before updating the invoice. How do you recover? Why can payment status not be trusted from a frontend redirect? |

### Checklist

- [ ] Invoice generated from an order with immutable snapshots.
- [ ] Money uses integer arithmetic with a documented rounding rule.
- [ ] Partial and full payments work.
- [ ] Signature verified; event stored before processing.
- [ ] Duplicate and out-of-order events handled.
- [ ] Failed events can be retried.
- [ ] Sensitive data excluded from logs.

---

## Phase 7 – Real-time chat and notifications (3 days)

**Goal:** Let the right users talk and receive updates in real time without leaking anything across tenants.

### Features

- One conversation per RFQ and supplier, created automatically when the supplier is invited or first offers.
- Send and receive messages, history with pagination, typing indicator, unread count.
- Reconnection with message de-duplication.
- Persisted notifications: RFQ invitation, offer received, offer accepted, order status change, payment received.
- Notification center with read/unread; users catch up after being offline.

### Roles & UI

Buyer and Supplier chat on their own RFQs. Org Admin, Warehouse and Finance receive only notifications relevant to them. Platform Admin gets no private messages.

### Frontend tasks

- Conversation list and chat window; message composer with sending / sent / failed states and retry.
- Paginated history with "load older"; typing indicator; unread badge; reconnecting banner.
- Socket hook with proper cleanup, token renewal on reconnect, stable `clientMessageId` for de-duplication.
- Notification bell and center in both apps.
- No GSAP here; keep it simple.

### Backend tasks

- Attach Socket.IO to the Express HTTP server.
- Verify the token during the socket handshake; join rooms only after authorization; server-generated room names (`conversation:{id}`, `user:{id}`).
- Persist the message before acknowledging; unique `(conversation, sender, clientMessageId)` prevents duplicates.
- Validate payloads and rate-limit events per user.
- `GET /conversations`, `GET /conversations/:id/messages`, `POST /conversations/:id/messages`, `GET /notifications`, `PATCH /notifications/:id/read`.
- Outbox processor creates notification documents and emits to `user:{id}` rooms.

### Database

**MongoDB:** `conversations`, `messages`, `notifications`.  
**MySQL:** `outbox_events` already exists from Phase 5.

### Tests

Socket authentication; room-tampering attempt; duplicate message after reconnect; offline user sees notifications on return; REST + socket tenant isolation.

### Topics to practise

WebSocket vs HTTP · Socket.IO events, rooms and acknowledgements · socket authentication and authorization · message persistence and de-duplication · reconnection and missed-event recovery · outbox/event-driven notifications · rate limiting · real-time UI state.

### Practice challenges

| Type | Challenge |
|---|---|
| Machine-coding (75 min) | Chat UI with history, optimistic send, retry and typing indicator |
| Machine-coding (45 min) | Socket server that authenticates and joins rooms only after authorization |
| Debug drill | A user edits a room ID and reads another conversation: fix it |
| Debug drill | Listeners pile up and messages render twice after navigation: fix the cleanup |
| Scenario | Why must a WebSocket event not be the only record of an order change? How would you scale Socket.IO to several servers? (Redis adapter, conceptual) |

### Checklist

- [ ] Chat and notification UI work.
- [ ] Sockets are authenticated; rooms authorized server-side.
- [ ] Messages persisted before acknowledgement; duplicates prevented.
- [ ] History and notifications are recoverable after reconnect.
- [ ] Tenant isolation tests cover sockets and REST.

---

## Phase 8 – Dashboard, hardening and polish (4 days)

**Goal:** Give each role a useful dashboard, then prove the system is correct, secure, fast and accessible.

### Part A – Dashboard

- One dashboard component with a role-based widget list.
- Widgets: KPI cards, status breakdown, date-range filter, recent activity, low-stock list, outstanding invoices, RFQ response rate.
- Drill-down links that keep filters.
- Two backend endpoints: `GET /analytics/summary` (MySQL aggregates) and `GET /analytics/rfq-stats` (MongoDB aggregation), always tenant- and permission-scoped.
- Independent loading, empty and error state per widget (partial failure).
- Cache only after measuring; define freshness rules.

### Part B – Hardening

**Testing**
- Playwright: (1) buyer sign-in → RFQ → accept offer → order, (2) warehouse reserves and dispatches, (3) finance issues invoice and webhook marks it paid.
- Review that unit, component, API and integration tests from earlier phases pass in one command.

**Security**
- Walk the OWASP API Top 10 against your API, especially object-level authorization and broken authentication.
- Rate limits on auth, webhook and chat endpoints; secure headers; strict input validation; safe error messages; dependency audit; secrets and CORS review.

**Performance (measure first)**
- React Profiler, bundle analysis, lazy loading and code splitting; `memo`/`useMemo` only where measured.
- SQL `EXPLAIN` and MongoDB `explain`; fix one N+1 pattern; fix one missing index.

**Accessibility and animation**
- Keyboard focus, focus return in dialogs, labels, responsive tables on mobile, consistent loading/empty/error states.
- GSAP: landing hero and onboarding step transition only, with cleanup on unmount and reduced-motion support.

**Logging**
- Request IDs in logs; redact tokens and sensitive data.

### Tests

Run the full suite. Add missing concurrency, idempotency and tenant-isolation tests across modules.

### Topics to practise

SQL `COUNT/SUM/GROUP BY` and joins · MongoDB aggregation pipeline · N+1 problem · query plans and indexes · TanStack Query caching · memoization when justified · derived state · unit vs integration vs end-to-end testing · RTL user-centred testing · Playwright · OWASP API risks · rate limiting and secure headers · accessibility and semantic HTML · GSAP timeline cleanup.

### Practice challenges

| Type | Challenge |
|---|---|
| Machine-coding (60 min) | Dashboard with reusable KPI cards, date filter and independent widget states |
| Machine-coding (60 min) | Accessible modal with Escape handling and focus return |
| Machine-coding (45 min) | Write a test proving Organization A cannot read Organization B's order |
| Debug drill | Invoice totals are stale after a payment: fix the cache invalidation |
| Debug drill | An endpoint runs one query per row (N+1): detect and fix |
| Debug drill | A GSAP animation keeps running after unmount: fix the cleanup |
| Scenario | Live aggregate vs precomputed summary for millions of orders: when do you choose each? Explain which measurement drove each optimization |

### Checklist

- [ ] Every role sees a relevant dashboard; KPIs are computed by the backend.
- [ ] Widgets handle loading, empty and partial failure.
- [ ] 3 Playwright journeys pass.
- [ ] Cross-tenant, concurrency and webhook-idempotency tests pass.
- [ ] OWASP API checklist reviewed; rate limits and secure headers in place.
- [ ] Performance changes backed by measurements.
- [ ] Keyboard and mobile checks pass; GSAP respects reduced motion.
- [ ] Logs carry request IDs and contain no secrets.

---

## Phase 9 – Deployment and interview packaging (2–3 days)

**Goal:** Prove the complete system works outside your laptop and package it so you can present it.

### Deliverables

- Portal on Vercel; dashboard on Vercel or static hosting; API on Render.
- Hosted MySQL and MongoDB with least-privilege credentials.
- Supabase production redirect and OAuth callback URLs.
- Production environment variables (only public values in browsers).
- CORS limited to real frontend origins; HTTPS and trusted-proxy settings.
- Prisma migrations applied deliberately; Mongoose indexes created and verified.
- Health and readiness checks, safe logs.
- Socket.IO and webhook endpoint verified over HTTPS.
- Outbox processor runs on exactly one instance.
- Backup, restore and rollback notes.
- README that runs from a clean clone, architecture diagram, seed data (non-sensitive), exported Postman collection and a 5-minute demo script.

### Roles & UI

Behaviour must match local behaviour for every role. Platform Admin uses documented health checks, not an infrastructure panel.

### Topics to practise

Build-time vs runtime variables · public vs server-only secrets · CORS and HTTPS · OAuth redirect configuration · connection strings and network allowlists · migration deployment and rollback · logs and troubleshooting · backup and restore · configuration drift.

### Practice challenges

| Type | Challenge |
|---|---|
| Debug drill | The app works locally but returns 500 in production: find the missing variable using logs |
| Debug drill | Fix an OAuth redirect mismatch |
| Debug drill | CORS blocks your dashboard but accidentally allows an untrusted origin: fix it safely |
| Scenario | How do you roll back a faulty frontend deploy and a faulty database migration? How do you run the outbox job without duplicates? |

### Checklist

- [ ] All three applications are deployed and working.
- [ ] Both databases connected securely; migrations and indexes applied.
- [ ] Auth, OAuth, Socket.IO and webhook work in production.
- [ ] CORS, HTTPS and environment variables verified.
- [ ] Health checks and safe logs available.
- [ ] README, diagram, demo script and rollback notes done.

---

# 7. JavaScript and DSA practice (mapped to phases)

Solve each task as a small pure function first, with tests, then plug it into the feature. For each: write input/output examples, handle empty and boundary cases, state time and space complexity.

| Phase | Practice task | Concepts |
|---|---|---|
| 0 | Retry helper with backoff | Promises, async/await, error propagation |
| 0 | Debounce a function | Closures, timer cleanup |
| 2 | Paginate a local dataset (reusable table utility) | Indexing, boundary conditions |
| 2 | Compare two objects for changes (audit diff) | Recursion, object traversal |
| 3 | Search by SKU/name | String normalization, linear search, indexing awareness |
| 3 | Remove duplicate SKUs | `Set`, `Map` |
| 3 | Flatten nested categories | Recursion, arrays |
| 4 | Calculate quotation line totals | `reduce`, numeric precision, integer money |
| 4 | Sort supplier offers by price or lead time | Comparator functions, stable sort |
| 5 | Calculate inventory availability | Data modelling and invariants |
| 5 | Merge delivery time windows | Sorting, interval logic |
| 6 | Calculate invoice totals with tax and rounding | Integer arithmetic, rounding rules |
| 7 | Deduplicate messages/events | `Map`/`Set`, unique identifiers |
| 8 | Group orders by status | `Map`, `reduce`, transformation |
| 8 | Limit concurrent work | Queue, Promise coordination |

---

# 8. API inventory (about 50 endpoints)

Keep naming consistent and document each endpoint in Postman and the README. All endpoints are under `/api/v1`.

| Module | Endpoints |
|---|---|
| Auth / organization (5) | `GET /me`, `PATCH /me`, `POST /organizations`, `GET /organizations`, `GET /organizations/:id` |
| Members (7) | `GET /organizations/:id/members`, `GET /organizations/:id/invitations`, `POST /organizations/:id/invitations`, `DELETE /organizations/:id/invitations/:invitationId` (Stretch), `POST /invitations/:token/accept`, `PATCH /organizations/:id/members/:memberId/role`, `DELETE /organizations/:id/members/:memberId` |
| Platform (2) | `GET /platform/organizations`, `PATCH /platform/organizations/:id/status` |
| Products (5) | `GET /products`, `POST /products`, `GET /products/:id`, `PATCH /products/:id`, `DELETE /products/:id` (archive) |
| RFQs and offers (11) | `GET /rfqs`, `POST /rfqs`, `GET /rfqs/:id`, `PATCH /rfqs/:id`, `POST /rfqs/:id/submit`, `GET /rfqs/:id/offers`, `POST /rfqs/:id/offers`, `PATCH /offers/:id`, `POST /offers/:id/withdraw`, `POST /offers/:id/accept`, `POST /offers/:id/reject` |
| Orders and inventory (7) | `GET /orders`, `GET /orders/:id`, `POST /orders/:id/cancel`, `POST /orders/:id/fulfilment-events`, `GET /inventory`, `POST /inventory/adjustments`, `GET /inventory/movements` |
| Invoices and payments (7) | `POST /orders/:id/invoices`, `GET /invoices`, `GET /invoices/:id`, `POST /invoices/:id/payments`, `POST /webhooks/payments/:provider`, `GET /finance/webhook-events`, `POST /finance/webhook-events/:id/retry` |
| Chat and notifications (5) | `GET /conversations`, `GET /conversations/:id/messages`, `POST /conversations/:id/messages`, `GET /notifications`, `PATCH /notifications/:id/read` |
| Analytics (2) | `GET /analytics/summary`, `GET /analytics/rfq-stats` |
| Socket.IO events | connect/authenticate, join conversation, `message:send` + acknowledgement, typing, notification push |

Order creation from an accepted offer is an internal service, not a public endpoint.

---

# 9. Quality checklist for every feature

Use this in every phase, not only at the end.

**Frontend**
- [ ] Loading, empty, error (with safe retry) and forbidden states.
- [ ] Field-level validation errors; buttons disabled while a request is pending.
- [ ] Destructive actions ask for confirmation.
- [ ] UI reflects permissions, but the API is authoritative.
- [ ] Server data in TanStack Query; Redux Toolkit only for justified client workflows.
- [ ] Keyboard-accessible and responsive; no internal error details shown.

**Backend**
- [ ] Route → controller → service → repository separation.
- [ ] Params, query and body validated.
- [ ] Authentication, organization membership, permission and object ownership checked.
- [ ] Every query tenant-scoped.
- [ ] Business rules enforced on the server; status transitions validated.
- [ ] Retried operations have an idempotency strategy.
- [ ] Consistent error status and code; central error middleware.
- [ ] No sensitive data in logs or responses; important actions audited.

**Database**
- [ ] Source of truth is clear; required uniqueness constraints exist.
- [ ] Transactions for related relational writes; recovery for cross-database workflows.
- [ ] Indexes match real queries; money, dates and statuses follow the rules in section 4.3.
- [ ] Historical snapshots preserved.

---

# 10. Interview Lab

Do these after the matching phase, not during it. Use a blank folder and a timer.

## 10.1 Timed machine-coding set

| # | Problem | Time | After phase | What interviewers check |
|---|---|---|---|---|
| 1 | Sign-in form with validation, loading/error states and a protected route | 45 min | 1 | Controlled inputs, state handling, guards |
| 2 | Reusable data table with server pagination, sort and debounced search | 60 min | 2 | Component design, stale-request handling |
| 3 | Permission-aware navigation and `<Can>` component | 45 min | 2 | Context, composition, security understanding |
| 4 | Product catalog with filters, search and pagination | 90 min | 3 | Query state, debounce, edge cases |
| 5 | Multi-step RFQ form with live total and draft save | 90 min | 4 | State design, validation, Redux Toolkit |
| 6 | Offer comparison table with sort and select | 45 min | 4 | Derived state, comparators |
| 7 | Backend: paginated list API with safe sort and tenant scope | 45 min | 3 | Validation, security, pagination |
| 8 | Backend: reserve stock without overselling | 60 min | 5 | Transactions, atomic updates, concurrency |
| 9 | Backend: idempotent webhook handler with signature check | 60 min | 6 | Raw body, HMAC, idempotency |
| 10 | Chat UI with optimistic send, retry and dedupe | 75 min | 7 | Async state, cleanup, UX under failure |
| 11 | Dashboard with independent widget loading/error states | 60 min | 8 | Parallel fetching, partial failure |
| 12 | Express `requireAuth` + `requirePermission` middleware | 30 min | 2 | Middleware order, 401 vs 403 |

**How to score yourself:** working happy path (50%), validation and error states (20%), clean structure and naming (15%), tests or test plan (10%), explaining trade-offs aloud (5%).

## 10.2 Debugging drills

Plant each bug in a copy of your project (or ask a friend to), then find it using evidence: logs, network tab, breakpoints, query plans.

| # | Symptom | Likely area |
|---|---|---|
| 1 | Old search results replace the newest ones | Request race, cancellation |
| 2 | Protected page flashes before redirect | Session-loading state |
| 3 | Browser shows a CORS error | Origins, preflight, credentials |
| 4 | A user can open another tenant's record by changing the ID | Missing tenant filter (IDOR/BOLA) |
| 5 | Token "works" even when it is tampered with | Decoding instead of verifying |
| 6 | Two orders created after a double-click | Missing idempotency key/unique constraint |
| 7 | Stock goes negative under concurrent requests | Non-atomic read-then-write |
| 8 | Webhook signature always fails | Body parsed before verification |
| 9 | Invoice moves from paid back to pending | Out-of-order event handling |
| 10 | Chat messages appear twice after reconnect | Missing `clientMessageId` de-duplication |
| 11 | Page slows down as the list grows | Missing pagination, N+1, missing index |
| 12 | Numbers show `0.30000000000000004` | Floating-point money |
| 13 | Dashboard shows old totals after a mutation | Query invalidation |
| 14 | Works locally, 500 in production | Environment variables, build vs runtime |
| 15 | Memory or listener leak after navigation | Missing cleanup (socket, timer, GSAP) |

## 10.3 Real-world scenario questions

Practise answering each in two minutes: requirement → approach → trade-off → failure case.

| Question | A good answer mentions |
|---|---|
| Thousands of buyers try to reserve the last 10 units. | Atomic conditional update, row locking, retries, 409 response, idempotency |
| MongoDB succeeds but MySQL fails during order creation. | Explicit states, idempotency key, outbox retry, compensating action |
| The orders table grows to 100× its size. | Indexes, pagination, query plans, archiving, read replicas, summary tables |
| A user is removed while logged in. | Server-side membership check on every request, short token lifetime, socket disconnect |
| The payment provider replays an old webhook. | Timestamp tolerance, event ID uniqueness, signature, idempotent handler |
| How do you add a new role next month? | Permission map or database-driven permissions, migration, UI from shared contracts |
| Should this become microservices? | Start modular, split when team/scale needs it, data ownership boundaries |
| A customer asks to delete their data but invoices must be kept. | Anonymization vs retention, legal basis, separating identity from financial records |
| How do you ship a risky migration with zero downtime? | Expand/contract migrations, feature flags, backward-compatible code, rollback plan |
| Socket.IO needs to run on 3 servers. | Sticky sessions or Redis adapter, shared state, authentication on every node |

## 10.4 Explanation template (use after each phase)

1. **Requirement:** what business problem did this solve?
2. **Design:** frontend, backend and database approach.
3. **Alternatives:** what else did you consider?
4. **Trade-off:** why this choice?
5. **Failure cases:** invalid, duplicate, unauthorized, stale or concurrent requests.
6. **Testing:** how did you prove it works?
7. **Performance:** what is slow at 10× or 100× data?
8. **Security:** what could a malicious user try?
9. **Debugging:** one real bug, the evidence and the fix.
10. **Improvement:** what would you change with more users or time?

## 10.5 Difficulty levels

| Level | What to demonstrate |
|---|---|
| Beginner | Happy path works; you can explain the concept. |
| Intermediate | Validation, reusable components, pagination, error handling, tests. |
| Advanced | Concurrency, retries, authorization edge cases, partial failure, performance, trade-offs. |

Advanced does not mean a complicated library. It usually means reliability, correctness and good decisions.

---

# 11. Final acceptance checklist

**Product and roles**
- [ ] Buyer can discover products, create an RFQ and compare offers.
- [ ] Supplier responds only to RFQs assigned to them and never sees other offers.
- [ ] Accepted offer creates an order and reserves stock.
- [ ] Warehouse fulfils and releases stock correctly.
- [ ] Finance issues invoices; payments update through signed webhooks.
- [ ] Users receive persisted notifications and real-time updates.
- [ ] Each role sees the correct workspace and permitted actions.

**Architecture and technology**
- [ ] React + Vite dashboard and Next.js portal both implemented.
- [ ] Express API with route/controller/service/repository structure.
- [ ] TypeScript used across the main applications.
- [ ] MongoDB/Mongoose and MySQL/Prisma each own the right data.
- [ ] Supabase Auth handles identity, email/password and OAuth; API verifies JWTs.
- [ ] Redux Toolkit and TanStack Query have distinct jobs; classic Redux exercise done.
- [ ] Socket.IO authenticated and authorized; webhooks verified and idempotent.
- [ ] Tailwind CSS, shadcn/ui, GSAP (purposeful), Vite, Git, GitHub, Postman, VS Code in use.
- [ ] Vercel and Render deployment working.

**Quality**
- [ ] Cross-tenant access blocked and tested.
- [ ] Validation and centralized error handling in place.
- [ ] Unit, component, API and Playwright tests pass.
- [ ] Concurrency and idempotency tests pass.
- [ ] Cross-database failure has a retry/compensation strategy.
- [ ] Performance changes are measured; secrets handled safely.

**Interview readiness**
- [ ] You can explain every technology and why it belongs.
- [ ] You can draw the architecture and data ownership.
- [ ] You can describe one bug, one performance fix, one security issue and one concurrency problem you solved.
- [ ] You have completed at least 8 of the 12 timed machine-coding problems and 10 of the 15 debugging drills.
- [ ] The project runs from a clean clone and you can demo buyer-to-payment in 5 minutes.

---

# 12. Official documentation

Use current official docs at the start of each phase rather than copying old setup commands.

- [Next.js – Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js – Production Checklist](https://nextjs.org/docs/app/guides/production-checklist)
- [Supabase Auth – Server-Side Rendering](https://supabase.com/docs/guides/auth/server-side)
- [Supabase Auth – JWTs](https://supabase.com/docs/guides/auth/jwts)
- [Redux Toolkit – Usage Guide](https://redux-toolkit.js.org/usage/usage-guide)
- [TanStack Query – Queries](https://tanstack.com/query/latest/docs/framework/react/guides/queries)
- [TanStack Query – Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys)
- [TanStack Query – Invalidations from Mutations](https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations)
- [Prisma – Transactions](https://www.prisma.io/docs/orm/prisma-client/queries/transactions)
- [Socket.IO – Rooms](https://socket.io/docs/v4/rooms/)
- [Express – Production Security Best Practices](https://expressjs.com/en/advanced/best-practice-security/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [Playwright – Getting Started](https://playwright.dev/docs/intro)
- [Node.js – Release Schedule](https://nodejs.org/en/about/previous-releases)

---

# 13. Important notes

1. This is a build specification and practice plan. It intentionally contains no implementation code.
2. Technologies from your resume analysis are all mapped in section 3.2. Testing tools and Zod are additions, not prior experience.
3. Supabase Auth owns passwords and sessions. Do not add a second password store just to practise hashing; practise the concept separately.
4. MongoDB and MySQL are separate systems. One ACID transaction cannot span both, so use explicit states, idempotency, outbox/retry or compensating actions.
5. Use Redux Toolkit in the app and a separate small classic Redux exercise for fundamentals.
6. Practise plain JavaScript deliberately; TypeScript should strengthen the app, not hide gaps in JavaScript knowledge.
7. A project is evidence of practice, not a guarantee of success. Be ready to explain and defend every decision.
8. If the plan still feels too large, apply the 3-week path at the end of section 5 and mark more items as Stretch. Do not remove tenant isolation, transactions, idempotency or tests.

**Recommended next step:** finish Phase 0 (one-page decisions + skeleton), then do Phase 1 and Phase 2 before touching any business module. Do not generate every page or model at once.
