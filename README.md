# Bistro Boss Server

REST API backend for the Bistro Boss restaurant platform built with Express, MongoDB Atlas, JSON Web Tokens, and Stripe.

## Features
- JWT token issuance (`POST /jwt`) and route protection (`verifyToken`, `verifyAdmin`)
- Menu item CRUD (`GET/POST/PATCH/DELETE /menu`), cart endpoints (`/carts`), and user role endpoints (`/users`)
- Stripe payment intent creation (`POST /create-payment-intent`) and order confirmation (`POST /payments`)
- MongoDB aggregation pipelines for `/admin-stats` and `/order-stats`
