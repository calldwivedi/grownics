# Grownics — coming soon and enquiry portal

Vercel-ready, dependency-free HTML/CSS/JavaScript + Node.js serverless functions. The supplied Grownics logo is included. The public site collects name, email, phone, enquiry and consent. The admin portal requires a server-verified user ID and password, displays a paginated inbox (25 enquiries per page), supports email/telephone links, and shows the total count.

## 1. Add persistent storage

In your Vercel dashboard, select the existing Grownics project. Install the **Upstash for Redis** Marketplace integration and connect a database. Use a dedicated persistent instance; do not enable an eviction policy that could remove enquiries. The application supports either environment-variable naming convention below. Confirm the write-capable token (not a read-only token) is present.

- `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`, OR
- `KV_REST_API_URL` and `KV_REST_API_TOKEN`.

Alternatively, create a database directly in Upstash and enter the REST URL and token in Vercel yourself. Do not commit them to Git.

## 2. Configure admin credentials

Vercel → existing Grownics project → Settings → Environment Variables:

| Name | Value |
|---|---|
| ADMIN_USER | admin (or your preferred ID) |
| ADMIN_PASSWORD | Your own strong unique password, 12+ characters (recommended 20+) |

Add values for Production and Preview as needed. For preview testing, prefer a separate database and password. Passwords and tokens belong in Vercel's server environment, not client-side JS. No working password ships with this code. Changing the password does not automatically expire earlier sessions; sessions expire in eight hours and can be revoked by deleting keys prefixed `grownics:v1:session:` in your dedicated Redis database.

## 3. Deploy

Back up your existing Grownics project first. If connected to GitHub, commit this project's **contents** to the existing linked repo/branch, replacing the coming-soon implementation as appropriate. Set project Framework Preset to **Other** (not Next.js), root directory to this project, and ensure no previous build or output settings override `vercel.json`. The static output directory is `public`; the root `api` directory contains serverless functions.

Or from a terminal inside this folder:

```bash
npx vercel login
npx vercel link
npx vercel
```

Select the existing Grownics project when linking. Open the resulting preview URL and test the checklist below, then:

```bash
npx vercel --prod
```

If grownics.com is already attached to this project, its domain remains attached; no DNS change is necessary. Otherwise use Project Settings → Domains.

## 4. URLs

- Public: https://grownics.com/
- Admin: https://grownics.com/admin

The form shows an enquiry reference only after the database confirms a write. The dashboard reads live data from Redis. It does not use browser localStorage.

## Test checklist

- Submit a sample enquiry on the preview deployment and verify a reference is displayed.
- Sign in using the configured credentials; verify name, email, phone, message and received time.
- Open an incognito window and verify /api/admin-enquiries returns HTTP 401 without a session.
- Verify incorrect credentials are rejected and logout blocks further access.
- Check the public page on a phone. Confirm the production domain and HTTPS after deployment.
- Remove test records before collecting real data (use a separate preview database, or remove the exact test list entries via your database console).

Run local mocked API tests: `npm test`. Local development with real DB configuration: copy .env.example to .env.local, fill the values and run `npx vercel dev`. Do not use a production database for development.

## Security and operational notes

- HttpOnly, SameSite=Strict, Secure production session cookie, random server-stored session IDs, eight-hour expiry, server-side authorization, origin checks, validation, and IP-based limits for submission and login.
- Each enquiry is saved to the list `grownics:v1:enquiries` with its generated reference and UTC timestamp. Dashboard displays India time.
- Current version is intended for a small coming-soon enquiry inbox. No email notifications, file uploads, editing or deletion interface are included. Redis is a durable datastore here, not a filesystem; monitor quotas, back up enquiries, and define a retention/deletion policy. Publish a fuller privacy notice before launch if needed. Avoid asking for sensitive personal information in the form.
- API implementation and test scripts have been exercised locally against an in-memory mock. Real Upstash connection, Vercel deployment, DNS and browser rendering must be verified after configuring your account. No external account credentials were accessed.

## Modern homepage update

The public coming-soon page now includes a marketplace-inspired hero, indoor plants, balcony growing kits and garden essentials collections. These are prospective categories, not live stock. The imagery is AI-generated and illustrative. Collection links prefill enquiries. The admin login is intentionally absent from public navigation; authorized staff can use /admin directly. Existing API routes, database environment variables and login credentials are unchanged.

If upgrading a deployed copy of this exact project, replace only public/index.html and add public/assets/home.css, home.js and the four plant-*.webp images. Keep your existing .env files and .git directory. The original logo.webp remains unchanged.
