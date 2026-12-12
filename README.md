# Postcard

Make vintage photo postcards on your phone and send them to friends. Put your own photo on the front, frame it with a stamp-style border, then flip the card and write a message in handwriting-style fonts. Add a stamp, a postmark, stickers and a signature, and share both sides as images.

It is a lightweight offline PWA: plain HTML, CSS and JavaScript, about 250 KB in total with fonts, no build step and no server code. Your photos never leave your device.

**Open the app: https://shubu-oracle-b6vfx.sprites.app/postcard/**

On iPhone, open the link in Safari, then tap Share > Add to Home Screen. It then opens full-screen and works offline.

## Screenshots

Photos and addresses in the screenshots are sample content.

| Splash | Intro | Front |
|:---:|:---:|:---:|
| <img src="docs/screenshots/splash.jpg" width="240" alt="Splash screen: a paper plane flies over a postcard leaving a dashed trail"> | <img src="docs/screenshots/intro.jpg" width="240" alt="First intro step, Make it yours"> | <img src="docs/screenshots/front.jpg" width="240" alt="Front editor with a photo, perforated border, caption and air mail sticker"> |

| Borders | Back | Send |
|:---:|:---:|:---:|
| <img src="docs/screenshots/borders.jpg" width="240" alt="Border styles and thickness slider"> | <img src="docs/screenshots/back.jpg" width="240" alt="Back of the card with a handwritten message, address, stamp, postmark and signature"> | <img src="docs/screenshots/send.jpg" width="240" alt="Send dialog with share and save options"> |

Desktop and tablet use a two-column layout:

<img src="docs/screenshots/desktop.jpg" alt="Desktop layout with the card on the left and the controls on the right">

## Features

**Front**
- Your own photo, picked after a permission prompt. Drag to move it, pinch or use the Size control to make it bigger or smaller (30% to 400%), or use Fit whole photo and Fill frame.
- Auto-enhance, plus brightness, contrast, warmth and saturation.
- Seven borders: None, Classic, Stamp (perforated), Scalloped, Pinked, Deckled and Engraved, with adjustable thickness.
- A caption you can drag anywhere, in any of the handwriting fonts, five colours and any size.

**Back**
- Six handwriting fonts: Caveat, Homemade Apple, Dancing Script, Great Vibes, Kalam and La Belle Aurore.
- Editable message templates: travel, birthday, thank you, miss you, festive, congratulations, get well.
- Natural ink: each word gets a slight tilt, a baseline shift and ink variation, so it reads less like a typeface.
- Five ink colours, address lines, a perforated stamp made from your photo, and a postmark with today's date.
- A signature drawn with your finger, mouse or stylus.

**Everywhere**
- Stickers: heart, star, sun, flower, air mail label and "Wish you were here". Move, resize and rotate them.
- Undo, and the draft is saved on the device.
- Send: share both sides, or one combined image, through the share sheet; or save the images to the device.
- Splash screen with a paper plane animation, and an intro carousel on first launch that you can reopen from the ? button.
- Works offline once loaded, installable, responsive from 320px phones to desktop in both orientations, and supports light and dark mode.
- Accessibility: labelled controls, 44px touch targets, keyboard support (arrow keys move the selected item, + and - resize the photo), and reduced motion respected.

## Privacy

Everything happens in the browser. Photos are read from your device, drawn on a canvas, and kept only in this browser's local storage as a draft. Nothing is uploaded, and there is no analytics.

## Run locally

```bash
npx serve .
# then open http://localhost:3000
```

Service workers need https or localhost.

## Deploy

Upload the folder to any HTTPS static host, such as GitHub Pages, Cloudflare Pages, Netlify, Vercel or a Fly.io Sprite. `docs/` is only for this README and does not need to be deployed.

After changing a file, bump `V` in `sw.js` (the number after `postcard-v`) so installed copies pick up the update.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: markup, styles and script |
| `sw.js` | Service worker that caches the app for offline use |
| `manifest.webmanifest` | Install metadata |
| `icon-*.png` | App icons |
| `fonts/` | Bundled handwriting fonts (woff2, Latin subset) |

## Font licences

Caveat, Dancing Script, Great Vibes, Kalam and La Belle Aurore are licensed under the SIL Open Font License. Homemade Apple is licensed under Apache 2.0. All are bundled from [@fontsource](https://fontsource.org).
