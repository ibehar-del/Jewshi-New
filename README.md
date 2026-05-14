# Jewshi

Jewshi is a Node.js and Express web app for prediction markets, casino-style games, messaging, store rewards, and school-community features.

## Included

- `server.js` - main backend server
- `public/` - frontend assets
- `electron/` - desktop wrapper files
- `package.json` - scripts and dependencies

## Requirements

- Node.js 18+
- npm

## Local setup

```bash
npm install
npm start
```

The app starts on `http://localhost:3000` by default.

## Environment

Create a `.env` file with the keys your deployment needs, such as:

- `PORT`
- `JWT_SECRET`
- `CLIENT_URL`
- `TURSO_DATABASE_URL`
- `TURSO_AUTH_TOKEN`
- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`
- `APPS_SCRIPT_URL`

## Notes

- `.env`, local databases, build output, and `node_modules/` are already ignored by Git.
- Review any production secrets before uploading the project to GitHub.
- Install dependencies before running the app locally.
