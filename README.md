# Sagar Mishra

Full stack engineer working in Python, Flask, and MySQL. Since 2023 I've been the only engineer at [Jaey](https://www.jaey.in), a D2C fashion brand in Mumbai, and I own its system end to end: storefront, payments, accounting, inventory, and the servers underneath. It's 980 routes, 210 database tables, and 15+ integrations.

## Work

My day-to-day code lives in the company's private repositories ([5,000+ contributions since July 2023](https://github.com/SagarMishra-jaey) on my work account), so here's what I built there:

- **Payments.** Migrated from Razorpay to Cashfree with both gateways running side by side behind a switch, then added one-click checkout and a circuit breaker that falls back to Razorpay during a Cashfree outage. Webhooks and refunds are safe to retry: deduplication on the gateway's payment ID, and refund IDs reused as idempotency keys. Coupons and Buy X Get Y offers are priced by one rule across the cart, every checkout, and staff orders.
- **Money and accounting.** A wallet and gift cards built on expiring credit lots, with row-locked spends and a balance computed from the lots. GST invoicing with sequential numbering under concurrent workers, credit notes, and the exports the books are kept in.
- **Orders and operations.** The order and item status timeline, an audited status-reversal tool, Blue Dart shipping with returns and exchanges, and a barcode/QR inventory system with a Windows label-printing app (code signing, auto-update, CI releases).
- **Platform.** Exports and notifications run on workers on a second server with a MySQL read replica, draining a job queue built in the main database (`SKIP LOCKED` claims, leases, backoff); less frequent polling then cut the workers' database statements by 93%. Production MySQL upgraded from 8.0 to 8.4 with about six seconds of downtime. Nightly backups with a passed restore drill, and a watchdog that restarts or redeploys on failed health checks. CI in GitHub Actions checks every push and blocks a deploy if it fails: lint, secret scanning, template and route checks, hash-locked installs, schema checks on a throwaway MySQL, and unit tests from a suite of 890+.
- **Performance.** Per-request query counting, then batching: admin order lists went from as many as 2,136 queries a page to 14, and a returns page that used to time out now loads in under 400 ms. Reference data is cached in Redis, shared by each server's workers and dropped on any write.
- **Storefront.** A redesign on a new design system (home and fabric pages), a made-to-measure flow, and side-cart checkout with OTP login.
- **Messaging and analytics.** WhatsApp and email updates across the order stages, abandoned-checkout recovery, sales funnel dashboards, server-side Meta events, and marketing attribution on each order.

## How I work

Risky changes get a written plan and a rehearsal on a copy of production first, and a runbook with scripted checks afterwards; the MySQL upgrade and the server move both went that way. Requests come to me straight from the founders and the teams, and I see each one through to production. I use AI coding agents every day.

[LinkedIn](https://www.linkedin.com/in/sagar-mishra-developer) · sagarmishra.code@gmail.com
