# Almost Ready 🕐

> A coming soon page that gets progressively more unhinged as you watch it.

Fullscreen coming soon page with a live countdown, rotating status messages that escalate from calm to chaotic, a fake progress bar, fake commit history, and an email notify form. One HTML file. Zero dependencies.

---

## What It Does

- **Live countdown** to a configurable launch date
- **15 rotating messages** that cycle every 4 seconds, getting progressively more unhinged:
  - "Still cooking." → "Send help." → "The designer quit. We're fine." → "We're live? Maybe?"
- **Fake progress bar** that increases as the launch date approaches
- **Fake commit log** cycling through increasingly chaotic version names
- **Email notify form** — wired to mailto, swap for your endpoint
- **Grain texture overlay** — CSS only, zero images
- Fully responsive, mobile-first

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | None — vanilla HTML/CSS/JS |
| Fonts | Cormorant Garamond + JetBrains Mono (Google Fonts) |
| Images | Zero |
| Build step | None |
| Deploy | Vercel static |

---

## Customise It

### Change the launch date
In the `<script>` block, edit:
```js
// 30 days from now — replace with your actual date
const LAUNCH = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000);

// Or set a fixed date:
const LAUNCH = new Date('2025-09-01T00:00:00');
```

### Change the brand name
Find `ACME.STUDIO` in the topbar and replace.

### Wire up real email capture
Replace the `mailto:` line in the notify handler with a fetch call to your endpoint:
```js
// Replace this:
window.location.href = `mailto:...`;

// With this:
await fetch('/api/notify', { method: 'POST', body: JSON.stringify({ email }) });
```

### Change the messages
Edit the `MESSAGES` array. Order matters — they cycle in sequence.

---

## Run Locally

```bash
git clone https://github.com/YOUR_USERNAME/almost-ready.git
cd almost-ready
open index.html
# or
npx serve .
```

---

## Deploy to Vercel

1. Push to GitHub
2. Go to [vercel.com](https://vercel.com) → New Project → Import repo
3. All settings default (Vercel auto-detects static HTML)
4. Hit **Deploy**

No build command. No output directory. Done.

---

## Project Structure

```
almost-ready/
├── index.html   ← entire app
├── .gitignore
└── README.md
```

---

*Built in under an hour. Day 6 of building in public.*