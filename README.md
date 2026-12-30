# RASSID Pro

Stock, retail and wholesale sales, IMEI tracking and designed invoices for phone and accessory shops. Works offline, syncs to the owner’s phone.

![RASSID Pro](images/cover.webp)

> **This is a showcase repository.** The source code is private. This page describes the product, how it is built and what it looks like. I can walk through the code privately on request.

## The problem

Merchants reject software that dictates how they sell and how they value their stock. A phone shop sells retail and wholesale at the same time, with three customer price tiers, and most tools force one way of working, such as a fixed average-cost rule. The shop also has to keep selling when the internet is down.

## The solution

In RASSID Pro the merchant decides. The app suggests prices, costs and reminders; the merchant validates, every automation is a setting with a preview, and every change is logged. The Windows PC is the master station: it works fully offline with a local database, syncs continuously to the cloud when a connection is available, and serves a companion phone app over the shop’s Wi-Fi. RASSID Pro is available for phone and accessory shops.

## Features

- **Price tiers × channels × units**: Customer tiers A/B/C for retail and wholesale, per packaging unit, managed from a single price grid.
- **“The merchant decides” cost policy**: Cost policy per product, and a cost-decision panel when a purchase changes the cost: the merchant chooses.
- **IMEI tracking**: One record per device with full history, warranty and RMA (returns and repairs), searchable from anywhere.
- **Trade-ins & used phones**: Buy-back documents and a used-phone register with seller ID and IMEI.
- **Top-ups, vouchers & subscriptions**: Flexy/top-up wallets with reconciliation, vouchers, subscriptions and renewal reminders.
- **Barcode everywhere**: Scan in every screen, plus quick add by barcode (F8): an unknown code opens a short form, with tier prices computed by rule and IMEIs entered one by one.
- **Phone camera as backup scanner**: The phone scans like a USB scanner into whatever screen is open on the PC, with batch mode and an offline queue.
- **Offline-first, synced to the owner**: Every change is saved locally first, then synced to the cloud in seconds; the owner app shows the business in read-only mode.
- **Invoices & receipts**: Four templates (Luxe, Modern, Classic, Eco) in Arabic or French, with QR code, amount in words and balances, plus 58/80 mm thermal receipts.
- **Arabic, French & English**: Switch language at any time; Arabic uses a fully mirrored right-to-left layout.
- **Roles, audit & safety**: User roles, a full audit log, licensing and automatic daily backups.

## Built with

Flutter, Riverpod, Drift / SQLite (WAL, FTS5), Stock ledger, LAN server (shelf + WebSocket), Supabase + RLS, Ed25519 licensing, ESC/POS (Arabic raster), Windows installer.

## Measured

| Result | Value |
|---|---|
| Automated tests passing | 382 |
| Static analysis issues | 0 |
| P90 frame time on the heaviest screens (60 fps) | ≤ 16.2 ms |
| Invoice templates, A4 and A5 | 4 |
| Languages, including full RTL | 3 |
| Themes: Gold Noir and Ivory Luxe | 2 |

## Screenshots

All names and figures shown are demo data.

![Dashboard (French)](images/dashboard-fr.webp)

![Sale retail (French)](images/sale-retail-fr.webp)

![Price grid (French)](images/price-grid-fr.webp)

![Documents](images/documents.webp)

![Sale (Arabic)](images/sale-ar.webp)

## Contact

Mossadak Ammara: [portfolio](https://ammara.mossadak.workers.dev/), [LinkedIn](https://www.linkedin.com/in/mossadak-ammara-1363142ab), mossadakammara@gmail.com

Copyright (c) 2026 Mossadak Ammara. All rights reserved. See [LICENSE](LICENSE).
