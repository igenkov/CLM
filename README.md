# Claude Load Monitor

**Is now a good time to use Claude?**

A lightweight, timezone-aware dashboard that estimates Claude's server load based on known US usage patterns — so you know when to work, and when to wait.

🔗 **[Live site](https://YOUR-USERNAME.github.io/claude-load-monitor)**

![Status](https://img.shields.io/badge/status-live-3ecf6a) ![No backend](https://img.shields.io/badge/backend-none-blue) ![Single file](https://img.shields.io/badge/size-single%20file-lightgrey)

---

## What it does

- Detects your timezone automatically — no prompts, no permissions
- Shows a 24-hour load forecast converted to your local time
- Identifies your optimal windows (best, moderate, avoid) for the day
- Gives personalized recommendations based on when your low-load block falls
- Live clock that ticks in your timezone
- Refreshes automatically every 5 minutes

## How it works

Anthropic's user base is predominantly US-based, which means Claude's server load follows US Eastern Time patterns — peaking roughly 9am–9pm ET. This tool maps that load curve to your local timezone so you can see at a glance when you're in the clear.

> **Note:** This uses estimated load patterns, not live Anthropic server data. Anthropic does not expose a public API for real-time capacity.

## Deploy your own

This is a single HTML file — no build step, no dependencies, no backend.

### GitHub Pages (recommended)

1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your site will be live at `https://YOUR-USERNAME.github.io/claude-load-monitor`

### Netlify / Vercel / Cloudflare Pages

Just drag and drop `index.html` into any static host. Done.

### Local

```bash
git clone https://github.com/YOUR-USERNAME/claude-load-monitor
cd claude-load-monitor
open index.html
```

## Stack

- Vanilla HTML / CSS / JS — no framework
- [Chart.js 4.4](https://www.chartjs.org/) for the bar chart
- [IBM Plex Mono + Syne](https://fonts.google.com) via Google Fonts
- `Intl.DateTimeFormat` for timezone detection

## Disclaimer

This tool is unofficial and unaffiliated with Anthropic. Claude is a product of [Anthropic](https://anthropic.com). Load estimates are approximations based on publicly observed usage patterns and do not represent real-time server data.

---

Made with curiosity. If it's useful, share it.
