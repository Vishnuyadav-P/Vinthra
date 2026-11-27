# Vinthra

Landing page for Vinthra — a student innovation and career platform connecting colleges and students through internships, guided projects, competitions and mentorship.

## Structure

```
index.html      structure & content
register.html   project registration: the Tally form, embedded full-window
404.html        shown by Vercel for any missing URL (uses absolute paths)
css/style.css   design tokens, layout, animation
js/boot.js      runs before first paint: screen profile (data-screen / data-input) + theme
js/main.js      nav, theme toggle, scroll reveal, hero card deck
fonts/          self-hosted Space Grotesk + DM Sans (SIL Open Font License)
og-image.jpg    1200×630 preview image for shared links (WhatsApp, LinkedIn)
vercel.json     www/vercel.app → vinthra.in redirects + privacy & security headers
```

## Privacy

The site makes one third-party request: `register.html` embeds the project registration
form from Tally (tally.so) in a frame. Otherwise fonts and scripts are served from this
domain, there are no analytics or cookies, and the site itself stores only the visitor's
light/dark choice (in their own browser); the Tally form may also keep a student's unfinished
answers in their browser. The Content-Security-Policy in `vercel.json` enforces this —
anything loaded from another domain is blocked, apart from frames from tally.so. If you
ever add a library, download it into the repo instead of linking a CDN.

## Run locally

No build step — plain HTML/CSS/JS. Either:

- Open `index.html` directly in a browser, or
- Serve it (needed if you later add fetch calls that require http:// origin):
  ```
  npx serve .
  ```
