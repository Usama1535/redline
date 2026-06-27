# Redline — deploy guide

This is the full live version of Redline: a real backend (so your Anthropic
key stays secret), a Supabase database for accounts and usage logging, email
verification, password recovery, and a "welcome back" dashboard for
signed-in users.

Budget about 10–15 minutes the first time. No coding required — just follow
the steps and paste in a few values.

## What you'll end up with
- A live URL anyone can open and run resume scans on
- Real sign-up / sign-in with email verification
- "Forgot password?" → email reset link → set a new password
- A dashboard that greets returning members with their email, member-since
  date, and their own scan/apply counts
- Visitors can also skip accounts entirely ("Continue without an account")
- A Supabase table (`events`) logging every scan/apply — who (or which
  anonymous visitor), when, and the match score — **without** storing the
  actual resume or job posting text
- A per-visitor daily scan limit so one person can't run up your whole bill

---

## 1. Create your Supabase project (database + accounts)

1. Go to supabase.com → sign up free → **New project**. Pick any name/region
   and database password, then wait ~2 minutes for it to spin up.
2. Open **SQL Editor** → **New query**, paste in the contents of
   `supabase/schema.sql` from this project, and click **Run**.
   This creates the `events` table (usage logging) with Row Level Security,
   including a policy that lets each signed-in user read their own usage
   counts for the dashboard — and nobody else's.
3. Go to **Project Settings → API**. You'll need three values:
   - **Project URL** (e.g. `https://abcd1234.supabase.co`)
   - **anon / public key** — safe to expose in frontend code
   - **service_role key** — secret, server-side only, never share this
4. Go to **Authentication → Providers** and confirm **Email** is enabled
   (on by default). Leave "Confirm email" turned ON if you want the email
   verification step described above (recommended for a public site).
5. You'll come back to **Authentication → URL Configuration** in step 5
   once you have your real live URL — that's what makes confirmation and
   password-reset emails link back to your actual site instead of failing.

## 2. Add your public Supabase values to the frontend

Open `index.html`, find this block near the top of the `<script>` tag:

```js
const SUPABASE_URL = 'https://YOUR-PROJECT-REF.supabase.co';
const SUPABASE_ANON_KEY = 'YOUR-ANON-PUBLIC-KEY';
```

Replace both with your real **Project URL** and **anon key** from step 1.
These two values are meant to be public — that's how Supabase is designed —
so it's fine that they end up visible in your shipped frontend code.

## 3. Get an Anthropic API key

Go to console.anthropic.com → **API Keys** → create one. Keep this secret —
it goes in Vercel's environment variables in step 5, never in `index.html`.

> **Cost note:** once this is live, every scan and every "apply changes"
> click spends real Anthropic API credit on your account. `DAILY_SCAN_LIMIT`
> (step 5) caps how many runs one person can do per day.

## 4. Push this project to GitHub

```bash
git init
git add .
git commit -m "Redline"
git branch -M main
git remote add origin <your-empty-github-repo-url>
git push -u origin main
```

(No git experience? Vercel also supports dragging the folder straight into
their dashboard — skip to step 5 and look for "deploy without git".)

## 5. Deploy on Vercel

1. Go to vercel.com → sign up free (you can sign up with GitHub directly).
2. **Add New → Project** → import the repo you just pushed.
3. Before deploying, open **Environment Variables** and add:

   | Name | Value |
   |---|---|
   | `ANTHROPIC_API_KEY` | your key from step 3 |
   | `SUPABASE_URL` | same Project URL from step 1 |
   | `SUPABASE_SERVICE_ROLE_KEY` | the **service_role** key from step 1 (secret!) |
   | `DAILY_SCAN_LIMIT` | optional, defaults to `15` |

4. Click **Deploy**. After a minute you'll get a live URL like
   `https://redline-yourname.vercel.app`.
5. Back in Supabase → **Authentication → URL Configuration**, set:
   - **Site URL**: your new Vercel URL
   - **Redirect URLs**: add the same URL
   This is required for email confirmation links and password-reset links to
   send people back to your live site.

That's it — share the Vercel URL with anyone.

## How the account features work

- **Sign up** sends a confirmation email (Supabase handles sending it). The
  account can't sign in until that link is clicked.
- **Sign in** is plain email + password.
- **Forgot password?** (on the sign-in form) emails a reset link. Clicking
  it opens the site already authenticated in a "choose a new password" mode
  — no separate reset page needed, it's handled in the same modal.
- **Dashboard**: once signed in, a "Welcome back" panel appears above the
  hero with the account's email, the date they joined, and how many scans/
  applies they've personally run — read directly from the database via
  Supabase's Row Level Security, so each person can only ever see their own
  numbers.
- **Anonymous use** still works via "Continue without an account" — their
  usage is tracked by a random id stored in their browser instead of a real
  account, mainly so the daily rate limit still applies fairly to them too.

## Seeing who's using it (as the site owner)

No extra building needed:

- **Supabase Dashboard → Table Editor → `events`** — every scan and apply,
  with a timestamp, the match score, and either a `user_id` (signed-in) or
  an `anon_id` (anonymous visitor).
- **Supabase Dashboard → Authentication → Users** — everyone who's signed
  up, their email, whether they've verified it, and last sign-in time.

## Updating the live site later

Any time you push a new commit to the `main` branch on GitHub, Vercel
redeploys automatically.

## Notes on cost and abuse

- Every scan and apply spends Anthropic API credit **on your account**.
  `DAILY_SCAN_LIMIT` caps how many a single signed-in user or anonymous
  visitor can run per rolling 24 hours — raise, lower, or remove it
  (`api/_lib.js`, `checkDailyLimit`) as you see fit.
- The actual resume/job-description text is never written to your database —
  only the fact that a scan happened, by whom, and the resulting score.
