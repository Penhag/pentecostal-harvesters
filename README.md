# Pentecostal Harvesters Assemblies of God — website starter

A mobile-friendly starter website and Supabase-connected member portal.

## Files
- `index.html` — public homepage, sign-in and registration UI
- `app.js` — Supabase authentication and starter dashboard
- `styles.css` — responsive royal-purple/gold design
- `config.js` — Supabase project URL and publishable key

## Before deployment
1. Open `config.js`.
2. Replace `PASTE_YOUR_SB_PUBLISHABLE_KEY_HERE` with the project's **publishable key** (`sb_publishable_...`).
3. Do not put a Supabase secret/service-role key or database password in browser files.
4. In Supabase Authentication URL Configuration, set the Site URL to your eventual Vercel domain. Add the same domain under Redirect URLs. Until deployment, email confirmation links may not return to the site.
5. In Supabase Authentication settings, choose whether email confirmation is required.

## Deploy with Vercel
Import this GitHub repository into Vercel. The project is a static site; use the repository root as the project root. No build command is required. The output directory is `.`.

## Important scope and security notes
- New signups receive the `member` role through the database trigger.
- This starter does not let a browser user assign their own role.
- Only users whose database role is `admin` or `pastor` can use the attendance/department forms, according to the SQL policies already installed.
- Creating accounts for other people, assigning pastor/admin roles, member approval workflows, finance, SMS and prayer requests require additional server-side functions, policies and testing. Do not expose a Supabase service-role key in this site.
- Test with dummy accounts before entering real church member or financial information.
