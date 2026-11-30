# Texen: Landing Page

Marketing and download site for **Texen**, a social app for connecting with people, sharing moments, and keeping conversations going, on Android and iOS.

**Live:** https://wycliffzziwa08-svg.github.io/texen-landing/

## Stack
React · Tailwind CSS · static hosting on GitHub Pages (no build step)

## Structure
```
index.html   Entry point with SEO, Open Graph and JSON-LD metadata
app.js       Bundled React UI
styles.css   Compiled styles
config.js    Download links, app version, support email
images/      Hero and feature screenshots
assets/      Logo mark and app icon
```

## Configure
Release-specific settings live in `config.js` and need no rebuild: Android APK link, App Store / TestFlight links, app version, support email, and legal URLs.

## Run locally
```bash
python3 -m http.server 8080
```
Then open http://localhost:8080

## License
MIT © Wycliff Zziwa
