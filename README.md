
# CampusGo — Student Ride-Sharing Platform

CampusGo is a student ride-sharing web application designed to help university students and general passengers find, offer, and share rides conveniently and safely.

## Project Overview

CampusGo is built using React, Vite, Supabase, and Leaflet. It provides ride searching, ride publishing for eligible users, seat requests, user authentication, vehicle registration, and administrative features.

## Main Features

- User registration and login
- IUB student and general passenger accounts
- Search and browse available rides
- Offer rides for eligible student accounts
- Request available seats
- Driver request management
- Vehicle registration and verification
- Admin dashboard for authorized administrators
- Ride notifications and booking management
- Safety and support features
- Passenger and driver identification
- Map integration using OpenStreetMap and Leaflet
- Supabase database and authentication integration
- Payment and ride rating modules

## Technologies Used

- Frontend: React.js
- Build Tool: Vite
- Backend and Database: Supabase
- Authentication: Supabase Auth
- Maps: Leaflet and OpenStreetMap
- Styling: CSS
- Programming Language: JavaScript

## Requirements

- Node.js
- npm
- Supabase account

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Koushik-863/CampusGo.git
   ```

2. Open the project directory:

   ```bash
   cd CampusGo
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Create a `.env` file in the project root and configure your Supabase credentials:

   ```env
   VITE_SUPABASE_URL=YOUR_SUPABASE_PROJECT_URL
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
   ```

5. Configure the Supabase database using the SQL files provided in the `supabase` folder.

6. Start the development server:

   ```bash
   npm run dev
   ```

7. Open the local URL displayed in the terminal.

## Build

To create a production build:

```bash
npm run build
```

The production files will be generated in the `dist` directory.

## Live Project

https://gleaming-biscuit-c55054.netlify.app

## GitHub Repository

https://github.com/Koushik-863/CampusGo

## Security Notes

- Never upload `.env` files or private credentials.
- Never expose Supabase service-role keys.
- Keep database Row Level Security (RLS) enabled.
- Restrict administrative access to authorized users.

## Project Purpose

CampusGo aims to provide a convenient platform for university students and other passengers to share transportation, reduce travel costs, and improve campus commuting experiences.
