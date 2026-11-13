# NextStop JGI 🚍

A real-time college bus tracking web application built to improve campus transportation visibility for students, drivers, and administrators at Jain College of Engineering and Technology (JCET), Hubballi.

Instead of relying only on fixed schedules and manual communication, NextStop JGI provides route information, live bus location updates, and role-based views in one place.

## Project Preview

The student dashboard includes a route-selection screen where students can choose from campus bus routes such as Keshwapur, PG, Siddharoodh Math, Gadag Road, Dharwad, and Navanagar.

> A screenshot is available in the project conversation. It still needs to be added to the repository as an image asset before it can be embedded directly in this README.

## Key Features

### Student experience
- Browse available bus routes and their stops.
- View bus locations on an interactive map.
- Receive live location updates through a WebSocket connection.
- Access student-focused navigation and settings.

### Driver experience
- Driver dashboard for managing an active trip.
- Start and end trip sessions.
- Share location updates while a trip is active.

### Administration
- Role-based application access for students, drivers, and administrators.
- Manage route, stop, bus, driver, and student records through the backend data model and API.
- View active trip and driver-related operational information.

### Live tracking and trip data
- WebSocket-based real-time communication.
- Persisted GPS coordinates, speed, heading, and location accuracy.
- Route stops stored with latitude, longitude, sequence, and scheduled time.
- Trip history through stored trip records.
- Geofence enter/exit events around configured stops.
- Driver statistics including distance, overspeed count, and performance score.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Styling and UI | Tailwind CSS, Radix UI, shadcn-style components, Framer Motion |
| Routing | Wouter |
| Maps | Leaflet, React Leaflet, MapLibre GL |
| Backend | Node.js, Express |
| Real-time communication | WebSocket (`ws`) |
| Database | PostgreSQL |
| ORM and schema | Drizzle ORM, Drizzle Kit, Zod |
| Data fetching | TanStack Query |
| Build tooling | TypeScript, tsx, esbuild |

## Architecture

```text
React + TypeScript Client
        |
        | REST API requests
        | WebSocket connection
        v
Express + Node.js Server
        |
        +---- WebSocket live-location handling
        |
        v
PostgreSQL Database
        |
        v
Drizzle ORM + Shared TypeScript Schema
```

The driver client sends location updates during an active trip. The server validates and stores location data, then distributes real-time updates to connected clients. The student interface uses these updates to refresh the bus map.

## Project Structure

```text
.
├── client/
│   └── src/
│       ├── components/       # Dashboards, map, route selector and UI components
│       ├── context/          # Authentication context
│       ├── hooks/            # WebSocket and reusable hooks
│       ├── pages/            # Student, driver, admin and login pages
│       └── lib/              # Constants and query utilities
├── server/
│   ├── db.ts                 # PostgreSQL and Drizzle connection
│   ├── index.ts              # Express and HTTP server entry point
│   ├── routes.ts             # API routes and data initialization
│   ├── storage.ts            # Database access layer
│   └── websocket.ts          # Live tracking and trip events
├── shared/
│   └── schema.ts             # Shared database schema and types
├── attached_assets/          # Project assets
├── drizzle.config.ts
├── package.json
└── vite.config.ts
```

## Getting Started

### Prerequisites

- Node.js (compatible with the project dependencies)
- npm
- PostgreSQL database

### 1. Clone the repository

```bash
git clone https://github.com/abhishekgadaginamath-cloud/Nextstop--JGI.git
cd Nextstop--JGI
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root and provide your PostgreSQL connection string:

```env
DATABASE_URL=postgresql://USERNAME:PASSWORD@HOST:PORT/DATABASE
PORT=5000
```

Use your own database credentials. Do not commit `.env` or expose database passwords.

### 4. Set up the database

```bash
npm run db:push
```

This applies the Drizzle schema to the PostgreSQL database configured by `DATABASE_URL`.

### 5. Start the development server

```bash
npm run dev
```

Open the local URL printed by the development server (the default port is `5000`).

### 6. Create a production build

```bash
npm run build
npm start
```

## Database Model

The shared Drizzle schema defines the core entities used by the application:

- Users and roles (`student`, `driver`, `admin`)
- Students and drivers
- Buses
- Routes and route stops
- Trips and live GPS locations
- Geofence events
- Driver statistics

## Future Improvements

- Add automated tests for API routes, WebSocket events, and role permissions.
- Improve arrival-time estimates using historical trip data.
- Add deployment documentation and production environment examples.
- Add more dashboard screenshots and a short product demo.

## Author

**Abhishek S Gadaginamath**

- GitHub: [abhishekgadaginamath-cloud](https://github.com/abhishekgadaginamath-cloud)
- LinkedIn: [Abhishek Gadaginamath](https://www.linkedin.com/in/abhishek-gadaginamath-4283171b4/)
