# Bistro Boss Server

REST API backend for the Bistro Boss restaurant platform built with Express, MongoDB Atlas, JSON Web Tokens, and Stripe.

## Features
- JWT token issuance (`POST /jwt`) and route protection (`verifyToken`, `verifyAdmin`)
- Menu item CRUD (`GET/POST/PATCH/DELETE /menu`), cart endpoints (`/carts`), and user role endpoints (`/users`)
- Stripe payment intent creation (`POST /create-payment-intent`) and order confirmation (`POST /payments`)
- MongoDB aggregation pipelines for `/admin-stats` and `/order-stats`

## Environment Variables
- `DB_USER` — MongoDB Atlas username
- `DB_PASS` — MongoDB Atlas password
- `ACCESS_TOKEN` — Secret used to sign and verify JWT tokens
- `PAYMENT_SECRET` — Stripe secret API key
- `PORT` — Server listening port (defaults to `5000`)

## Deployment
Includes `vercel.json` routing all endpoints through `./index.js` using `@vercel/node`.

## Run Locally
```bash
npm install
npm start
```
