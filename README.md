# Lotus Cleaning Services — Website

Professional, mobile-friendly website for **Lotus Cleaning Services** with online
service booking, customer enquiry forms, WhatsApp booking and an admin panel to
manage bookings.

- **Brand colours:** Navy Blue (`#0a1f44`), White (`#ffffff`), Yellow (`#ffc736`)
- **Phone / WhatsApp:** +91 78797 73873
- **Target domain:** https://www.lotuscleaningservices.in

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router, TypeScript) |
| Styling | Tailwind CSS v4 (brand tokens in `src/app/globals.css`) |
| Database | PostgreSQL + Drizzle ORM (`src/db/schema.ts`) |
| SEO | Metadata API, JSON-LD (LocalBusiness, FAQ, Service, ContactPage), `sitemap.xml`, `robots.txt`, web manifest |
| Maps | Google Maps embed on the Contact page (no API key required) |

## Pages

| Route | Purpose |
| --- | --- |
| `/` | Home — hero, services, why us, process, booking form, testimonials, FAQs |
| `/about` | About Us — story, mission/vision/values, checklist, coverage |
| `/services` | All 7 services with inclusions, starting prices and booking links |
| `/booking` | Dedicated online booking page (pre-selects a service via `?service=`) |
| `/contact` | Contact details, enquiry form, Google Map, service areas |
| `/admin` | Admin panel (password protected) to manage bookings & enquiries |

## Services covered

Home Deep Cleaning · Bathroom Cleaning · Kitchen Cleaning · Sofa Cleaning ·
Office Cleaning · Housekeeping · Solar Panel Cleaning

## Service locations

Chhindwara, Seoni, Narsinghpur, Gadarwara, Parasia, Chand, Chourai, Padurna,
Junnardeo, Betul, Multai and Nagpur.

## Admin panel

1. Open `/admin`.
2. Sign in with the admin password. The default is `lotus@2026`.
3. **Change it for production** by setting the `ADMIN_PASSWORD` environment
   variable in your hosting dashboard (`.env` locally).
4. From the dashboard you can:
   - see counts of total / new / in-progress / completed bookings,
   - search and filter bookings by status,
   - update a booking status (New → Confirmed → Scheduled → Completed / Cancelled),
   - call or WhatsApp the customer in one click,
   - export the visible bookings to CSV,
   - read, mark as handled and delete customer enquiries.

Sessions are stored in an HTTP-only, HMAC-signed cookie (`lotus_admin_session`)
that is `Secure` in production. All admin APIs return `401` without a valid
session, and `/admin` + `/api/*` are excluded from search engines in `robots.txt`.

## API routes

| Method | Route | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/health` | public | Health check |
| `POST` | `/api/bookings` | public | Create a booking request |
| `GET` | `/api/bookings` | admin | List bookings + stats (`?status=`, `?q=`) |
| `PATCH` / `DELETE` | `/api/bookings/[id]` | admin | Update status / delete booking |
| `POST` | `/api/enquiries` | public | Create an enquiry |
| `GET` | `/api/enquiries` | admin | List enquiries + stats |
| `PATCH` / `DELETE` | `/api/enquiries/[id]` | admin | Mark handled / delete enquiry |
| `POST` / `DELETE` / `GET` | `/api/admin/session` | public | Log in, log out, check session |

All public form input is validated and normalised server-side
(`src/lib/validation.ts`), including 10-digit Indian mobile number normalisation.

## Local development

```bash
npm install
cp .env.example .env          # set DATABASE_URL and ADMIN_PASSWORD
npx drizzle-kit push          # create the bookings + enquiries tables
npm run dev                   # http://localhost:3000
```

## Production deployment & the custom domain

The site is a standard Next.js app with a PostgreSQL database, so it deploys
as-is to Vercel, Railway, Render, Hostinger VPS, AWS or any Node 20+ host.

1. Push this repository to GitHub and import it into your host.
2. Add environment variables: `DATABASE_URL`, `ADMIN_PASSWORD`
   (and optionally `GOOGLE_SITE_VERIFICATION`).
3. Run `npx drizzle-kit push` once against the production database.
4. **Point `www.lotuscleaningservices.in` at the deployment:** in your domain
   registrar / hosting DNS panel add the `A` / `CNAME` record supplied by your
   host (e.g. Vercel: `A @ 76.76.21.21`, `CNAME www cname.vercel-dns.com`), then
   add `lotuscleaningservices.in` and `www.lotuscleaningservices.in` as custom
   domains in the hosting dashboard.
5. **SSL:** issue a free Let's Encrypt / host-managed certificate for both the
   apex and `www` domain (automatic on Vercel, Netlify, Railway and cPanel with
   AutoSSL), force HTTPS, and keep the HSTS + security headers already configured
   in `next.config.ts`.
6. The canonical URL, Open Graph tags, JSON-LD, `sitemap.xml` and `robots.txt`
   already use `https://www.lotuscleaningservices.in`, so no code change is
   needed after the domain goes live.

> A domain name and hosting plan are purchased from a registrar (GoDaddy,
> Hostinger, BigRock, Cloudflare, etc.). I cannot buy them for you from this
> environment, but this codebase is deployment-ready — once DNS is pointed at
> the host, the site and SSL go live at the domain above.

## Google SEO / Maps checklist after go-live

1. Verify the domain in **Google Search Console** (add the `GOOGLE_SITE_VERIFICATION`
   token to the environment) and submit `https://www.lotuscleaningservices.in/sitemap.xml`.
2. Create/claim a **Google Business Profile** for "Lotus Cleaning Services" with
   Chhindwara as the primary location and all 12 service cities added as service areas.
3. Paste the business profile link into `sameAs` in `src/app/layout.tsx` so the
   structured data links your site and Maps listing.
4. Replace the Chhindwara map query in `src/app/contact/page.tsx` with your exact
   Google Business Profile location once the profile is verified.
