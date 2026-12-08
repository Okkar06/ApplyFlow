# Setting up email forwarding and Google sign-in

Follow-up to [DEPLOYMENT.md](DEPLOYMENT.md), once the web app is live on Vercel.

Placeholders used below:

| Placeholder | Where to find it |
| --- | --- |
| `<project-ref>` | The subdomain of `VITE_SUPABASE_URL` (`https://<project-ref>.supabase.co`) |
| `<site-url>` | Your public production URL, e.g. `https://your-app.vercel.app` |

## 0. Check the Supabase Site URL

Supabase → **Authentication → URL Configuration** → **Site URL** must be your
public production URL (`<site-url>/`). Sign-up confirmation emails link there.
Don't use a URL that sits behind Vercel Deployment Protection, because new users
would hit a Vercel login page. Click **Save** after changing it.

## 1. Email forwarding (Postmark)

### 1a. Deploy the Edge Function

```sh
npm run email:deploy
```

This sets the `INGEST_WEBHOOK_SECRET` function secret (generating one into
`.env.local` if missing) and deploys `ingest-email`. Needs `SUPABASE_ACCESS_TOKEN`
and `VITE_SUPABASE_URL` in `.env.local`.

If the Supabase CLI refuses with *"Confirmation required … running in agent mode"*,
run it from your own terminal, or set `SUPABASE_YES=1` in the shell first.

Check: a `POST` to `https://<project-ref>.supabase.co/functions/v1/ingest-email`
without the secret should return **403**.

### 1b. Connect Postmark

1. Sign up at postmarkapp.com and create a **Server**.
2. Open its **Default Inbound Stream** and note the inbound address
   (e.g. `abc123@inbound.postmarkapp.com`).
3. Print the webhook URL locally. It contains the secret, so don't paste it into
   chats, issues or commits:

   ```powershell
   node -e "process.loadEnvFile('.env.local');const r=process.env.VITE_SUPABASE_URL.match(/https:\/\/([a-z0-9]+)/)[1];console.log('https://postmark:'+process.env.INGEST_WEBHOOK_SECRET+'@'+r+'.supabase.co/functions/v1/ingest-email')"
   ```

4. Paste it into **Inbound Stream → Settings → Webhook URL** and save.

### 1c. Tell the web app the address

1. Vercel → Project → **Settings → Environment Variables**: add
   `VITE_EMAIL_INGEST_ADDRESS` = the Postmark inbound address.
2. **Redeploy**. Vite only picks up variables at build time.

### 1d. Test

1. Sign in on the live site and open the email forwarding setup page.
2. Create a forwarding token.
3. Forward a job email to the address shown. It should appear in the email
   review inbox.

## 2. Google sign-in

### 2a. Google Cloud Console (console.cloud.google.com)

1. Create a project, or pick an existing one.
2. **APIs & Services → OAuth consent screen**
   - User type: **External**
   - App name, support email, developer email
   - Authorized domains: `supabase.co`, `vercel.app` (plus your custom domain if any)
   - While in **Testing**, add yourself as a test user. Click **Publish app**
     when anyone should be able to sign in.
3. **APIs & Services → Credentials → Create credentials → OAuth client ID**
   - Application type: **Web application**
   - Authorized JavaScript origins: `<site-url>` and `http://localhost:5173`
   - Authorized redirect URIs: `https://<project-ref>.supabase.co/auth/v1/callback`
   - Create, then copy the **Client ID** and **Client secret**.

### 2b. Supabase

Supabase → **Authentication → Sign In / Providers → Google**: enable it, paste the
Client ID and Client secret, and save.

The client secret lives only in Supabase. Don't add it to Vercel, `.env` files or
the repo.

### 2c. Test

Open `<site-url>`, click **Continue with Google**, and you should land back in the
app signed in.

| Problem | Fix |
| --- | --- |
| `redirect_uri_mismatch` | The redirect URI in 2a step 3 must match the Supabase callback exactly. |
| "Access blocked: app not verified" / not a test user | Add the account as a test user, or publish the consent screen. |
| Lands on the wrong site after sign-in | Check the Site URL and Redirect URLs in step 0. |

## Secrets checklist

| Secret | Lives in | Never in |
| --- | --- | --- |
| `SUPABASE_ACCESS_TOKEN` | `.env.local` | Vercel, repo |
| `INGEST_WEBHOOK_SECRET` | `.env.local`, Supabase function secrets, Postmark webhook URL | Vercel, repo |
| Google OAuth client secret | Supabase Google provider | Vercel, repo |
| `VITE_*` values | Vercel env vars (public, browser-safe) | — |
