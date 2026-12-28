# HAVANNA — deployable starter

A Next.js 14 + Supabase social-task earning platform. Includes email/password auth, referral attribution, activation payment reference submission, locked activation gate, task proof submission, wallet, package-specific withdrawal minimums, and admin review RPCs.

## 1. Create Supabase project
1. Create a project at https://supabase.com.
2. Open **SQL Editor** and run `supabase/schema.sql`.
3. In **Authentication → URL Configuration**, set Site URL to your Vercel URL and add redirect URLs for your Vercel URL plus `http://localhost:3000/**`.
4. In **Project Settings → API**, copy Project URL and anon/public key.

## 2. Configure locally
```bash
cp .env.example .env.local
# Fill NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY
npm install
npm run dev
```

## 3. Create the first administrator
Register your own account through the app and confirm its email. In Supabase SQL Editor, run:
```sql
update public.profiles set is_admin = true where email = 'YOUR_ADMIN_EMAIL';
```
Never expose a service-role key in browser code. Admin status must only be granted from trusted Supabase SQL/dashboard.

## 4. Deploy to Vercel
1. Push this project to a private GitHub repository.
2. Import the repository at https://vercel.com/new.
3. Add the two environment variables from `.env.local` in Vercel project settings.
4. Deploy. Vercel assigns a free `*.vercel.app` URL.
5. Add that URL as Supabase Site URL and an allowed redirect URL. Set `NEXT_PUBLIC_SITE_URL` in Vercel if you want referral links to display your exact domain (the referral page currently falls back to a placeholder until set).

## 5. Operations
- Users register, verify email, log in, choose a package and submit a bank transfer reference. Their account remains locked while activation is pending or rejected.
- Admin opens `/admin`, approves/rejects activation payments, approves task submissions, creates tasks and reviews withdrawals.
- A qualifying referral is credited exactly once inside the activation approval transaction.
- Withdrawal minimum is enforced in the database RPC: Gold ₦10,000; Classic ₦20,000. Amount is reserved from available wallet balance when requested. Rejected requests are refunded. Marking paid is an administrative record and does not initiate a bank transfer.

## Important production checklist
- Configure SMTP/custom email provider in Supabase for reliable confirmation emails.
- Add a support contact and privacy/terms pages before public launch.
- Review local laws, advertising/earning claims, tax and consumer-protection requirements.
- Use a real bank statement/transfer verification process before admin approval. This app intentionally does not claim to verify OPay payments or initiate transfers automatically.
- Before launch, test signup, email confirmation, activation pending/rejection/approval, referral credit, duplicate payment reference, task approval, withdrawal reservation/refund, and unauthorized admin access in a staging project.
- The starter uses Supabase RLS and SECURITY DEFINER RPCs for privileged wallet mutations. Have a security engineer review it before handling real money. Add rate limits, audit logging, stronger admin MFA, identity verification and backup/incident procedures.
