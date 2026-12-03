# Undersign

Email signatures, made calmly. A simple, minimalist app for clean HTML email signatures. No fuss, no account, no subscription.

**Open the app: [francescoversari87-pixel.github.io/undersign](https://francescoversari87-pixel.github.io/undersign/)**

![Undersign in light mode](docs/screenshot-light.png)

## Why Undersign

- **Simple.** Fill in your details, pick a style, copy. That is all.
- **Standalone.** One HTML file. Use it online, or download it and open it offline. Nothing to install.
- **Free and private.** No account, no subscription, no tracking, no server. Your details stay in your browser.
- **Yours to shape.** Styles, colours, fonts, logos, languages and several signature sets, all in one calm window.
- **Made to work everywhere.** Plain tables, inline styles, system fonts and no images: the kind of HTML that Gmail, Outlook and Apple Mail handle well.

## Quick start

1. Open the [live app](https://francescoversari87-pixel.github.io/undersign/), or download `index.html` and open it in any modern browser.
2. Go to **Your details** and fill in your name, role, phone and email.
3. Pick a signature set in the sidebar, choose a style, and press **Copy signature**.

There is nothing to install and no account to create.

## Features

- **Signature sets.** Five ready-made sets (Full, Academic, AI, Everyday, Private). Add, rename, reorder, duplicate or delete them, and give each its own icon, style, logo, content and texts.
- **Three languages.** Every set has English, French and Italian texts.
- **Five styles and four logos.** Line, Monogram, Typographic, Bar and Compact; HTML-only monogram logos (Blocks, Ring, Stamp, Wordmark), so nothing is blocked as an image.
- **Optional extras.** Website, booking link, an extra line and social links (LinkedIn, Instagram, Facebook, GitHub, X, YouTube). Empty fields leave no trace in the signature.
- **Previews you can trust.** Light, dark mode (approximation) and phone width side by side, plus a check against Gmail's 10,000-character limit.
- **Email-safe output.** Table-based HTML with inline styles and system fonts. Copy as a rich signature, plain text or HTML code.
- **Save and import.** Keep all your settings in a Markdown file and load them on another device.
- **Mac feel.** Sidebar, inspector, light and dark themes. When opened as an artifact in the Claude desktop app, it can be installed as a Mac app with its own Dock icon.

![Undersign in dark mode](docs/screenshot-dark.png)

### Styles

![The five signature styles](docs/screenshot-styles.png)

### Your details

![The Your details page](docs/screenshot-details.png)

### App settings

![The App settings page](docs/screenshot-app-settings.png)

## Install your signature

Use **Copy signature** in the app, then paste it into your mail app.

### Gmail (browser)

1. Click the gear icon, then **See all settings**. Stay on the **General** tab and scroll to **Signature**.
2. Click **Create new**, give it a name (for example "Full FR") and paste.
3. Under **Signature defaults**, choose one signature for new emails and one for replies.
4. Click **Save Changes** at the bottom of the page.

### Outlook for Mac

1. Open **Outlook**, then **Settings**, then **Signatures**.
2. Click **+** for a new signature, name it and paste.
3. Set the default signature for each account, for new messages and for replies.

Rounded logo corners show as square in Outlook.

### Mail on iPhone

1. Open Undersign on the iPhone and tap **Copy signature**.
2. Go to **Settings**, **Apps**, **Mail**, **Signature**. Delete the old text and paste.
3. If the formatting disappears, shake the iPhone and tap **Undo**.

Tip: import your saved settings file on the iPhone first, so your details are there.

### Gmail app

1. In the Gmail app, open the menu, then **Settings**, then your account.
2. **Mobile signature** accepts plain text only, so use **Copy text** in Undersign and paste.

When the mobile signature is on, the Gmail app uses it instead of your browser signature.

## Limitations

- **The dark mode preview is an approximation.** Every mail app changes colours in dark mode in its own way. The preview shows a likely result, not an exact one.
- **No images, by design.** Many mail apps block images or show them as attachments. Logos are built from HTML and text, so nothing gets blocked.
- **Your data lives in your browser.** Your details are kept in this browser only. If you clear your browser data or switch device, they are gone unless you saved a settings file from **Save & import**.

## Privacy

Undersign has no server, no account and no tracking. Your details are stored only in your browser (`localStorage`) until you save a file yourself.

## Built with

One HTML file, plain JavaScript and CSS, no dependencies. Designed by Francesco Versari and built with [Claude](https://claude.ai).

## License

[MIT](LICENSE) © 2026 Francesco Versari
