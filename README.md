# NobleBid: online auction web app (Next.js PWA)

![NobleBid online auction app](public/og-image.png)

NobleBid is an online auction web app where members bid and sell, with real-time bidding on live auctions. It is a progressive web app built with Next.js 16, React 19, TypeScript and Tailwind CSS 4, and it installs on Android, iOS and desktop.

![Next.js 16](https://img.shields.io/badge/Next.js-16-black) ![React 19](https://img.shields.io/badge/React-19-61dafb) ![TypeScript](https://img.shields.io/badge/TypeScript-typed-3178c6) ![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8) ![PWA](https://img.shields.io/badge/PWA-installable-5a0fc8)

## Live links

| What | Link |
|---|---|
| Auction app (this repo) | https://bidsapp.shubsale.in |
| Marketing website | https://noblebids.shubsale.in |
| Backend API repo | https://github.com/sale-shubham/bids-api |
| Marketing website repo | https://github.com/sale-shubham/bids-website |

This repo is the app only. The landing page, About, How it works and Contact pages live in the `bids-website` repo.

## Features

**Browse and bid**
- Browse auctions with filters, categories and category attributes, a sold archive and a leaderboard.
- Place bids from the auction page. Bids, auction extensions and auction end update live over WebSocket, with an outbid toast.
- Watchlist, follow a seller, and saved searches that notify you when a new auction matches.
- Refundable bid deposits on auctions that require them.

**Selling**
- One member account both buys and sells. List auctions, manage sales, and see seller and per-auction analytics.
- Public lot Q&A: members ask a question, the seller answers or hides it.
- Paid promotion (featured listings) with a Promoted badge and strip.

**Payments and checkout**
- Winner checkout with purchases, sales, shipping, confirmation and disputes.
- Razorpay payments for checkout and seller commissions.
- Seller payout account setup.
- GST invoices and billing details.
- Referral codes and credits.

**Notifications and PWA**
- In-app notifications with per-type Email and Push switches.
- Web Push for outbid, won, sold, ending soon, unsold and commission events.
- Installable PWA with a service worker, manifest, icons and iOS splash screens.

**Trust and safety**
- Seller ratings and reviews (winner only, one reply from the seller).
- Report dialog and admin moderation queue.
- Unpaid-purchase strikes with second-chance offers.
- Admin shill-bid risk queue.

**Admin dashboard**
- SUPER_ADMIN area at `/admin` for members, auctions, commissions, payments, sales, reviews, reports, risk, invoices and marketplace settings.

SEO covers the public pages (`/auctions`, auction detail, `/sold`, `/leaderboard`, seller pages) with metadata, sitemap, robots and JSON-LD. See [readme/flows/seo.md](readme/flows/seo.md).

## Tech stack

| Area | Tools |
|---|---|
| Framework | Next.js 16 (App Router, SSR), React 19, TypeScript |
| Styling | Tailwind CSS 4, Radix UI, shadcn-style components, next-themes (dark mode), lucide-react |
| Data and state | TanStack Query, zustand, axios |
| Forms and validation | react-hook-form, zod |
| Auth | httpOnly cookie JWT, verified at the edge with jose |
| Payments | Razorpay Checkout |
| Charts | recharts |
| Unit tests | Vitest, Testing Library |
| End-to-end tests | Playwright (separate `e2e/` project) |
| Hosting | AWS Amplify (Next.js SSR) |

## Architecture

The app is a Next.js App Router project. Public pages that need SEO are server components; interactive parts are client components inside route-group layouts. Every page renders inside one app shell (sidebar on desktop, bottom nav on phones). The API sets httpOnly auth cookies, and `src/proxy.ts` gates routes by role. Server data goes through TanStack Query, and the live WebSocket writes bid events into its cache.

Full write-up: [readme/ARCHITECTURE.md](readme/ARCHITECTURE.md). File layout: [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md).

## Getting started

Requirements: Node 24 (see `.nvmrc`) and the [bids-api](https://github.com/sale-shubham/bids-api) backend running on port 4000.

```bash
git clone https://github.com/sale-shubham/bids-app.git
cd bids-app
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3002
```

Environment variables (names only, see `.env.example`): `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_WEBSITE_URL`, `NEXT_PUBLIC_IMAGE_ORIGINS`, `NEXT_PUBLIC_UPLOADS_BASE_URL`, `JWT_SECRET`. `JWT_SECRET` must equal the API's `JWT_SECRET`, or every login cookie is rejected. Details: [readme/flows/deployment.md](readme/flows/deployment.md).

### Demo data

Demo members and auctions come from the [bids-api](https://github.com/sale-shubham/bids-api) repo. Run `npm run seed:demo` there for the full data set, or `npm run seed:demo:live` to add fresh live and upcoming auctions when the old ones have expired. Demo images are served from `https://picsum.photos`, so keep that origin in `NEXT_PUBLIC_IMAGE_ORIGINS` (`.env.example` includes it).

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Dev server on port 3002 |
| `npm run lint` | ESLint, zero warnings allowed |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Vitest unit tests |
| `npm run test:watch` | Vitest in watch mode |
| `npm run test:coverage` | Vitest with coverage |
| `npm run check` | lint + typecheck + test |

Production builds run in CI and on AWS Amplify, not locally.

## Testing

Run `npm run check` before opening a pull request. Browser end-to-end tests use Playwright against a local stack: see [e2e/README.md](e2e/README.md). Unit test conventions: [readme/methods/testing.md](readme/methods/testing.md).

## Deployment

The app deploys to AWS Amplify Hosting (Next.js SSR, build spec in `amplify.yml`). CI runs `npm run check` and a build on pull requests. Hosts, environment variables and domain setup: [readme/flows/deployment.md](readme/flows/deployment.md).

## Documentation

**Flows** (`readme/flows/`)

[admin](readme/flows/admin.md), [analytics](readme/flows/analytics.md), [auctions](readme/flows/auctions.md), [auth](readme/flows/auth.md), [bidding](readme/flows/bidding.md), [categories](readme/flows/categories.md), [checkout](readme/flows/checkout.md), [deployment](readme/flows/deployment.md), [deposits](readme/flows/deposits.md), [featured](readme/flows/featured.md), [follows](readme/flows/follows.md), [invoices](readme/flows/invoices.md), [notification-preferences](readme/flows/notification-preferences.md), [payments](readme/flows/payments.md), [payouts](readme/flows/payouts.md), [push-notifications](readme/flows/push-notifications.md), [pwa](readme/flows/pwa.md), [questions](readme/flows/questions.md), [referrals](readme/flows/referrals.md), [reports](readme/flows/reports.md), [reviews](readme/flows/reviews.md), [risk](readme/flows/risk.md), [saved-searches](readme/flows/saved-searches.md), [seo](readme/flows/seo.md), [strikes](readme/flows/strikes.md), [watchlist](readme/flows/watchlist.md), [websocket](readme/flows/websocket.md)

**Methods** (`readme/methods/`)

[admin-pages](readme/methods/admin-pages.md), [api-client](readme/methods/api-client.md), [hooks](readme/methods/hooks.md), [stores](readme/methods/stores.md), [testing](readme/methods/testing.md), [zod-validation](readme/methods/zod-validation.md)

**UI and theming**

[components](readme/ui/components.md), [layout](readme/ui/layout.md), [tokens](readme/theming/tokens.md), [dark-mode](readme/theming/dark-mode.md)

**Guides** (`docs/`)

[CONFIRM_DIALOG](docs/CONFIRM_DIALOG.md), [CONTAINER_QUERIES](docs/CONTAINER_QUERIES.md), [CRUD_PATTERN](docs/CRUD_PATTERN.md), [DOC_SYNC](docs/DOC_SYNC.md), [GUIDELINES](docs/GUIDELINES.md), [PAGINATION](docs/PAGINATION.md)
