# Email Grammar Tool

An AI-powered email editor built with Claude (claude-haiku). Supports grammar fixing, full rewrites, subject line generation, and email scoring.

## Features

- **Grammar Fix** — corrects grammar, punctuation, and spelling
- **Full Rewrite** — rewrites for clarity and impact
- **Subject Line** — generates 3 compelling subject lines
- **Score Email** — scores on Clarity, Tone, Professionalism, Conciseness
- Tone control: Professional / Friendly / Formal / Casual
- Length control: Shorter / Keep / Longer
- API key saved securely in browser localStorage (never sent to any server)

## Files

```
email-grammar-tool/
├── index.html       ← the entire app (single file)
├── netlify.toml     ← deploy to Netlify
├── vercel.json      ← deploy to Vercel
└── README.md        ← this file
```

## Deployment Options

### Option 1 — Netlify (Recommended, free)

1. Go to https://app.netlify.com
2. Drag and drop the **email-grammar-tool** folder onto the Netlify dashboard
3. Done — your site is live in seconds

Or via CLI:
```bash
npm install -g netlify-cli
netlify deploy --dir . --prod
```

### Option 2 — Vercel (free)

```bash
npm install -g vercel
vercel --prod
```

### Option 3 — GitHub Pages (free)

1. Create a new GitHub repository
2. Upload `index.html` to the repo root
3. Go to Settings → Pages → Source: Deploy from branch → main
4. Your site will be at `https://yourusername.github.io/repo-name`

### Option 4 — Any static host

Just upload `index.html` to any static file host (AWS S3, Cloudflare Pages, Firebase Hosting, etc.).

## API Key

Users enter their own Anthropic API key at https://console.anthropic.com/keys

The key is stored in the browser's `localStorage` — it never leaves the user's device (it goes directly from the browser to Anthropic's API).

## Cost

Uses `claude-haiku-4-5-20251001` — the fastest and most affordable Claude model.
Typical cost: ~$0.001–0.003 per email processed.
