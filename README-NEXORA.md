# NEXORA

Responsive static frontend for the NEXORA AI Studio and digital marketplace.

## Deploy
Import this repository into Vercel and set the project root to the repository root. The site uses `index.html`, `assets/`, and `vercel.json`.

## Connected services
The public catalogue and enquiry form call the existing Supabase Edge Function configured in `assets/config.js`. Only the Supabase publishable key is present in browser code. Never put service-role keys, payment secrets, or webhook secrets in frontend files.

## Important limitations
This frontend does not implement verified payment webhooks, automatic paid-download fulfillment, or a complete product/order administration backend. Those must be implemented and tested server-side before accepting automated payments or selling downloads.
