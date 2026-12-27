# Periphex

Periphex: web app to manage, borrow and track IT devices and peripherals, with an admin dashboard. Built with Next.js.

**Live:** https://pheripheral-frontend.vercel.app

## Features

- Browse devices, borrow or order them, and pay online
- Dashboards for admins, staff and students
- Borrow requests, bookings, fines and reviews
- Activity logs and notifications

## Tech stack

Next.js, TypeScript, Tailwind CSS, Socket.IO client, Leaflet, Recharts

## Run locally

```bash
git clone https://github.com/imamhossenbu/pheripheral-frontend.git
cd pheripheral-frontend
npm install
```

Create a `.env.local` file with your own values:

```env
NEXT_PUBLIC_API_URL=
```

Then start it:

```bash
npm run dev
```

## Related repositories

- [peripheral-project](https://github.com/imamhossenbu/peripheral-project): Backend for Periphex, an IT peripheral inventory system: device lifecycle, borrow requests, audit logs and analytics. NestJS and Prisma.
