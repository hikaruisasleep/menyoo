# menyoo

A Node.js / Express REST API backend for managing vendors and menu items, with MongoDB persistence and JWT authentication.

## Tech Stack

- **Runtime & Framework:** Node.js (ESM), Express
- **Database:** MongoDB via Mongoose
- **Auth:** `jsonwebtoken`, `bcrypt`

## Endpoints

- **Public:** `/public/items`, `/public/vendors`
- **Private (JWT-protected):** `/private/items`, `/private/vendors`, `/private/admin/*`

## Running

```bash
cd backend
npm install
npm run dev
```
