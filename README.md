# EventPulse — Event Ticket Booking System

A full-stack **Event Ticket Booking System** built with **Node.js, TypeScript, Express, Prisma (SQLite), React, and Tailwind CSS** using **Test-Driven Development (Red-Green-Refactor)**, clean modular architecture, and strict role-based access control.

---

## Live Deployment & Repositories

| Component | Live URL | Repository URL | Hosting |
| :--- | :--- | :--- | :--- |
| **Frontend SPA** | https://events.aryanraval.pro | https://github.com/Aryan-Raval02/event-booking-frontend | Cloudflare Pages |
| **Backend API** | https://api-events.aryanraval.pro | https://github.com/Aryan-Raval02/event-booking-backend | Render |
| **Main Overview Repo** | — | https://github.com/Aryan-Raval02/event-booking-system | GitHub |

- **API Health Check**: https://api-events.aryanraval.pro/api/health
- **Demo Accounts on Live App**:
  - **Admin**: `admin@eventbook.local` / `AdminPassword123!`
  - **Standard User**: `alex@eventbook.local` / `UserPassword123!`
  *(Note: On Render's free tier, the initial request after idle sleep may take ~30–50s to wake the service.)*

> This main repository serves as the unified architectural overview and entry point linking both standalone Backend and Frontend repositories, complete with test results, screenshots, and AI usage documentation.

---

## Tech Stack Overview

- **Backend**: Node.js `v22`, TypeScript `5.8`, Express `4`, Zod validation, `bcryptjs`, `jsonwebtoken`, `helmet`, `cors`
- **Database**: File-based SQLite (`data/app.db` in dev, isolated `data/test.db` in tests) managed via Prisma ORM & migrations
- **Frontend**: React `19`, TypeScript, Vite `6`, Tailwind CSS `4`, React Router `7`, `lucide-react`
- **Testing**:
  - Backend: **Vitest** + **Supertest** + **V8 Coverage**
  - Frontend: **Vitest** + **React Testing Library** + **`jsdom`**

---

## System Architecture

### 1. Backend Architecture ([`event-booking-backend`](https://github.com/Aryan-Raval02/event-booking-backend))

The backend follows a **modular layered architecture** enforcing clean separation of concerns (`Controller → Service → Repository → Database`) and dependency inversion via repository interfaces (`IUserRepository`, `IEventRepository`, `IBookingRepository`).

```text
event-booking-backend/
├── prisma/
│   ├── schema.prisma               # User, Event, Booking relational models & indexes
│   ├── migrations/                 # Versioned SQLite migrations
│   └── seed.ts                     # Idempotent Admin, demo user, & sample events seed
├── tests/
│   ├── setup.ts                    # Isolated test DB setup & Prisma schema push
│   ├── auth.test.ts                # Auth & security unit/integration specs (12 tests)
│   ├── events.test.ts              # Event CRUD, search, & seat specs (9 tests)
│   └── bookings.test.ts            # Booking, concurrency, & cancel specs (9 tests)
├── docs/TEST_REPORT.md             # Detailed test results & V8 coverage report
├── prompts/antigravity-session.jsonl # Raw, unedited AI session transcript
└── src/
    ├── app.ts                      # Express middleware & module router wiring
    ├── server.ts                   # DB connection & HTTP server bootstrap
    ├── config/
    │   ├── env.config.ts           # Typed environment variable configuration
    │   ├── database.config.ts      # Shared PrismaClient singleton
    │   └── cors.config.ts          # Origin & header CORS policy
    ├── security/
    │   ├── password.hasher.ts      # Bcrypt password hashing & verification
    │   ├── jwt.service.ts          # JWT signing & token verification
    │   ├── auth.middleware.ts      # Bearer token extraction & req.user binding
    │   └── role.middleware.ts      # Role-based access guard (ADMIN / USER)
    ├── exception/
    │   ├── app.exception.ts        # Base AppException (statusCode, errorCode, details)
    │   ├── validation.exception.ts # 400 Bad Request
    │   ├── unauthorized.exception.ts # 401 Unauthorized
    │   ├── forbidden.exception.ts  # 403 Forbidden
    │   ├── not-found.exception.ts  # 404 Not Found
    │   ├── conflict.exception.ts   # 409 Conflict
    │   └── global-error.middleware.ts # Unified JSON error envelope middleware
    ├── utility/
    │   ├── response.util.ts        # Standardized { success, data, message } envelope
    │   ├── date.util.ts            # UTC past-date comparison helper
    │   ├── validation.util.ts      # Generic Zod schema parser
    │   └── async-handler.util.ts   # Express async error forwarding wrapper
    └── modules/
        ├── auth/
        │   ├── controller/auth.controller.ts
        │   ├── service/auth.service.ts
        │   ├── repository/user.repository.ts
        │   ├── entities/user.entity.ts
        │   ├── enums/user-role.enum.ts
        │   ├── dto/auth.dto.ts
        │   ├── exception/auth.exception.ts
        │   └── auth.routes.ts
        ├── event/
        │   ├── controller/event.controller.ts
        │   ├── service/event.service.ts
        │   ├── repository/event.repository.ts
        │   ├── entities/event.entity.ts
        │   ├── enums/event-category.enum.ts
        │   ├── dto/event.dto.ts
        │   ├── exception/event.exception.ts
        │   └── event.routes.ts
        └── booking/
            ├── controller/booking.controller.ts
            ├── service/booking.service.ts
            ├── repository/booking.repository.ts
            ├── entities/booking.entity.ts
            ├── enums/booking-status.enum.ts
            ├── dto/booking.dto.ts
            ├── exception/booking.exception.ts
            └── booking.routes.ts
```

---

### 2. Frontend Architecture ([`event-booking-frontend`](https://github.com/Aryan-Raval02/event-booking-frontend))

The frontend is organized as a **feature-sliced React SPA** separating routing/layout (`app/`), cross-cutting infrastructure (`shared/`), and business domains (`features/`).

```text
event-booking-frontend/
├── docs/screenshots/               # Captured UI screenshots
├── prompts/antigravity-session.jsonl # Raw, unedited AI session transcript
└── src/
    ├── main.tsx                    # React 19 entry point
    ├── App.tsx                     # BrowserRouter, ToastProvider, AuthProvider
    ├── index.css                   # Tailwind CSS v4 import & base theme styles
    ├── vite-env.d.ts               # Vite client environment type declarations
    ├── app/
    │   ├── router.tsx              # Public, ProtectedRoute, & AdminRoute routes
    │   └── layouts/MainLayout.tsx  # Sticky navbar, role badge, mobile nav, sign out
    ├── shared/
    │   ├── api/httpClient.ts       # Fetch wrapper with Bearer JWT & ApiClientError
    │   ├── components/ui.tsx       # Modal, LoadingSpinner, ToastContainer
    │   ├── context/ToastContext.tsx# Global toast notification state
    │   └── utils/formatters.ts     # Currency, date/time, past-event helpers
    ├── features/
    │   ├── auth/
    │   │   ├── api/authApi.ts
    │   │   ├── context/AuthContext.tsx # Persistent JWT session hydration via /auth/me
    │   │   ├── components/RouteGuards.tsx
    │   │   ├── pages/{LoginPage,RegisterPage}.tsx
    │   │   └── types/auth.types.ts
    │   ├── events/
    │   │   ├── api/eventsApi.ts
    │   │   ├── components/
    │   │   │   ├── EventCard.tsx       # Category badge, seats left, disabled Sold Out/Started button
    │   │   │   ├── EventSearchBar.tsx  # Name, venue, category, date range, price range filters
    │   │   │   ├── BookTicketsModal.tsx# Quantity stepper & live total calculation
    │   │   │   ├── EventFormModal.tsx  # Admin Create / Edit event modal
    │   │   │   └── AddSeatsModal.tsx   # Admin Add Seats modal
    │   │   ├── pages/{EventsDashboardPage,AdminEventsPage}.tsx
    │   │   └── types/event.types.ts
    │   └── bookings/
    │       ├── api/bookingsApi.ts
    │       ├── components/BookingCard.tsx # Status badge, snapshot total, conditional Cancel
    │       ├── pages/MyBookingsPage.tsx
    │       └── types/booking.types.ts
    └── test/
        ├── setup.ts                # jest-dom setup
        └── app.test.tsx            # EventCard, BookingCard, Dashboard, & MyBookings tests
```

---

## Database Schema

| Model | Key Fields | Constraints & Relations |
| :--- | :--- | :--- |
| **User** (`users`) | `id` (UUID), `name`, `email`, `passwordHash`, `role` (`USER` \| `ADMIN`), `createdAt`, `updatedAt` | `email` is `@unique`; `1:N` with `Booking` |
| **Event** (`events`) | `id` (UUID), `eventCode`, `name`, `venue`, `category`, `dateTime`, `ticketPrice`, `seatsAvailable`, `createdAt`, `updatedAt` | `eventCode` is `@unique`; indexed on `dateTime` & `category`; `1:N` with `Booking` |
| **Booking** (`bookings`) | `id` (UUID), `userId`, `eventId`, `tickets`, `totalPrice`, `bookedAt`, `status` (`CONFIRMED` \| `CANCELLED`) | Foreign keys to `User` & `Event` (`onDelete: Cascade`); indexed on `userId` & `eventId` |

---

## REST API Reference

All responses follow a consistent JSON envelope:
- **Success**: `{ "success": true, "message"?: "...", "data": { ... } }`
- **Error**: `{ "success": false, "error": { "code": "...", "message": "...", "details"?: [...] } }`

### Auth & Health Endpoints
| Method | Endpoint | Access | Body / Query | Description |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | — | Health check (`{ status: "ok" }`) |
| `POST` | `/api/auth/register` | Public | `{ name, email, password }` | Registers a `USER` account & returns JWT |
| `POST` | `/api/auth/login` | Public | `{ email, password }` | Authenticates user & returns JWT |
| `GET` | `/api/auth/me` | Protected | — | Returns current authenticated user profile |

### Event Endpoints (Protected)
| Method | Endpoint | Access | Body / Query | Description |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/events` | User / Admin | — | Lists all upcoming events (`dateTime > now`) |
| `GET` | `/api/events/search` | User / Admin | `?name=&venue=&category=&startDate=&endDate=&minPrice=&maxPrice=` | Multi-criteria search & filter |
| `POST` | `/api/events` | **Admin only** | `{ eventCode, name, venue, category, dateTime, ticketPrice, seatsAvailable }` | Creates a new event |
| `PUT` | `/api/events/:id` | **Admin only** | Partial or full event fields | Updates event details |
| `DELETE` | `/api/events/:id` | **Admin only** | — | Deletes an event |
| `POST` | `/api/events/:id/add-seats` | **Admin only** | `{ seats }` | Adds whole-number seats (`>= 1`) |

### Booking Endpoints (Protected)
| Method | Endpoint | Access | Body / Query | Description |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/events/:id/book` | User / Admin | `{ tickets }` | Books whole-number tickets atomically |
| `GET` | `/api/bookings/me` | User / Admin | — | Lists logged-in user's bookings |
| `POST` | `/api/bookings/:id/cancel` | **Owner only** | — | Cancels booking & restores seats |

---

## Core Business Rules & Concurrency Guarantees

- **Unique Event Code**: Duplicate `eventCode` values on creation or update (when colliding with another event) are rejected with `409 Conflict`.
- **Role Enforcement**: Public registration always assigns `USER` (ignoring any client-supplied `role`), while Admin endpoints return `403 Forbidden` to non-admin tokens.
- **Whole-Number Seat & Ticket Validation**: Booking `tickets` and Admin `add-seats` require positive whole integers (`>= 1`). Invalid inputs (`0`, negatives, decimals) return `400` without mutating seats.
- **No Past Events**: Events with `dateTime <= now` cannot be booked (`400`) and their bookings cannot be cancelled (`400`).
- **Booking Price Snapshot**: `totalPrice` is computed and persisted at booking time (`ticketPrice * tickets`) so subsequent admin price updates do not mutate historical bookings.
- **Concurrent Booking Safety**: `PrismaBookingRepository.bookTickets` runs inside `$transaction` with a conditional atomic `updateMany` (`WHERE id = eventId AND dateTime > now AND seatsAvailable >= tickets`) executed first, preventing overselling under concurrent requests.
- **Owner-Only Single Cancellation**: Only `booking.userId === req.user.sub` may cancel (`403` otherwise, even for Admins), and cancelling an already-cancelled booking returns `409 Conflict` without re-incrementing seats.

---

## Local Setup & Running Instructions

### Prerequisites
- **Node.js** `v20+` (verified on `v22.14.0`)
- **npm** `v10+` (verified on `v11.7.0`)

### 1. Clone & Run Backend

```bash
git clone https://github.com/Aryan-Raval02/event-booking-backend.git
cd event-booking-backend
npm install
cp .env.example .env
npx prisma generate
npx prisma migrate dev
npm run prisma:seed
npm run dev
```

API runs at **http://localhost:4000** (`GET /api/health`).

**Seeded Demo Accounts**:
- **Admin**: `admin@eventbook.local` / `AdminPassword123!`
- **Standard User**: `alex@eventbook.local` / `UserPassword123!`

### 2. Clone & Run Frontend

```bash
git clone https://github.com/Aryan-Raval02/event-booking-frontend.git
cd event-booking-frontend
npm install
cp .env.example .env
npm run dev
```

Open **http://localhost:5173** in your browser. Vite proxies `/api/*` requests to `http://localhost:4000`. For separate production hosting, set `VITE_API_BASE_URL` in `.env`.

### 3. Running Tests & Coverage

```bash
# Backend unit + integration tests + V8 coverage
cd event-booking-backend
npm test
npm run test:coverage

# Frontend component & flow tests
cd event-booking-frontend
npm test
```

**Verified Results**:
- **Backend**: `30 passed (30)` across 3 test files (`90.14%` statements/lines, `96.00%` functions)
- **Frontend**: `4 passed (4)` across 1 test file (`tsc -b && vite build` clean)

See the full report in [TEST_REPORT.md](https://github.com/Aryan-Raval02/event-booking-backend/blob/main/docs/TEST_REPORT.md).

---

## Application Screenshots

### Upcoming Events Dashboard & Search
![Upcoming Events Dashboard](https://raw.githubusercontent.com/Aryan-Raval02/event-booking-frontend/main/docs/screenshots/dashboard.png)

### My Bookings & Cancellation
![My Bookings](https://raw.githubusercontent.com/Aryan-Raval02/event-booking-frontend/main/docs/screenshots/my-bookings.png)

### Admin Event Manager
![Admin Event Manager](https://raw.githubusercontent.com/Aryan-Raval02/event-booking-frontend/main/docs/screenshots/admin-manager.png)

---

## My AI Usage

### AI Tools Used
- **Antigravity (Gemini 4 Hydrogen)** — used as an interactive engineering pair programmer throughout requirements verification, TDD test authoring, backend/frontend implementation, live browser verification, and documentation.

### How AI Was Used
1. **Requirements Verification & Architecture Planning**: Extracted and verified every endpoint, business rule, and edge case from the assessment specification, mapping them onto the modular backend folder structure (`config/`, `security/`, `exception/`, `utility/`, `modules/<name>/{controller,service,repository,entities,enums,dto,exception}`) and feature-sliced React SPA.
2. **TDD Red-Green-Refactor Workflow**: Wrote failing Vitest + Supertest specs first (`tests/auth.test.ts`, `tests/events.test.ts`, `tests/bookings.test.ts`), verified Red failures, implemented minimal passing modules (`Green`), and refactored shared logic (`AuthService.buildAuthResult`, Zod `parseWithSchema` typing).
3. **Concurrency & Edge-Case Hardening**: Structured `PrismaBookingRepository.bookTickets` to execute an atomic conditional `updateMany` first inside `$transaction`, verified with a parallel `Promise.all` race-condition test.
4. **UI Implementation & Browser Verification**: Built the React + Tailwind SPA, added Vitest/RTL tests, and verified end-to-end flows in a live browser across login, booking, cancellation, and Admin management.

### Reflection on Workflow Impact
Pairing AI with a strict **Red-Green-Refactor** commit discipline accelerated boilerplate setup while keeping every domain invariant test-verified before implementation. Writing tests first caught TypeScript/Zod type inference mismatches and SQLite transaction lock-upgrade edge cases early. All unedited session logs are preserved in [`prompts/antigravity-session.jsonl`](https://github.com/Aryan-Raval02/event-booking-backend/blob/main/prompts/antigravity-session.jsonl).
