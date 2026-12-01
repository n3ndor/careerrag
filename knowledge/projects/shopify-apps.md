---
id: project-shopify-apps
title: Nasolv Shopify apps - two published App Store products
type: project
source_url: https://apps.shopify.com/partners/nagy-solution
updated: 2026-10-08
---

Nandor builds and sells his own Shopify apps under the brand **Nasolv** (from
Nagy Solution). Two are published on the Shopify App Store, both reviewed and
approved by Shopify in September 2026. These are products, not client work: he
owns the code, the hosting, the pricing and the support.

## Nasolv Accessibility Scan

Live at https://apps.shopify.com/accessibility-audit, published 14 September
2026. Product page: https://accessibility.nagysolution.com

It loads a merchant's storefront in a real browser (Playwright) and tests it
against WCAG 2.2 AA, the standard behind the European Accessibility Act, the
German BFSG and the American ADA. Every failure is reported with the element
that caused it. Findings a machine cannot decide are kept in a separate bucket
instead of being counted as passes, and scheduled re-scans email the merchant
when a page that was previously clean starts failing.

The app deliberately does not claim to make a store compliant, and adds nothing
to the storefront: no overlay, no widget, no injected script. That position is a
reaction to a competitor being fined one million dollars by the FTC in January
2025 for overclaiming. The admin interface is available in English, German,
Spanish, French and Italian.

## Nasolv Reorder

Live at https://apps.shopify.com/nasolv-reorder, published 11 September 2026.
Product page: https://reorder.nagysolution.com

It answers one question for small retailers: what to reorder, how much and the
date to order by. The interesting constraint is that Shopify's API returns only
60 days of order history, which is not enough to forecast with, so the app takes
a nightly snapshot and accumulates its own history over time. Where the sales
history is too short to forecast, it says that plainly rather than printing a
number it cannot support. It does not build purchase orders, because Shopify
ships those for free.

## In development

Four more apps are being built. None is on the App Store yet. Two connect a
Shopify store to a European marketplace so a merchant can sell there without an
ERP:

- **Kaufland connector.** Lists Shopify products on Kaufland by barcode (EAN),
  keeps stock in sync in both directions, imports Kaufland orders into Shopify and
  sends tracking numbers back. Planned for all nine Kaufland storefronts: Germany,
  Austria, Czechia, Slovakia, Poland, France, Italy, Spain and the Netherlands.
- **eMAG connector.** The same kind of sync for eMAG, the largest online
  marketplace in Romania, Hungary and Bulgaria. The app will be in Romanian and
  Hungarian, two of the languages Nandor speaks. As of September 2026 no live
  Shopify app syncs eMAG orders; the one earlier connector was withdrawn from the
  App Store.

Two more are monitoring and sync tools built around browser automation:

- **Supplier Sync.** Many suppliers only offer a website or a trade portal, with
  no CSV or API. The app signs in the way the merchant does, with Playwright,
  reads the stock the portal shows and writes it to the merchant's Shopify store
  on a separate location, so the stock the merchant counts is never overwritten.
  A run that reads something odd stops before writing instead of turning a broken
  page into "sold out". A live view over WebSockets shows the bot signing in.
  A demo exists and pilot merchants are being approached.
- **Checkout Monitor.** Runs a store's buying flow in a real browser on a
  schedule and shows what changed before a failure: theme and product changes
  and the failed run on one replayable timeline. It never completes a payment.
  The design uses Kafka as the event log, Playwright for the runs and a GraphQL
  API with subscriptions for the timeline. Status on 9 October 2026: the app
  and a single node Kafka broker are deployed, theme and product changes from a
  test store already flow into Kafka, and the browser checks are the next step.
  Nandor read the existing competition first (at least eight monitoring apps, none
  with more than 31 reviews) and wrote down that the idea still has to prove its
  one differentiator, which is showing the cause next to the failure.

## Stack and operations

Remix and TypeScript, Shopify Polaris for the admin UI, Prisma and PostgreSQL,
Playwright and axe-core for the scanning engine, Docker Compose behind Traefik
on a VPS in Germany, with Shopify handling billing and webhooks. The newest app
adds Apache Kafka (a single node broker he runs himself), which is hands-on:
it receives real webhook events at low volume and has no production consumer yet. Nandor runs
the deployments, the backups, the cron jobs and the support himself.

## What it proves

End-to-end product ownership rather than delivery against someone else's spec:
market research, App Store review, subscription billing, GDPR-relevant hosting
decisions, multi-language product copy, and operating a paid service for
merchants he has never met.

## Honest status

Both apps are new and have no reviews yet, which is normal for a recently listed
app: roughly 57 percent of the 25,000 apps on the Shopify App Store have zero
reviews. Nandor tracks each app against a fixed kill date rather than keeping
something alive out of attachment. Ask him directly for current install or
revenue numbers, they are not published here.
