# SUBVAULT storefront starter

A responsive, dark futuristic storefront preview for a Ghana-focused digital products business.

## Included
- Responsive HTML/CSS/JavaScript storefront
- Product catalogue cards and category filters
- Search
- Cart drawer
- Ghana cedi presentation
- Mobile-friendly layout
- Explicit preview mode: no real payments, no false stock claims, and no product delivery

## Run locally
Open `index.html` in a modern browser. No build tools are required.

## Deploy free
1. Create a GitHub account and a new public repository named `subvault-storefront`.
2. Upload `index.html` and this README.
3. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`.
4. Save. GitHub Pages will provide a public preview URL.

Alternatively, deploy the folder to Cloudflare Pages.

## Before accepting real orders
This starter is deliberately a frontend preview, not a production checkout. Do not enable payment or claim instant delivery until all of the following are complete:

1. Register/verify the business and payment-provider account, and confirm eligibility for Ghana Mobile Money and card payments.
2. Confirm the right to resell each specific product and the destination-country/region restrictions in writing.
3. Obtain supplier API documentation or prepare a secure, auditable stock process for permitted digital codes.
4. Build a server-side backend. Never put Paystack secret keys, supplier API keys, or private credentials in browser JavaScript.
5. Create a server-side order record with a unique reference and `pending` status.
6. Verify Paystack webhook signatures server-side and verify transaction status, amount, currency and reference with Paystack before marking an order paid.
7. Make fulfilment idempotent: one verified payment must never release duplicate codes. Record supplier response and delivery status.
8. Add customer email capture, receipts, refunds, privacy notice, terms, support contact, fraud checks and appropriate tax/business compliance.
9. Test successful, failed, abandoned, delayed and duplicate payment notifications in test mode before going live.

## Product data
The visible catalogue is intentionally marked "Coming soon". Do not change it to purchasable until the product is genuinely available, legally resellable and its price/region/term are known.


## Demo cart update
The current demo build enables Netflix, Spotify and Google Play as sample cart items with test-only values of GH₵1, GH₵2 and GH₵3. These are not real selling prices or offers. Cart add/remove and subtotal are for interface testing only. Checkout remains disabled; no payments are collected and no products are delivered.
