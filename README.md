# Rajshahi College Mathematics — Vercel + Supabase

Next.js App Router website for the Department of Mathematics, Rajshahi College. The public site reads from Supabase; `/admin` uses Supabase Auth and Storage.

## Before Vercel: Supabase

1. Open **Supabase → SQL Editor**.
2. Run `SUPABASE_SCHEMA_FIX_V6.sql`. It can create the required tables, default subjects, settings row and `department-files` bucket when they are missing, and it also upgrades the existing V11-style tables.
3. In **Authentication → Users**, create your admin login.
4. Give that user admin role with this SQL (replace the email):

```sql
update auth.users
set raw_app_meta_data = coalesce(raw_app_meta_data, '{}'::jsonb) || jsonb_build_object('role','admin')
where email = 'YOUR_ADMIN_EMAIL@example.com';
```

5. Sign out and sign in again so the refreshed JWT contains the new role.

The frontend uses only the Supabase publishable key. Supabase documents publishable keys as safe for browser use when RLS is enabled; never place a secret/service-role key in frontend code.

## Environment variables

Create `.env.local` locally from `.env.example`:

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_YOUR_KEY
NEXT_PUBLIC_SUPABASE_BUCKET=department-files
```

On Vercel, add the same variables under **Project → Settings → Environment Variables** for Production and Preview as needed.

## Local check

Use Node.js 22.x. Next.js 16 requires Node.js 20.9+, and this project pins Vercel/local usage to 22.x.

```bash
npm install
npm run build
npm run dev
```

Open `http://localhost:3000` and `http://localhost:3000/admin`.

## Vercel deployment

Recommended: GitHub → Vercel. Put the **contents of this folder** at the repository root so `package.json` is in the repository root. Then:

1. Vercel **Add New → Project** → import the GitHub repository.
2. Framework: **Next.js** (auto-detected).
3. Root Directory: `.`.
4. Add the three environment variables above.
5. Node.js Version: **22.x**.
6. Deploy.

Vercel supports Next.js directly and can auto-deploy future Git pushes. The included `vercel.json` keeps the project build settings explicit.

## Supabase Auth after deploy

After the first deployment, add the production Vercel URL in your Supabase Auth URL/redirect settings as required for your Auth configuration.

## Admin

Open `https://YOUR-VERCEL-DOMAIN/admin`. Only the Auth user with `app_metadata.role = admin` should be able to publish, edit, delete and upload.

The admin uploader validates normal documents up to 50 MB and images up to 10 MB.

## Troubleshooting

**Build error:** check Vercel's Build Logs first. Missing Supabase environment variables, a wrong Root Directory, or an old Node.js version are the most likely project-specific causes.

**Website loads but shows no content:** verify the Supabase tables exist and RLS/policies were applied with the supplied SQL.

**Admin login works but publishing fails:** verify the user has `raw_app_meta_data.role = admin`, then sign out/sign back in and try again.

**File upload fails:** verify the `department-files` bucket exists and the Storage policies from the supplied SQL are active.
