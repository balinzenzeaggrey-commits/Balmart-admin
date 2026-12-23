# Balmart Control Centre

A separate, responsive administration workspace for the Balmart marketplace. It connects to the existing Supabase project and does not modify the public marketplace repository.

## Deploy with Cloudflare Pages

1. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
2. Select **balinzenzeaggrey-commits/Balmart-admin** and the production branch (usually `main`).
3. Framework preset: **None**.
4. Build command: leave empty.
5. Build output directory: `/` (the repository root).
6. Save and deploy.

The site is static: `index.html`, `styles.css`, and `app.js`.

## Existing Supabase connection

The browser uses the project's public publishable key. It never uses a service-role key. Sign-in uses Supabase email/password authentication and then checks the signed-in user's row in `public.admin_users`. A user without an assigned admin role is denied access.

The initial super-admin account already present in the database is `balinzenzeaggrey@gmail.com`. Sign in with that existing account and its existing password; this project does not create or promote accounts.

## Included sections

- Overview and live counts
- Seller application review and decisions
- Private identity-document links (short-lived signed URLs)
- Listing moderation
- Customer directory and access suspension/restoration
- Staff role management
- Admin activity log
- Support inbox and replies

## Important permissions

The dashboard relies on the existing RLS policies and database RPC functions. Administrator-only sections are hidden for lower roles, and the database remains the authority for access checks. Support staff may see only sections their database policies allow. Never place a Supabase service-role or secret key in this repository.

## Notes

This is a first production-ready dashboard implementation against the current database schema. Test the full sign-in and each action using the authorised super-admin account before sharing the Cloudflare URL with other staff.
