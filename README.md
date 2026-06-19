# KLH Sports Portal

A College Sports Portal built with **Next.js (App Router) + React + TypeScript**.
It includes a Home page, Login, Sign Up, and auto-redirecting placeholder pages for
upcoming modules. Auth state is managed with the React Context API and demo user
accounts are stored in the browser's `localStorage` (no backend needed to run it).

## Requirements

- **Node.js 18.18 or newer** (Node 20+ recommended) — download from https://nodejs.org
- A package manager: **npm** (comes with Node), or pnpm/yarn if you prefer

## How to run it (step by step)

1. Open the project folder in **VS Code**.
2. Open a terminal in VS Code (`Terminal` → `New Terminal`).
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open your browser and go to:

   ```
   http://localhost:3000
   ```

That's it — the app is running.

## Demo login

On the Login page you can sign in instantly with:

- **Username / Roll:** `demo`
- **Password:** `klh123`

Or create your own account on the Sign Up page (it's saved in your browser).

## Build for production (optional)

```bash
npm run build
npm run start
```

## Project structure

```
app/
  layout.tsx        # Root layout, fonts (Outfit + Bebas Neue), metadata
  page.tsx          # Client-side "router" that switches between pages
  globals.css       # All portal styling
components/
  app-provider.tsx  # React Context (auth state + localStorage helpers)
  navbar.tsx        # Shared top navigation bar
  home-page.tsx     # Landing page (hero, stats, matches, modules)
  login-page.tsx    # Login form with role tabs
  signup-page.tsx   # Multi-field registration form
  placeholder-page.tsx # "Coming in V2" auto-redirect page
```
