# Unified Resource Management (URM)

URM is a web dashboard concept for bringing an organization's resources into one place. Its navigation is organized around resource operations, planning, reporting, financials, integrations, administration, and support.

![URM dashboard](Demo%20Image/URM.png)

![URM interface](Demo%20Image/URM%201.png)

## Project overview

The current application includes a dashboard with resource-utilization and usage-trend charts, a sign-in page, shared navigation, and light/dark theme support. The charts currently use sample data. Navigation entries for other resource-management areas are present as interface structure; they should not be assumed to represent fully implemented pages.

### Main areas

| Area | Sections represented in navigation |
| --- | --- |
| Dashboard | Resource utilization and usage trends |
| Resources | Inventory, allocation, utilization, maintenance |
| Planning | Capacity planning, forecasting, schedule optimization |
| Reports | Resource, financial, and custom reports |
| Financials | Budget management, cost tracking, expense analysis |
| Administration | User management, roles and permissions, system preferences |
| Other | Integrations, help center, documentation, contact support |

## Technology

- Next.js 13 with the App Router
- React 18 and TypeScript
- Tailwind CSS and shadcn/ui-style components built with Radix UI
- NextAuth.js credentials provider for the sign-in flow
- Recharts for dashboard visualizations
- `next-themes` for theme switching

## Getting started

### Requirements

- Node.js and npm

### Install and run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. Protected pages require signing in.

### Local authentication configuration

Set a local NextAuth secret before running the application:

```bash
NEXTAUTH_SECRET=replace-with-a-long-random-value
NEXTAUTH_URL=http://localhost:3000
```

Put these values in a local `.env.local` file, which is ignored by Git. The current credentials provider uses a hard-coded demonstration account in `lib/auth.ts`:

- Email: `admin@example.com`
- Password: `password`

This is prototype-only authentication, not production authentication. Replace it with a real identity or database-backed provider before deploying for real users, and never reuse the demonstration password.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run the configured Next.js lint command |

## Project structure

```text
app/
  api/auth/[...nextauth]/  NextAuth API route
  auth/login/              Sign-in page
  globals.css              Global styles and theme tokens
  layout.tsx               Root layout, providers, and metadata
  page.tsx                 Dashboard page
components/
  auth/                    Authentication UI and session components
  dashboard/               Dashboard charts and update indicator
  navigation/              Navigation configuration and items
  ui/                      Reusable UI primitives
hooks/                     Shared React hooks
lib/
  auth.ts                  NextAuth configuration
  utils.ts                 Shared utilities
```

## Notes

- Dashboard chart values are static sample data and are not connected to a resource-management API.
- The project currently configures Next.js for static export while also defining NextAuth API routes and middleware. Confirm the hosting and authentication requirements, then align the deployment configuration before production use.
