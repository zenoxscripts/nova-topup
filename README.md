# NOVA TOP-UP

Mobile-friendly WePlay top-up storefront prototype with Supabase email/password authentication.

## Supabase setup

The frontend is configured with the supplied Supabase project URL and publishable key. The publishable key is designed to be used in browser code; never put a `service_role` or secret key in this file.

1. In Supabase Dashboard, open **Authentication → URL Configuration**.
2. Set **Site URL** to your deployed website URL (for local testing, use your local development URL).
3. Add your deployed website URL to **Redirect URLs** if you later enable email confirmation links.
4. In **Authentication → Providers → Email**, keep Email enabled. If email confirmation is enabled, new users must verify their email before they can log in.
5. Test registration with an email address you control.

No custom SQL table is required just to register and log in: Supabase Auth stores user accounts. The full name is saved in the user's auth metadata.

## Important prototype limitations

- Authentication is handled by Supabase, but product catalog, reviews, order requests, and the admin demo are still browser-local prototype data. They are not shared across devices and are not protected by database Row Level Security.
- The admin dashboard is a visual demo, not a secure admin role system. Do not use it to manage real customer orders.
- No live payment gateway or automatic product delivery is connected.
- Before accepting real orders/payments, build database tables with Row Level Security, server-side admin authorization, and a trusted payment provider.

## Deploy

Upload `index.html` to your static hosting provider. Keep the project URL and publishable key in the frontend; do not expose any secret/service-role keys.
