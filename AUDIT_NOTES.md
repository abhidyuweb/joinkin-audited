# Kin MVP Audit Notes

This repo has been hardened from the Lovable scaffold into a safer MVP baseline.

## Changes made

- Removed committed `.env` and added `.env.example`.
- Added waitlist capture on the landing page.
- Added `waitlist_signups` table with insert-only public RLS.
- Removed public authenticated profile visibility; users can now only read their own profile.
- Ensured the private `kin-documents` storage bucket is created by migration.
- Added storage file type and size limits at the bucket level.
- Added client-side document validation and safe storage filenames.
- Added upload rollback if DB insert fails after storage upload.
- Added delete confirmation for documents.
- Changed Google auth to standard Supabase OAuth instead of Lovable cloud auth wrapper.
- Increased password minimum to 8 characters in signup UI.
- Added notifications dropdown and mark-read action.
- Added database trigger to create notifications for other family members when updates are created.
- Rewrote landing page positioning away from pricing-first and toward caregiver pain/validation.

## Verified locally

- `npm install` completed.
- `npm run build` passes.
- `npm run lint` passes with 6 shadcn fast-refresh warnings from generated UI primitives only.

## Not production-complete yet

No serious engineer should claim this is perfect. Before handling real medical/caregiver data at scale, still do:

1. Manual QA across signup, login, password reset, Google OAuth, document upload/download/delete, and all CRUD screens.
2. Supabase Auth URL configuration in dashboard.
3. Google OAuth provider configuration in Supabase.
4. Real invite flow with expiring tokens instead of manually adding members.
5. Server-side AI assistant through an Edge Function or API route. Do not expose OpenAI/Claude keys in client code.
6. Rate limiting for waitlist/auth-sensitive endpoints.
7. Proper privacy policy, terms, and medical disclaimer.
8. Backups and monitoring.
9. Error reporting and analytics.
10. Real user interviews before more feature bloat.

## Deployment checklist

1. Add env vars in Vercel/Lovable:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_PUBLISHABLE_KEY`
2. Apply Supabase migrations.
3. In Supabase Auth, enable Email and Google.
4. Add site URL and redirect URLs:
   - `https://yourdomain.com`
   - `https://yourdomain.com/dashboard`
   - `https://yourdomain.com/reset-password`
5. Deploy.
6. Test with two separate real accounts.
