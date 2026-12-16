# Shahroz AI Studio

Persian creative studio website with service catalog, concept portfolio, customer signup/login, order submission, admin dashboard, notification phone settings, and optional SMS delivery through Twilio.

## Deployment requirements
- Node.js 20+
- PostgreSQL database (persistent)
- Environment variables: `DATABASE_URL`, `SESSION_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`
- Optional SMS: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM`

## Start
`npm install && npm start`

The admin account is bootstrapped from server environment variables. Never put credentials in the public frontend or Git repository. The admin can change the password from the dashboard. The SMS destination phone can be changed in the dashboard; SMS sending requires Twilio credentials on the server.

This project must be deployed as a Node web service, not as static GitHub Pages, for real accounts and persistent orders.
