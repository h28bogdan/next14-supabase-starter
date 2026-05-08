# Next.js 14 + Supabase Starter

A clean, production-ready starter template.

## Stack
- **Next.js 14** (App Router, TypeScript)
- **Tailwind CSS v3** + **shadcn/ui**
- **Supabase** (auth + PostgreSQL + Realtime) via SSR
- **Vitest** + **React Testing Library**

## Getting Started

1. Clone or use this template
2. `npm install`
3. Copy `.env.local.example` to `.env.local` and fill in your Supabase credentials
4. `npm run dev`

## Environment Variables

```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

## Scripts

```
npm run dev       # Start dev server
npm run build     # Production build
npm run test      # Run tests in watch mode
npm run test:run  # Run tests once
```
