# Vercel + Supabase deployment checklist

## A. Supabase

- [ ] Tables exist: `settings`, `subjects`, `notes`, `resources`, `faculty`, `notices`
- [ ] Storage bucket exists: `department-files`
- [ ] Run `SUPABASE_SCHEMA_FIX_V6.sql`
- [ ] Create the admin user in Supabase Authentication → Users
- [ ] Set `raw_app_meta_data.role = admin` for that user
- [ ] Sign out and sign in again

## B. Vercel

- [ ] GitHub repository contains the contents of this folder at its root
- [ ] Vercel Framework: Next.js
- [ ] Root Directory: `.`
- [ ] Node.js: `22.x`
- [ ] Environment variables added before deployment:

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_YOUR_KEY
NEXT_PUBLIC_SUPABASE_BUCKET=department-files
```

- [ ] Deploy
- [ ] Open `/admin`
- [ ] Test admin login
- [ ] Test adding a subject
- [ ] Test uploading a PDF
- [ ] Test publishing a notice
- [ ] Open the public homepage and confirm the new content appears

## C. After the first successful deployment

Add the production Vercel URL to Supabase Auth URL/redirect settings as required by your Auth configuration.

## D. If deployment fails

Check the Vercel Build Log first. For this project the usual causes are:

1. Missing environment variables.
2. Wrong Root Directory.
3. Node.js below 20.9; use 22.x.
4. Missing Supabase tables/bucket.
5. RLS policies not applied.
6. Admin user was created but was not given `app_metadata.role = admin`.
