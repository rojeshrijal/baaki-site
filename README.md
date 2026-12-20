# Baaki website (draft) — putting it on baakitech.com

One static file: `index.html` (Nepali first, English toggle). No build step.

## Plan
- `baakitech.com` and `www.baakitech.com` → this marketing site.
- `app.baakitech.com` → kept free for the v1 app (Week 1 onward).
- Host: Vercel (same as the app plan), free Hobby tier is fine for a static page.

## Steps (about 15 minutes, Rojesh)
1. Make a GitHub repo, e.g. `baaki-site`, and put `index.html` in it (Claude can create the repo if you ask).
2. vercel.com → Add New → Project → import `baaki-site`. Framework preset: Other. No build command. Deploy.
3. Project → Settings → Domains → add `baakitech.com`, then `www.baakitech.com` (set www to redirect to the apex).
4. Vercel then shows the exact DNS records to add. Usually:
   - `A` record, host `@`, value `76.76.21.21`
   - `CNAME` record, host `www`, value `cname.vercel-dns.com`
   Use whatever Vercel shows if it differs.
5. At the registrar where baakitech.com was bought, open DNS settings, remove any parking/forwarding records on `@` and `www`, add the two above.
6. Wait 5–60 min; Vercel issues HTTPS automatically.

## Before it goes public
- Create the inbox `hello@baakitech.com` (or tell Claude the real address). The pilot form opens the visitor's email app addressed to it; there's no database yet, deliberately (no customer data before the week 8 security check).
- Shop "Ganesh Hardware" and customer "Ramesh" on the phone mock-up are samples.
- Public copy presents Baaki as launched (Rojesh, 20 Dec): no pilot/test wording. Rs 500 free credit offer is shown to all new shops.
