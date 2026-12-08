# Campus Classroom Booking System

A full-stack classroom booking app for a campus with 6 blocks of classrooms plus a Central
Library. Teachers/Time-Table Creators request rooms for a subject, course, and batch; Admins
approve or reject requests; Students get a read-only view of the published timetable.

## Tech Stack

- **Frontend:** React (Vite) + TailwindCSS + React Router
- **Backend:** Node.js + Express
- **Database:** SQLite via Prisma ORM
- **Auth:** JWT (Admin / Teacher / Student roles), with an optional Google Sign-In path for students

## Project Structure

```
classroombooking/
  backend/     Express API + Prisma schema/migrations/seed
  frontend/    React (Vite) app
```

## Prerequisites

- Node.js 18+ and npm

## Setup

### 1. Backend

```bash
cd backend
npm install
npx prisma migrate dev --name init   # creates the SQLite DB and applies the schema
npm run seed                          # seeds 90 rooms + Central Library, users, sample bookings
npm run dev                           # starts the API on http://localhost:4000
```

Config lives in `backend/.env`:

```
DATABASE_URL="file:./dev.db"
JWT_SECRET="dev_only_change_this_secret_in_production"
PORT=4000

# Students must sign up / log in with an email ending in this domain.
COLLEGE_EMAIL_DOMAIN="college.edu"

# Optional — set once you have a Google OAuth Web Client ID to enable "Sign in with Google".
GOOGLE_CLIENT_ID=""
```

### 2. Frontend

In a separate terminal:

```bash
cd frontend
npm install
npm run dev    # starts the app on http://localhost:5173
```

The Vite dev server proxies `/api` to `http://localhost:4000`. Config lives in `frontend/.env`:

```
VITE_GOOGLE_CLIENT_ID=""
VITE_COLLEGE_EMAIL_DOMAIN="college.edu"
```

## Roles

| Role | How they sign up | What they can do |
|------|-------------------|-------------------|
| **Admin** | Seeded only | Add/edit/delete classrooms, view every booking, approve/reject requests |
| **Teacher** (Time-Table Creator) | Self-register, any email | Search rooms, book a slot (subject, course, batch), manage own bookings |
| **Student** | Self-register with a college-domain email, or Google Sign-In once configured | Read-only: browse the published (approved) timetable, filterable by course/batch/block/date. Cannot book. |

### Turning on "Sign in with Google" for students

1. In Google Cloud Console, create an OAuth 2.0 **Web application** Client ID (APIs & Services → Credentials). Add `http://localhost:5173` as an authorized JavaScript origin.
2. Put the Client ID in `backend/.env` (`GOOGLE_CLIENT_ID`) and `frontend/.env` (`VITE_GOOGLE_CLIENT_ID`).
3. Restart both servers. A "Sign in with Google" button appears on Login/Register; sign-ins are still restricted to `@<COLLEGE_EMAIL_DOMAIN>` accounts.

Until then, students just use college-domain email + password — same registration flow, gated by domain.

## Test Accounts

Seeded automatically by `npm run seed`:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@example.com | admin123 |
| Teacher | teacher@example.com | teacher123 |
| Teacher | teacher2@example.com | teacher123 |
| Student | student@college.edu | student123 |

## Campus Structure

90 classrooms across 6 blocks, plus 1 special facility:

| Block | Rooms | Floor |
|-------|-------|-------|
| A | A101–A115 | 1st Floor |
| B | B201–B215 | 2nd Floor |
| C | C301–C315 | 3rd Floor |
| D | D401–D415 | 4th Floor |
| E | E501–E515 | 5th Floor |
| F | F601–F615 | 6th Floor |
| — | Central Library | Main Building / Central Block, Ground Floor (special facility, non-attendance sessions) |

Room type rules enforced by the seed script:

- **Auditoriums** exist only on the 1st/2nd/3rd Floor (Blocks A, B, C — one per block: A115, B215, C315). Fixed capacity **300**; fixed amenities: Speaker/Mic System, Projector, AC, WiFi, Stage/Podium. Blocks D/E/F (4th–6th Floor) have none.
- **Regular Classrooms / Lecture Halls** (the remaining rooms on every floor) seat **60–80**, with standard amenities: Projector, Whiteboard, WiFi, and Fan or AC.
- **Central Library** seats **150+** (150).
- Labs and Seminar Rooms keep their own smaller capacity ranges (25–40 / 15–30) for variety.

Manage rooms — including adding new special facilities — from the Admin panel.

## Features

- **Interactive Floor Grid View** (Search page, and the Admin panel's Classrooms tab) — Block A–F / Central Library tabs, rooms grouped by floor, compact tiles with a live status badge (🟢 Available / 🔴 Booked / 🟡 Pending Approval), capacity, and amenity icons (crisp SVGs via `lucide-react`, no emoji) with hover tooltips. Quick filters: date/time, room type, capacity, "Show Only Auditoriums", "Show Available Rooms Only". Clicking a tile opens a details drawer with full specs, today's schedule, and — depending on role — a "Book Room" button (Teacher/Admin) or Edit/Delete (Admin); read-only for Students.
- **Classroom detail page** with an hourly availability grid and a booking form: purpose, subject name, course (MCA/MBA/BBA), batch (Junior/Senior), attendees, requester info. The Central Library skips subject/course/batch (they're optional) since it's a non-attendance facility. Booking conflicts are checked on both frontend and backend.
- **My Bookings** (Teachers/Admins) — view upcoming/past bookings and cancel upcoming ones.
- **Timetable** (all roles, primary view for Students) — the published (approved) schedule, filterable by course, batch, block, and date. Library sessions are labeled "Non-attendance".
- **Admin panel** — add/edit/delete classrooms (with a block picker and a "special facility" toggle) via the Floor Grid or a searchable flat table, view all bookings with course/batch/status filters, and approve/reject pending bookings.

## API Overview

| Method | Route | Description | Auth |
|--------|-------|--------------|------|
| POST | /api/auth/register | Register (role: `teacher` default, or `student` — domain-checked) | - |
| POST | /api/auth/login | Log in | - |
| POST | /api/auth/google | Student Google Sign-In (501 until `GOOGLE_CLIENT_ID` is set) | - |
| GET | /api/auth/me | Get current user | Any |
| GET | /api/classrooms | List/search classrooms (filters + tri-state availability: `available`/`booked`/`pending`) | - |
| GET | /api/classrooms/:id | Classroom detail | - |
| GET | /api/classrooms/:id/availability | Booked slots for a date | - |
| POST/PUT/DELETE | /api/classrooms(/:id) | Manage classrooms | Admin |
| POST | /api/bookings | Create a booking (conflict + subject/course/batch checked) | Teacher/Admin |
| GET | /api/bookings/mine | Current user's bookings | Teacher/Admin |
| GET | /api/bookings | All bookings | Admin |
| PATCH | /api/bookings/:id/cancel | Cancel own (or any, if admin) booking | Teacher/Admin |
| PATCH | /api/bookings/:id/status | Approve/reject a booking | Admin |
| GET | /api/timetable | Published schedule, filterable by course/batch/block/date | Any authenticated role |

## Notes

- `facilities` is stored as a JSON-encoded string column in SQLite and serialized to a JS array in API responses.
- Booking conflict checks treat `pending` and `approved` bookings as occupying the slot; `rejected`/`cancelled` free it up.
- Classroom images use placeholder URLs (`placehold.co`) — replace `imageUrl` via the admin panel with real images as needed.
- Shared enums (blocks, room types, facilities, courses, batches) live in `backend/src/constants.js` and `frontend/src/constants.js` — keep them in sync if you change one.
