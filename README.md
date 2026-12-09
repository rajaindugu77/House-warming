# Sirasapalli Gruhapravesam – invitation website (Natural theme)

A static website with no build step. It is plain HTML, CSS and JavaScript, and the fonts, artwork and music are all inside `assets/`.

## Files

```
index.html                     the whole site (English + Telugu)
assets/home.svg                house illustration (original artwork)
assets/ganesha.svg             Lord Ganesha emblem (original artwork)
assets/vine.svg                hanging vine corners (original artwork)
assets/doorway.svg             garlanded carved doorway with lamps (original artwork)
assets/garland.svg             marigold and jasmine garland swag (original artwork)
assets/kalash.svg              kalash icon (original artwork)
assets/toran.svg               mango-leaf and marigold toran border
assets/audio/neeli-kannula.mp3 "Neeli Kannula" 1:49–2:44, loops
assets/fonts/                  self-hosted fonts (EN + Telugu)
assets/og-image.jpg            WhatsApp / social link preview image
assets/favicon.svg
```

## Language links

- English: `https://YOUR-SITE/?lang=en`
- Telugu:  `https://YOUR-SITE/?lang=te`
- `#en` / `#te` also work. The EN | తెలుగు switch at the top right updates the URL.

## Preview locally

```bash
cd site
python3 -m http.server 8000
# open http://localhost:8000/?lang=en
```

## Deploy (free) – pick one

### Option A: Netlify Drop (no account setup, about 1 minute)
1. Go to https://app.netlify.com/drop
2. Drag the whole `site` folder onto the page.
3. Netlify gives you a public URL. Under Site settings → Change site name, you can rename it, for example `sirasapalli-gruhapravesam.netlify.app`.

### Option B: Vercel
```bash
npm i -g vercel
cd site
vercel --prod        # accept the defaults; framework = "Other"
```
To get a clean URL, set the project name to `sirasapalli-gruhapravesam`. The site will then be at `https://sirasapalli-gruhapravesam.vercel.app`.

### Option C: GitHub Pages
Push the contents of `site/` to a repository, then go to Settings → Pages → Deploy from branch → `main` / root.

## One step after deploying: WhatsApp preview image

WhatsApp needs an absolute image URL to show the preview card. In `index.html`, change

```html
<meta property="og:image" content="assets/og-image.jpg">
```
to your real address, for example
```html
<meta property="og:image" content="https://sirasapalli-gruhapravesam.netlify.app/assets/og-image.jpg">
```
Then redeploy.

## Scroll animation
The opening, the invitation text and the date are pinned "scenes" that animate with scroll progress, like an Apple product page. Guests who have turned on Reduce Motion on their phone see the same content as a plain scrolling page.

## Notes
- Music starts only after the guest taps a button (Open invitation or the music button), because browsers block autoplay. It pauses when the tab is hidden and resumes when the guest returns.
- The countdown targets Monday 14 December 2026, 4:02 AM IST. After that moment it shows a thank-you message.
- The Share on WhatsApp and Copy link buttons use the current site address and add `?lang=` for the language being viewed.
- The `artifact-url` meta tag is used only when the page is viewed inside the claude.ai artifact frame. It is ignored on your own domain.
# House-warming
