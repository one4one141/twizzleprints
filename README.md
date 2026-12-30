# TwizzlePrints shop starter

A responsive demo storefront for a small 3D printing business, with:
- Product shop, category filter and search
- Basket and PayPal.Me checkout handoff (demo)
- Custom print request form
- Admin dashboard for products, shop settings and quote requests
- Demo products and local browser persistence (localStorage)
- GitHub Pages-ready static site

## Run locally
Open `index.html` in a browser, or serve the folder with a local static server. Demo admin is at `admin.html`.

## Important before going live
This starter is a frontend demo. **Admin login, shared database, secure customer file storage and real order processing are not active yet.** localStorage is only on the visitor's browser and is not a secure or shared backend. Do not use this demo to collect real customer information or files.

## Recommended production setup: GitHub Pages + Supabase + PayPal
1. Create a Supabase project.
2. Add tables for `products`, `print_requests`, `orders`, and `shop_settings`.
3. Enable Supabase Auth and restrict admin access to your own account.
4. Add Row Level Security policies: public can read published products; only authenticated admin can insert/update/delete products; customers can submit print requests but only admin can view them.
5. Use a private Supabase Storage bucket for uploaded model files. Validate file types and size on a server-side function; never trust the browser's file extension alone.
6. Replace the demo localStorage functions in `app.js` with Supabase queries and authenticated upload handling.
7. For PayPal, use hosted PayPal.Me links for a simple quote payment, or PayPal Checkout with server-side order creation/capture (Supabase Edge Function or another backend). Never put PayPal secret credentials in frontend code.
8. Add privacy policy, terms, shipping/returns, contact details, age/safety notices and UK business information before launch.
9. Test mobile, accessibility, payment flow, email notifications and backup/export.

## Deploy to GitHub Pages
- Push the contents of this folder to a GitHub repository.
- In repository Settings → Pages, choose deploy from branch and select the root folder.
- Your site will be published at the GitHub Pages URL.
- For a custom domain, configure DNS and GitHub Pages custom domain settings.

## Brand
TwizzlePrints — “Little toys. Big smiles.”
Logo in `assets/logo.svg`; edit or replace as desired.
