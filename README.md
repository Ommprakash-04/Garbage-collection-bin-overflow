# Smart Sanitation

**A cleaner city. Smarter operations.**

Production-grade municipal garbage collection, overflowing bin tracking, citizen complaint resolution, and field crew management platform built for **Bhubaneswar, Odisha, India** — architected with multi-organization tenant isolation to expand across other Odisha Urban Local Bodies (ULBs).

## Architecture Overview

- **Frontend & Server**: Next.js 16 (App Router, React 19, TypeScript), Tailwind CSS v4, Radix/shadcn-style UI primitives, Lucide icons, Recharts analytics, Leaflet + OpenStreetMap interactive city map.
- **Database & Auth**: Supabase PostgreSQL + PostGIS (`geography(Point, 4326)`), Supabase Auth, Supabase Storage (`complaint-photos`, `task-photos`, `avatars`), and strict Row Level Security (RLS) across all 13 normalized tables.
- **Validation & Security**: Zod server-side payload validation, Next.js 16 `proxy.ts` session + RBAC route guard, backend API RBAC + ward-scope checks, immutable `audit_logs`, and no client exposure of `SUPABASE_SERVICE_ROLE_KEY`.

## Database Schema (13 Normalized Tables)

Migrations live in `supabase/migrations/`:
1. `20261212000001_initial_schema.sql` — Creates enums, PostGIS geometry sync triggers, `updated_at` triggers, complaint reference code generator (`BMC-YYYY-NNNNN`), and tables:
   - `organizations`
   - `profiles`
   - `wards`
   - `ward_assignments`
   - `bins`
   - `workers`
   - `complaints`
   - `complaint_photos`
   - `tasks`
   - `task_photos`
   - `collection_schedules`
   - `notifications`
   - `audit_logs`
2. `20261212000002_rls_and_storage.sql` — Enables RLS on every table with helper functions (`auth_role()`, `auth_org_id()`, `has_ward_access()`, `auth_worker_id()`) and creates storage bucket policies.
3. `supabase/seed.sql` — Development seed data for Bhubaneswar localities (`is_demo = true`).

> **Data Integrity Guarantees**:
> - Official ward boundary GeoJSON polygons (`wards.boundary_geojson`) remain `NULL` (`boundary_verified = false`) until verified municipal GIS data is imported.
> - Seeded development records are marked `is_demo = true` and visibly badged `DEMO` in the UI and `DEMO_SEED` in CSV exports.
> - Bins include IoT-ready columns (`iot_device_id`, `sensor_enabled`, `fill_level_pct`, `last_telemetry_at`), explicitly displaying `Manual (IoT Ready)` until hardware sensors are connected.

## Local Setup

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Configure environment**:
   ```bash
   cp .env.example .env.local
   ```
   Fill in `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`.

3. **Apply migrations and optional dev seed** in your Supabase SQL Editor (or Supabase CLI `supabase db push`):
   - Run `supabase/migrations/20261212000001_initial_schema.sql`
   - Run `supabase/migrations/20261212000002_rls_and_storage.sql`
   - Optionally run `supabase/seed.sql` for Bhubaneswar sample development data

4. **Promote your first Super Admin**:
   Register an account via `/register`, then run in Supabase SQL Editor:
   ```sql
   UPDATE public.profiles
   SET role = 'super_admin'
   WHERE email = 'your-admin@example.com';
   ```
   From `/admin/settings`, the Super Admin can assign `municipal_admin`, `ward_officer`, `supervisor`, `sanitation_worker`, and `citizen` roles.

5. **Run verification checks & start dev server**:
   ```bash
   npm test
   npm run typecheck
   npm run build
   npm run dev
   ```

## Application Routes

- **Auth**: `/login`, `/register`, `/forgot-password`
- **Admin**: `/admin/dashboard`, `/admin/map`, `/admin/complaints`, `/admin/bins`, `/admin/wards`, `/admin/wards/[id]`, `/admin/workers`, `/admin/tasks`, `/admin/schedules`, `/admin/analytics`, `/admin/notifications`, `/admin/settings`
- **Citizen Portal**: `/citizen`, `/citizen/report`, `/citizen/complaints`, `/citizen/schedule`, `/citizen/profile`
- **Worker Portal**: `/worker`, `/worker/tasks`, `/worker/tasks/[id]`, `/worker/history`, `/worker/profile`

## Deploying to Vercel

1. Connect the repository to Vercel.
2. Add the environment variables from `.env.example` in Vercel Project Settings (`SUPABASE_SERVICE_ROLE_KEY` marked server-only).
3. Add your Vercel domain to Supabase Auth **Redirect URLs** (`https://your-domain.vercel.app/auth/callback`).
4. Deploy with the default Next.js build command (`npm run build`).
