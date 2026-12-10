# LinkedIn-style social network (MERN)

Full-stack social network inspired by LinkedIn: a React client and an Express/MongoDB API.

**Live demo:** https://linkedin-opal-seven.vercel.app

## Features
- Sign-in with Clerk
- Posts with image uploads (ImageKit), feed and user profiles
- Connections, discover page, stories and direct messages
- Background jobs and e-mail notifications (Inngest, Nodemailer)

## Tech stack
- **Client:** React, Vite, Redux Toolkit, React Router, Tailwind CSS, Clerk
- **Server:** Node.js, Express, MongoDB (Mongoose), Multer, ImageKit, Inngest, Nodemailer

## Structure
```
client/   React app
server/   Express API
```

## Run locally
```bash
cd server && npm install && npm run dev   # needs MongoDB, Clerk and ImageKit keys in .env
cd client && npm install && npm run dev
```
