# Denis Fx — XAUUSD Signal Page

Static landing page showing a gold (XAU/USD) trading signal with live price data from GoldAPI, animated candlestick + particle background.

## Deploy
No build step needed — this is plain HTML/CSS/JS.

- **Vercel:** import this repo at vercel.com/new, framework preset = "Other", deploy.
- **GitHub Pages:** enable Pages in repo Settings → set source to `main` branch, root folder.

## Notes
- Live price fetches directly from GoldAPI in the browser. The API key is visible in page source — fine for personal/testing use, consider a serverless proxy before high-traffic public use.
- Entry / TP / SL values in the signal card are manual — update them in `index.html` for each new signal.
