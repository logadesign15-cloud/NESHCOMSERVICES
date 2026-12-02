# NESH Computer Services — Website

Static website + one Vercel serverless function for booking notifications.

## Files

| Path | Purpose |
|---|---|
| `index.html`, `about.html`, `services.html`, `booking.html`, `contact.html` | Pages |
| `work.html` | Our Work photo gallery (filters + photo viewer) |
| `work-*.webp` | Work photos (full size and `-thumb` versions) |
| `404.html` | Custom "page not found" |
| `styles.css`, `script.js` | Design and behaviour |
| `api/booking.js` | Booking form → email to NESH (Vercel function, uses Resend) |
| `nesh-logo.webp`, `nesh-mark.png`, `favicon*.png`, `apple-touch-icon.png`, `icons.svg` | Logo, header mark, favicons, icons (all in the main folder, next to the pages) |
| `vercel.json` | Security headers and caching |
| `.env.example` | List of environment variables |

## Deploy to Vercel

**Unzip first.** Vercel and GitHub cannot use the `.zip` itself. After unzipping, the files below must sit at the top level of your repo (`index.html` must be in the root, not inside another folder), and the `api` folder must be included.

1. Upload the unzipped files to a GitHub repo (on github.com: Add file → Upload files → drag everything from inside the unzipped folder, including the `api` folder), or run `vercel --prod` from this folder with the Vercel CLI.
2. In Vercel: **Add New → Project** → import the repo.
3. Framework Preset: **Other**. Leave Build Command, Output Directory and Install Command empty.
4. Deploy. The site works immediately.

The booking form needs one email setting (below) to send bookings to your inbox. Until it is set, the form shows a friendly message and offers a **"Send via WhatsApp instead"** button that opens WhatsApp with the booking details pre-filled, so no customer is lost.

## Booking emails (send bookings to your Gmail)

Every booking request is emailed to **computerservicesnesh@gmail.com** with the name, phone, service, device, date, time, location and details. It is a free, one-time setup:

1. Go to **resend.com** and sign up **using the email computerservicesnesh@gmail.com**. This matters: Resend's free test sender can only deliver to the email you signed up with.
2. In Resend open **API Keys → Create API Key** (permission: *Sending access*) and copy the key.
3. In Vercel open your project → **Settings → Environment Variables** and add:

| Variable | Value |
|---|---|
| `RESEND_API_KEY` | the key you copied (starts with `re_`) |
| `BOOKING_TO_EMAIL` | optional, defaults to `computerservicesnesh@gmail.com` |
| `BOOKING_FROM_EMAIL` | optional, leave empty to use Resend's test sender |

4. **Redeploy** (Deployments → ⋯ → Redeploy) so the variable takes effect.
5. Submit a test booking on your live site. The email arrives from `onboarding@resend.dev`. **If it is not in your Inbox, check Spam** and mark it "Not spam".

To send from your own address (e.g. `bookings@yourdomain.com`) and deliver to any inbox, verify a domain in Resend and set `BOOKING_FROM_EMAIL`.

## Customising

- Public WhatsApp number: search for `601130842771` in the HTML files and `script.js`.
- Email: search for `computerservicesnesh@gmail.com`.
- TikTok / Instagram links: search for `tiktok.com/@neshcomputerservices` and `instagram.com/neshcomputers`.
- Add a work photo: save a full-size `.webp` and a `-thumb.webp`, then copy one `<li>` in `work.html`.
- Colours: edit the `:root` variables at the top of `styles.css`.

## Notes

- Bookings are **requests**; NESH confirms them manually. Nothing is stored in a database.
- Do not put the API key in any HTML or JavaScript file.
