<p align="center">
  <img src="images/logo.png" alt="DownTheHall logo" width="320">
</p>

# DownTheHall

**A campus-only marketplace where verified students buy, sell, trade, sublease and get event tickets.**

[downthehall.app](https://downthehall.app) | [App Store](https://apps.apple.com/us/app/downthehall-campus-market/id6792378169) | [Google Play](https://play.google.com/store/apps/details?id=com.texsic.dormdeal)

<p align="center">
  <img src="images/browse.png" alt="Browse tab with search, a For you row, trending listings and category filters" width="220">
  <img src="images/draft-from-photo.png" alt="Sell screen with the Draft from photo button filling in title and description" width="220">
  <img src="images/post-details.png" alt="Post form with category, price, condition, trade toggle and pickup location" width="220">
</p>

Students trade through group chats and marketplaces full of strangers, and paying up front is a common way to get scammed. DownTheHall limits each marketplace to verified students at one university and holds payment until the buyer confirms the item at the meetup. Live at Penn State University Park.

## Features
- **Verified students only:** sign in with a university email code; each account is scoped to its school.
- **Fast listings:** take a photo and AI drafts the title, description, category and price.
- **Safe payments:** Stripe checkout authorizes the card and captures only after the buyer confirms; sellers are paid through Stripe Connect.
- **More than goods:** trades, subleases, and campus events with tickets, waitlists and QR passes.
- **Trust and safety:** automated photo and text moderation, reports and blocking with a human review queue, and ratings tied to completed orders.

## Stack
| Layer | Technology |
|---|---|
| Mobile app | React Native, Expo, Expo Router, TypeScript |
| Backend | Supabase: Postgres with row-level security, Edge Functions (Deno), Storage, cron workers |
| Payments | Stripe Checkout (manual capture), Stripe Connect payouts |
| AI and moderation | Server-side vision model for listing drafts, image moderation API |
| Release | EAS Build |

## Engineering highlights
- **Security.** Row-level security on every public table, sign-up that fails closed on unknown email domains, and payment and moderation keys kept on the server.
- **Payments.** Manual-capture checkout with recovery of expired authorizations and server-side refunds and disputes.
- **Tested.** 724 pgTAP database tests and 82 Deno backend tests.

## My role
Designed, built and shipped by Mohammad Abu Shariha: product, mobile app, database and backend, payments, moderation and store releases. Source is private; happy to walk through it in an interview.
