# NOIZY — Concept Website

Single-page concept site built for Noizy. From streets to legend.

## Folder structure

```
noizy-website/
├── index.html          ← the whole site, one file
├── README.md
└── images/
    ├── hero/           ← main background photo (1 image)
    ├── albums/         ← discography (9 covers)
    ├── gallery/        ← lifestyle / performance shots (12 images)
    └── shop/           ← Illyrian Bloodline merch (13 products)
```

All image paths inside `index.html` are **relative**, so the site works whether
you open it locally, host it on Vercel, or drag it onto any web server.

---

## Open it on your computer

1. Double-click `index.html` — opens in your browser.
2. That's it. No build step, no install.

If images don't show, you opened the HTML alone instead of the whole folder.
Make sure `index.html` and the `images/` folder are sitting next to each other.

---

## Deploy it to the internet (Vercel — free, takes 2 min)

1. Go to https://vercel.com → sign up with GitHub (or email).
2. Click **Add New → Project → Deploy** (or just drag the folder onto the dashboard).
3. Vercel gives you a URL like `noizy-concept.vercel.app`.
4. Send that URL to whoever you want.

Want a custom domain like `noizy.com`? Buy it from Namecheap or Porkbun (~€10/yr),
then point it at Vercel in settings. Done.

---

## What's inside

- 1 hero with parallax + Ken Burns zoom
- Editorial timeline (5 chapters: 2009 → 2025)
- 9 album covers with hover reveal
- 13-piece Illyrian Bloodline shop carousel (drag or scroll)
- 12-image bento gallery
- 6 tour dates with cream-fill hover
- Custom cursor, preloader, mobile menu, smooth scroll

---

## Tech

- Pure HTML / CSS / JS — no framework, no build step
- GSAP (loaded from CDN) for scroll animations
- Manrope, Archivo Black, Syne, JetBrains Mono fonts (Google Fonts)

---

## Editing

Open `index.html` in any code editor (VS Code, Cursor, Sublime).
Everything — HTML, CSS, JS — is in that one file.

To swap an image: drop the new file into the right `images/` subfolder and
update the matching `src=""` inside `index.html`.

---

Built April 2026.
