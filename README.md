# Email2 — Cloudflare Email Worker + Dashboard

## What it does
- Receives messages routed to this Worker by Cloudflare Email Routing.
- Parses sender, recipient, subject, Message-ID, text and HTML body.
- Stores messages in Cloudflare D1.
- Serves a dark Persian dashboard protected by username/password login.

## Important prerequisites
1. The domain must be eligible for Cloudflare Email Routing and have its required DNS/MX records.
2. A D1 database must be created in the same Cloudflare account.
3. All email routing rules that should appear in this dashboard (including Catch-all and any explicit addresses) must use **Send to a Worker** and select this Worker.
4. Keep this dashboard private. Set strong secrets and do not expose credentials in GitHub.

## Setup
1. Create a D1 database named `email2-db`:
   `npx wrangler d1 create email2-db`
2. Copy the returned database_id into `wrangler.toml` replacing `REPLACE_WITH_D1_DATABASE_ID`.
3. Apply the schema:
   `npx wrangler d1 execute email2-db --file=./schema.sql`
4. Install dependencies:
   `npm install`
5. Set secrets:
   `npx wrangler secret put ADMIN_USERNAME`
   `npx wrangler secret put ADMIN_PASSWORD`
   `npx wrangler secret put SESSION_SECRET`
   Use a long random value for SESSION_SECRET (at least 32 random characters).
6. Test:
   `npm run dev`
7. Deploy:
   `npm run deploy`

## Cloudflare dashboard setup
- In Workers & Pages, create/deploy this Worker from the GitHub repository.
- Configure the D1 binding exactly as `DB` if not deploying from the included wrangler.toml.
- Configure the static assets binding as `ASSETS` with directory `public` if configuring manually.
- After deployment, open Email Routing > Routing rules. Change Catch-all to **Send to a Worker**, select `email2`, and save.
- Repeat for any explicit address rules that should also be stored here. Existing forwarding rules do not automatically feed the Worker.
- Send a test message from an account you control.

## Notes
- This starter stores message bodies in plaintext in D1. Protect access to the Cloudflare account and dashboard.
- The dashboard login is a simple shared administrator account. Use a unique strong password and SESSION_SECRET.
- Attachments are not currently stored or displayed. Add attachment handling only if needed.
- The sample caps raw email size at 10 MiB. Adjust MAX_EMAIL_BYTES if appropriate.
- Email delivery, domain eligibility, DNS, and provider limits are controlled by Cloudflare and the domain provider; this project cannot bypass those requirements.
