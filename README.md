# RUVETHRA PHOTOGRAPHY STUDIO — Website

A complete, single-file luxury photography studio website for **Ruvethra Photography Studio, Egaloya (Harana), Sri Lanka**.

## Quick Start
Open `index.html` in any modern browser — no server or build step required.
For the best experience (and so browser storage persists properly), host it on any static host (Netlify, Vercel, GitHub Pages, cPanel…).

## Pages / Navigation
| Route | Section |
|---|---|
| `#home` | Cinematic slideshow hero, brand intro, services preview |
| `#about` | Studio story & highlights |
| `#services` | 13 service cards with per-service inquiry buttons |
| `#portfolio` | Filterable masonry gallery + full-screen lightbox (keyboard: ← → Esc) |
| `#equipment` | Professional equipment cards (DJI Air 3S, cameras, gimbals, DJI Mic Mini) |
| `#ai` | RUVETHRA PHOTOGRAPHY AI assistant page |
| `#booking` | Full booking request form with validation & confirmation flow |
| `#contact` | Click-to-call, WhatsApp, contact form, Google Maps embed |
| `#admin` | Admin dashboard |

## Admin Dashboard
- URL: `index.html#admin` (also linked in the footer)
- **Demo password: `ruvethra2024`**
- Manage: booking requests (approve / decline / delete / WhatsApp client), portfolio images (add by URL or upload), services on/off, equipment add/remove, site content & social links.

## Important — Demo vs. Production

| Feature | Status in this build |
|---|---|
| Demo images | Licensed placeholder photography from public web sources — **replace with the studio's original photos via Admin → Portfolio** |
| AI assistant | **Clearly labelled DEMO mode** (built-in rule-based helper). To connect a real AI, set `AI_API_ENDPOINT` at the top of the main script (POST `{message, history}` → returns `{reply}`) |
| Booking storage | Browser `localStorage` (viewable in Admin). For production, POST the form to a secure backend / database |
| Notifications | "Send Details via WhatsApp" button delivers each inquiry to the owner's WhatsApp (`wa.me/94781953588`) — works today, no backend needed |
| Admin auth | Demo password gate only. Production requires server-side authentication (sessions/JWT over HTTPS) |
| Bookings | Never shown as confirmed — every request stays **Pending** until approved in the dashboard |

## Customising
- Contact details / socials: Admin → Site Content (persists in browser storage)
- Colours & fonts: CSS variables at the top of the `<style>` block (`--gold`, `--black`, etc.)
- All demo imagery is data-driven — edit the `DEFAULT_GALLERY`, `SERVICES`, `DEFAULT_EQUIPMENT` arrays in the script.
