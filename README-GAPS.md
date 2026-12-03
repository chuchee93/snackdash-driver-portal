# SnackDash Driver Portal — browser build v1

Public static page talking directly to Firebase. No middle server, no Admin SDK,
no service-account key. Live at GitHub Pages (see parent report for the URL).

## Files
- `index.html` — the whole portal (login/PIN/Face ID, orders, navigator, scanner, menu, tax/PDF, expenses, blacklist, purge)
- `logo.png` — SnackDash logo (home-screen icon)
- `manifest.webmanifest` — home-screen web app manifest
- `SPEC-v52-parity.md` — the behavior spec this was built from

## Spec §14 gaps — how each was resolved
1. **Shopping-status enum** — built as `checking_out` / `paid` (the two observed
   values). "All items scanned" flips to `checking_out`; "I've paid" sets `paid`.
2. **Delivery-step strings** — `arrived_at_store` / `shopping` / `paid` / `on_the_way`.
   Buttons use `arrived_at_store` and `paid` (the two named in the spec).
3. **`deliverorder`** — NOT re-implemented. Semantics/args unknown in the observed
   record; `completeorder` covers delivery completion. Flag for nick/coordinator.
4. **Drop-off photo storage** — RTDB data URL (tuck-away method, nick-approved
   2026-12-02 ~19:08 ET after declining Blaze): the downscaled JPEG
   (1280 px / q0.70, hard cap 350 KB) is stored as `deliveryPhotoDataUrl` on
   the live order + history record. NO Firebase Storage anywhere, no Blaze
   dependency. Tax PDF embeds the photo from the data URL (jsPDF addImage).
   Customer portal showProof reads `deliveryPhotoDataUrl` first, then the
   legacy `deliveryPhotoUrl` / `dropoffPhotoUrl` fallbacks.
   **Load-breaker fixed in this same deploy (found by the self-test):** the
   page declared a top-level `var history` inside a `"use strict"` block,
   which throws in the browser (`window.history` is getter-only) and killed
   the whole state/listeners script — login worked but no order ever loaded.
   Renamed to `taxHistory` (3 sites); the live page was broken this way
   since the v1 build (commit 6ca05ea). Self-test is 46/46 after the fix.
5. **Purge form** — "Purge now" button only. The auto on-open purge was unconfirmed
   in v52, so it was not built.
6. **`setavailability` vs `setstatus`** — only `setstatus` behavior built (status +
   availability boolean synced). `setavailability` treated as dead.
7. **`getmapconfig` / `savemapboxtoken`** — not built. Token is hardcoded exactly
   like the customer page; `/snackdash-config` is never read.
8. **Geocode guard** — built: the navigator never plants a customer pin or draws a
   route when the exact house can't be found (no silent Walmart→Walmart stub).
9. **PIN details** — 4–6 digit PIN, change/remove in Account, forgotten PIN = use
   password (no lockout — none recorded).
10. **"Payment confirmed" wording** — customer wording lives on the customer page;
    driver side records `paymentConfirmed` + timestamp only.
11. **Chat read receipts / typing timeout** — stub only; 5 s typing timeout proposed
    in the spec, not built (no chat UI).
12. **Polling vs listeners** — RTDB `on("value")` listeners on the seven nodes
    (state, history, expenses, menu, added-items, blacklist, driver-private).
13. **SD-VMQYDC** — live baseline at build time: no orders, offline. Not assumed.
14. **PDF file itself** — generated with jsPDF 4.2.1 and verified as a real file in
    the emulator test (see test notes below); iPhone Save to Files via
    `navigator.share({files})` with download fallback.

## Deliberate behavior change from v52
- Compass + voice settings persist across reload in localStorage
  (`snackdash-driver-settings`). The app portal loses them — that bug is NOT copied.

## What was NOT built (per spec)
500-ft gating, offline save, 5-min cancel window, fake-order flag, live chat UI,
any sign-up / create-account path.

## Blockers / pending (nick's call)
1. **Rules v5 is LIVE** (published 2026-12-02 ~19:04 ET — driver UID carve-outs
   + contactNumber public read). The page is coded against v5.
2. **Photo storage: RESOLVED — no bucket needed.** Tuck-away data-URL method
   (see gap 4 above) replaces the Storage design; Blaze declined by nick.
   Live photo flow still needs his phone test (photo → complete → customer
   proof → tax PDF with the photo embedded).
3. **Live login on nick's phone** — his password lives only in his iOS Passwords;
   nobody else can test the real-password sign-in.
4. **UPC source** — the 209 verified UPCs are baked into the page from
   `~/workspace/split-work/snackdash-driver-menu-sync/upc-merged.json`. If the
   menu changes, re-run the injection step (or teach in-store).

## Secrets note
The Firebase apiKey and Mapbox token are hardcoded in `index.html`, exactly like
the customer page (v48 pattern). They were injected by a build script that read
them from the staged customer page — they are never printed in any report.
