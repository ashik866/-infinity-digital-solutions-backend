# Infinity Digital Solutions — Full Stack v1

## Included
- Existing cinematic frontend preserved as `public/index.html`
- Customer mobile + OTP authentication
- Admin mobile + OTP authentication (server-authorized admin number)
- Customer orders/enquiries
- Automatic Hot / Warm / Cold priority classification
- Admin dashboard with priority controls
- SQLite database for simple free/self-hosted deployment
- JWT sessions
- Rate limiting, Helmet, CORS
- WhatsApp enquiry flow preserved
- Production SMS adapter hook via `SMS_WEBHOOK_URL`

## Important OTP note
The project is fully runnable in **DEV OTP mode** for testing without paid SMS. In `OTP_MODE=dev`, the API returns the OTP in its JSON response so you can test the complete flow.

For real customers, an SMS delivery provider is required to actually send OTPs to phones. No paid SMS provider is bundled into this ZIP, because SMS delivery itself is not reliably free.

## Run locally
1. Install Node.js 20+.
2. `npm install`
3. Copy `.env.example` to `.env`.
4. Set a strong `JWT_SECRET`.
5. Keep `OTP_MODE=dev` while testing.
6. Run `npm start`.
7. Open `http://localhost:3000`.

## Deploy later
You can deploy the Node app to a compatible Node host and keep the database on persistent storage. SQLite is ideal for a simple first deployment; for multi-instance scaling, migrate the same schema to Postgres.

## Current admin
The default authorized admin phone is `8637416404`. Change `ADMIN_PHONE` in `.env` if needed.

## Frontend API
The frontend uses same-origin `/api/*` routes by default. If frontend and backend are hosted separately, define `window.INFINITY_API_URL` before the full-stack client script or replace it with your backend URL.

## Production checklist
- Change JWT_SECRET
- Use a real SMS provider and set OTP_MODE=sms
- Use HTTPS
- Use persistent DB storage / Postgres for scaling
- Configure CORS to the exact frontend origin
- Add backup/monitoring
