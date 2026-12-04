# CampusGo — Full-stack starter project

A React + Vite student ride-sharing application scaffold for Bangladesh, with Supabase authentication/database/realtime integration points and an OpenStreetMap + Leaflet map.

## What is included

- Responsive student-facing website
- Sign-up/sign-in using Supabase Auth
- Profile creation trigger
- Ride listing and filtering by destination, vehicle, and seats
- Publish ride form for Bike, CNG, and Car
- Open/private group preference
- Seat request flow
- Supabase Realtime subscriptions for ride and membership changes
- OpenStreetMap/Leaflet map
- SQL schema and Row Level Security starter policies

## Important status

This is a **development starter**, not a production-ready ride marketplace yet. The app shows sample rides when Supabase is not configured. After configuration, the Supabase-backed sign-in, ride publishing, ride listing, seat requests, and realtime refresh paths are enabled.

Some features still need implementation and end-to-end testing before real students use the system:
- Driver approval and verified student workflow
- Transaction-safe seat allocation and driver accept/reject actions
- Full live GPS sharing UI and retention controls
- Geocoding and route/distance/fare calculation service
- Notifications, SOS escalation, admin dashboard and complaint handling
- Production security review, privacy policy and legal review

Do not advertise emergency response or live tracking as operational until connected, permission-tested and independently verified.

## Requirements

- Node.js 20 or later recommended
- A Supabase project

## Run locally

1. Extract the ZIP.
2. Open a terminal in this folder.
3. Install packages:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env` and add your Supabase project URL and publishable key:

   ```env
   VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
   ```

5. In Supabase Dashboard, open **SQL Editor → New query**.
6. Paste the complete contents of `supabase/schema.sql` and run it.
7. In Supabase Authentication settings, configure your allowed redirect URLs for local development and your deployed domain. For a quick local test, set the site URL to `http://localhost:5173`.
8. Start the app:

   ```bash
   npm run dev
   ```

9. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Supabase key safety

- The browser may use the Supabase **publishable** key (or legacy anon key) only.
- Never put a `service_role` or `sb_secret_...` key in `.env` variables prefixed with `VITE_`, frontend code, Git, or a public ZIP.
- Never share your database password in chat.
- RLS must remain enabled. Review policies and test with two separate student accounts before launch.

## Realtime

The SQL attempts to add `rides` and `ride_members` to the `supabase_realtime` publication. Confirm in Supabase **Database → Publications** that both tables are enabled for Realtime if updates do not arrive.

## Map

The map uses OpenStreetMap tiles via Leaflet. It currently centers on Dhaka. The app can show pickup markers for rides with stored coordinates. For production, add a reliable geocoding/routing provider and follow its usage policy; public OSM tile servers are not a guaranteed high-volume production service.

## Deploy

Build with `npm run build`, then deploy the `dist/` directory to a static host such as Netlify or Vercel. Add the same two public Supabase environment variables in the host's project settings, and add the deployed URL to Supabase Auth redirect URL allowlist.

## Suggested next implementation milestones

1. Create driver review/approval and student verification screens.
2. Implement a database RPC transaction to accept seat requests without overbooking.
3. Add a driver dashboard to accept/reject requests and update ride status.
4. Add opt-in location publishing using browser geolocation only during an active ride.
5. Add route display and fare estimation using a suitable routing service.
6. Add admin moderation, complaint and safety workflows.
