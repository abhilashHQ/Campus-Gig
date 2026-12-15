# Campus GIG

**Live:** https://campus-gig-client.vercel.app

A freelance marketplace for college students. Students pick up paid gigs posted by faculty and verified external clients, college admins approve users, gigs and payouts, and payments run through Razorpay in test mode. Full build plan in [agents.md](agents.md).

The API runs on Render's free tier, so the first request after idle can take 30 to 60 seconds while it wakes up.

![Main flow](docs/media/flow.gif)

| Landing | Register |
|---|---|
| ![Landing](docs/media/landing.png) | ![Register](docs/media/register.png) |

| Login | |
|---|---|
| ![Login](docs/media/login.png) | Full landing page: [docs/media/landing-full.png](docs/media/landing-full.png) |

## Workspaces

- `server`: Express + MongoDB + Firebase Admin + Razorpay sandbox
- `client`: React + Vite + Firebase client SDK

## Quick Start

1. Install workspace dependencies from the repo root.
2. Fill in `server/.env` and `client/.env` from the example files.
3. Start the backend with `npm run dev:server`.
4. Start the frontend with `npm run dev:client`.

## Notes

- Firebase Admin credentials are required before authenticated API routes will work.
- MongoDB, Firebase Auth, Firebase Storage, and Razorpay are not mocked in this scaffold.
- The frontend includes approval-state handling so pending users can sign in and see that their account still needs review.

