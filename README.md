# New Apex CBT Portal — starter package

## Included
- `schema.sql`: database tables and student-facing RLS baseline.
- `supabase/functions/start-exam`: creates a 60-minute server-timed attempt and returns the bilingual 100-question bank without answers.
- `supabase/functions/submit-exam`: checks answers on the server and permanently saves the score.
- `public/admin.html`: single-admin sign-in and results dashboard starter.

## Important status
This is a secure backend starter, not a live hosted portal. The question bank is not yet populated with the 100 MCQs, and student registration/login UI plus photo upload UI must be connected before launch. The earlier standalone HTML CBT demo is separate and does not provide server-side security or permanent storage.

## Setup
1. Create a Supabase project.
2. Open SQL Editor and run `schema.sql`.
3. In Storage, create a **private** bucket named `student-photos`.
4. Create one Admin user in Supabase Authentication. Insert/adjust its matching `profiles` row with `role='admin'` and the required registration/name/batch/course fields. Never create a public admin signup route.
5. Add the 100 bilingual questions to `exam_questions` and matching correct options to `answer_key`. Use section counts:
   - Computer Fundamental 20
   - MS Word 20
   - MS Excel 20
   - PowerPoint 10
   - Internet 10
   - Photoshop 5
   - Tally ERP 9 15
6. Install Supabase CLI, link the project, and deploy:
   `supabase functions deploy start-exam`
   `supabase functions deploy submit-exam`
7. Set function secrets (never place service-role key in browser code):
   `supabase secrets set SUPABASE_URL=https://YOUR_PROJECT.supabase.co SUPABASE_SERVICE_ROLE_KEY=YOUR_SERVICE_ROLE_KEY`
8. Host `public/admin.html` on HTTPS. Enter only the project URL and anon/public key in the admin page.
9. Before real exams, test with dummy accounts and verify RLS, timer expiry, photo privacy, and result persistence.

## Student authentication and photo upload
For launch, use Supabase Auth identities for students and map each account to a unique `registration_id` in `profiles`. A secure registration/onboarding Edge Function should create the Auth user and profile; do not store plaintext passwords in a custom table. Upload photos to the private `student-photos` bucket and store only the object path in `profiles.photo_path`.

## Security notes
- Do not expose `answer_key` to authenticated browser users.
- Never put `SUPABASE_SERVICE_ROLE_KEY` in HTML/JavaScript.
- The included SQL intentionally has no client write policies for attempts/responses; Edge Functions perform those privileged operations.
- Add admin-only RLS policies / server-side admin checks before exposing student lists or question management.
- The submit function currently uses 1 mark per correct answer, no negative marking, and 40% pass threshold. Change these to the institute's approved rules before production.
- The submit function checks the server start time and closes attempts after 60 minutes (+15 seconds network grace). Configure a scheduled cleanup/expiry job if abandoned attempts must be auto-finalized without a student submit request.


## Project configuration added
- Project URL: `https://gcteuwtknwbszabgsclh.supabase.co`
- Public publishable key has been placed in `public/config.js`.
- Student interface: `public/student.html`
- Student provisioning Edge Function: `supabase/functions/register-student`
- Admin results API: `supabase/functions/admin-results`

## Deploy additional functions
- `supabase functions deploy register-student`
- `supabase functions deploy admin-results`

## Important integration notes
- The Student page expects a `student-login` Edge Function which is not included yet. This is intentional: registration-ID/password login must be implemented through a secure server function and should not be done with client-side password checks.
- Photo upload UI and private Storage signed-URL handling still need to be wired into the admin onboarding workflow.
- Admin dashboard currently needs to be updated to call `admin-results` rather than directly reading the protected attempts table.
- The publishable key is public by design. Never put the service-role key in `public/config.js`.
- No actual database migration or deployment has been performed in your Supabase account from this chat.
