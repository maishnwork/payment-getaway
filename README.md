# SHO1 TECH Payment Gateway

EPS-style manual bKash / Nagad payment gateway UI — single-file source, easy to add to any site.

## Files
- `index.html` — complete gateway (selection page, Connecting page, bKash/Nagad payment pages, Support / FAQ / Offers / Login cards). All logos/images are embedded, no extra assets needed.

## How to add
1. Copy `index.html` to your site as the payment page (e.g. `pay.html`), or embed it in an iframe.
2. Before redirecting the buyer here, save buyer info if your backend needs it.
3. Wire the Confirm step to your backend: on confirmation-card Confirm, send `{ method, trxId, amount }` to your server / database and only show success after the backend confirms. The preview currently shows a toast only — no network call.
4. Change merchant number / amount / MID in the file: search for `01911750545`, `199`, and `SHO1TECH9526`.

## Notes
- Manual Send Money flow: buyer sends money, enters TrxID, admin verifies.
- bKash terms: https://www.bkash.com/en/page/terms-and-conditions
- Nagad terms: https://nagad.com.bd/terms-of-use
