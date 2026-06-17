# NLS Staff Registry — Digital Business Cards

A self-hosted replacement for the Uniqode card service. Pure static HTML/CSS/JS —
no build step, no framework, free to host on Vercel forever.

## What's in here

```
staff-cards/
├── index.html          → the directory page (list of all staff)
├── card.html            → one template that renders every staff card
├── staff-data.json     → the single source of truth — one entry per staff member
├── vercel.json          → makes /staff/<slug> work as a clean URL
└── assets/
    ├── style.css
    └── photos/          → put staff photos here
```

Adding a new staff member never means writing new HTML. You only ever edit
`staff-data.json`.

## 1. Add your staff

Open `staff-data.json` and add an entry like this:

```json
{
  "slug": "jane-okoye",
  "honorific": "Mrs.",
  "name": "Jane Okoye",
  "title": "Head of Examinations",
  "org": "Nigerian Law School, Augustine Nnamani Campus",
  "email": "jane.okoye@nigerianlawschool.edu.ng",
  "phone": "+234 800 000 0000",
  "website": "https://www.nigerianlawschool.edu.ng",
  "photo": "/assets/photos/jane-okoye.jpg"
}
```

Notes:
- `slug` becomes the URL: `(https://www.nigerianlawschool.edu.ng/).vercel.app/staff/jane-okoye`. Use lowercase, hyphens, no spaces.
- `photo` must start with `/` (e.g. `/assets/photos/jane-okoye.jpg`), not a relative path — the
  card page lives at a rewritten URL, so a relative path will break.
- Leave `"photo": ""` if you don't have one yet — the card automatically shows the
  person's initials in a brass medallion instead, so nothing looks broken.
- Drop the actual photo file into `assets/photos/`. Square photos (min 400×400px) crop best.

## 2. Preview locally (optional)

Because the pages use `fetch()`, opening `index.html` directly by double-clicking
won't load the JSON (browsers block local file fetches). Use a quick local server instead:

```bash
cd staff-cards
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## 3. Deploy to Vercel

**Option A — fastest, no GitHub needed**
1. Create a free account at vercel.com
2. Go to vercel.com/new
3. Drag the whole `staff-cards` folder onto the page
4. Deploy — you'll get a URL like `nls-staff.vercel.app` in under a minute

**Option B — recommended for ongoing use**
1. Push this folder to a GitHub repo
2. In Vercel, "Import Project" → select the repo
3. Every time you edit `staff-data.json` and push, Vercel redeploys automatically —
   no manual re-upload needed when you add new staff

Either way, no framework or build settings are needed — Vercel serves it as-is.

## 4. Your links

After deploying, each card lives at:
```
https://yourproject.vercel.app/staff/suleiman-olalekan
```
That's the link you'd use anywhere you previously used the `cards.uniqo.de/...` link —
on a printed card, in an email signature, or pasted into CorelDRAW as an Internet Link
exactly as we set up earlier.

## 5. QR codes

Every card has a "Show Scan Code" button that generates a QR pointing to its own
URL — so scanning it always lands the visitor on that person's card. For print
materials, you can also generate the QR separately in CorelDRAW (Object > Insert QR Code)
using the same `/staff/<slug>` URL.

## One known limitation

Because the card content is filled in by JavaScript after the page loads, link
previews on WhatsApp/Slack/etc. (the little preview image + title) won't show the
staff member's name automatically — they'll all show a generic title. This is fine
for a directory used internally or shared as a direct tap-to-open link, but if you
want rich previews per staff member later, that needs a small pre-rendering step —
let me know if you want that built out.

## Custom domain

Free Vercel projects get a `*.vercel.app` URL by default. You can attach a real
domain (e.g. `cards.nigerianlawschool.edu.ng`) for free under Project Settings →
Domains, if NLS owns a domain you can point a subdomain at.
