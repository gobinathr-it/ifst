# Public Fund Watch

Public Fund Watch (India Fund & Scheme Tracker) is a web platform for exploring government schemes, scholarships, and public-fund information. It includes scheme and scholarship details, budget and spending analytics, official application links, account access, and a multilingual assistance chat.

## Technology stack

- React 18 and TypeScript
- Vite 5
- Tailwind CSS 3, shadcn/ui, and Radix UI
- React Router and TanStack React Query
- Recharts for data visualizations
- Lovable Cloud for managed database, authentication, storage, and server-side functions
- Vitest and Testing Library for tests

## Main features

- Browse public-fund schemes, government welfare schemes, and scholarships
- Review scheme details, spending information, and analytics
- Follow official application links with portal fallbacks
- Sign in or create an account, then continue through the support/payment page
- Use the multilingual assistant and state selection controls
- Run the chat function with managed server-side credentials

## Project structure

```text
public/                  Static public assets
src/
  assets/                Logos and image assets
  components/             Shared page and interface components
    ui/                   Reusable interface primitives
  contexts/               Authentication, language, and state providers
  hooks/                  Data and interaction hooks
  integrations/           Managed backend clients
  lib/                    Shared utilities and official portal links
  pages/                  Application pages
  test/                   Tests and test setup
supabase/
  functions/              Server-side functions
  migrations/             Database schema migrations
```

## Local setup

Prerequisites: Node.js and npm.

1. Install packages:

   ```sh
   npm install
   ```

2. Create your local environment file from the blank template:

   ```sh
   cp .env.example .env
   ```

3. Set the three `VITE_` values listed below to the public connection settings for the intended Lovable Cloud project. These are browser-side project settings, not private server credentials.

4. Start the development server:

   ```sh
   npm run dev
   ```

5. Create a production build:

   ```sh
   npm run build
   ```

Run the test suite with `npm test` and lint with `npm run lint`.

## Environment variables

### Local frontend (`.env`)

| Variable | Purpose |
| --- | --- |
| `VITE_SUPABASE_PROJECT_ID` | Project identifier used by the managed project configuration. |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Public, browser-safe key used by the frontend client. |
| `VITE_SUPABASE_URL` | Managed backend URL used by the frontend and chat function request. |

The example file leaves every value blank. Do not put private credentials in any `VITE_` variable; Vite exposes those values to browsers.

### Managed function runtime

The chat function reads `LOVABLE_API_KEY`, `SUPABASE_URL`, and `SUPABASE_SERVICE_ROLE_KEY` from its server-side runtime. These are not frontend settings and must never be copied into browser code or committed in a local environment file. The managed backend provides its runtime values; the AI key must be configured as a managed secret when required.

## Repository security note

This Lovable workspace currently tracks its managed `.env` file, and the workspace refused to remove it from Git. It is not possible to confirm from this setup that `.env` was never included in earlier commits. Review the repository history before making it public; the new `.env.example` contains only blank values. `node_modules/` and build output are excluded by `.gitignore`.