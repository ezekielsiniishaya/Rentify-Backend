# Rentify backend

The Express API for Rentify, a lodge booking platform for students and landlords. It handles lodge listings and searches, tenant and landlord accounts, and feedback. It uses Supabase for PostgreSQL and Cloudinary for listing images.

[Frontend demo](https://ezekielsiniishaya.github.io/Rentify-Frontend/) · [Frontend code](https://github.com/ezekielsiniishaya/Rentify-Frontend)

## My contribution

I led development for the team and wrote most of the frontend and backend. The API supports the browser interface for both students and landlords.

## Repository structure

- `server.js` starts the Express server and mounts the routes.
- `routes/` contains lodge, tenant, landlord, feedback, and admin routes.
- `config/`, `middlewares/`, and `utils/` contain service configuration and shared backend code.

## Run locally

Install dependencies with `npm ci`. For a local run, configure a Supabase project with the tables used by the API, plus a Cloudinary account for listing images. Set these in the server environment:

```dotenv
SUPABASE_URL=
SUPABASE_KEY=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
PORT=3000
```

Run `npm start` to start the API or `npm run dev` to run it with Nodemon. The public demo is the frontend. Its account and listing actions need a configured API and database.
