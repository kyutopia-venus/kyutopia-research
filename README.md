# Nautilus Trading Research — Public Site

Static public website for TradingView Advanced Charts access request support.

- Live URL (planned): https://kyutopia.uk
- Spec: `nautilus-trading/docs/research/2026-05-27-tradingview-public-research-website-spec.md`
- Stack: static HTML + Tailwind CDN, deployed on Cloudflare Pages

## Pages

| Path | File |
|------|------|
| `/` | `index.html` |
| `/research` | `research.html` |
| `/charts` | `charts.html` |
| `/methodology` | `methodology.html` |
| `/status` | `status.html` |
| `/contact` | `contact.html` |
| `/privacy` | `privacy.html` |
| `/terms` | `terms.html` |

## Local Preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Cloudflare Pages auto-deploys on push to `main`. Custom domain: `kyutopia.uk`.

## Boundary

- No KIS account / order data.
- No TradingView library files committed.
- No live broker execution.
- No paid charting product.
