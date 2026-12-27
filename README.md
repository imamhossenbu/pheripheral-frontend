<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="Periphex screenshots">

# Periphex

**Manage, borrow and track IT devices and peripherals**

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO">
<img src="https://img.shields.io/badge/Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion">

<a href="https://pheripheral-frontend.vercel.app"><b>Live site</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/peripheral-project"><b>peripheral-project</b></a>

</div>

---

## Screenshots

<img src="docs/images/screen-1.webp" width="100%" alt="What the platform covers">

<sub>What the platform covers</sub>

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
