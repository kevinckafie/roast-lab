# ☕ Roast Lab

Analyze and compare Artisan coffee roast profiles with expert feedback based on best practices from Scott Rao, Rob Hoos, and specialty roasting science.

## Features

- **Drag & drop** `.alog` files from Artisan roasting software
- **Compare** multiple roast profiles side by side (temperature curves, RoR, phase distribution, burner power)
- **Automatic scoring** (0–100) based on DTR, phase balance, weight loss, RoR stability, and more
- **Expert feedback** with actionable recommendations
- **Persistent library** — all roasts saved locally in your browser
- **Export/Import** — share roast profiles as JSON with the community
- **Screenshot export** — save your comparison as a PNG image
- **Works offline** — installable as a Progressive Web App (PWA)
- **No server required** — everything runs in your browser

## Deploy to GitHub Pages

1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to **main branch** / root
4. Your site is live at `https://yourusername.github.io/roast-lab/`

## How to Use

1. Open the app in your browser
2. Drag `.alog` files onto the drop zone (or click to browse)
3. View temperature curves, RoR, phases, and expert feedback
4. Each roast gets an automatic score (A/B/C/D)
5. All roasts are saved to your Library tab
6. Export your library as JSON to share with others
7. Import shared roast profiles from the community

## Scoring System

The roast score (0–100) evaluates:

| Metric | Ideal Range | Source |
|--------|-------------|--------|
| Development Time Ratio | 20–25% | Scott Rao |
| Drying Phase | 40–48% | Rob Hoos |
| Maillard Phase | 30–40% | Rob Hoos |
| Weight Loss | 13–16% | Industry standard |
| RoR Trend | Steadily declining | Scott Rao |
| Total Time | 8–14 min | Small drum standard |

## Community Sharing

Export individual roasts or your full library as JSON. Share these files in forums, Discord servers, or social media so others can import and compare against their own profiles.

## Tech Stack

- Pure HTML/CSS/JavaScript (no build step)
- Chart.js for interactive charts
- html2canvas for PNG export
- localStorage for persistent roast library
- Service Worker for offline support

## License

MIT
