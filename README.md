# cloudflare-worker-demo

A minimal Cloudflare Worker. The source of truth for this Worker lives in this repository.

## Deployed URL

https://cloudflare-worker-demo.linjiachun89757.workers.dev

## Files

- `src/index.js` - Worker entrypoint, returns a plain-text greeting.
- `wrangler.jsonc` - Worker name, entrypoint and compatibility date.
- `package.json` - local dev/deploy scripts.

## Local development

```bash
npm install
npm run dev
```

## Deploy from this repository

After authenticating Wrangler (`npx wrangler login`) or setting `CLOUDFLARE_API_TOKEN`:

```bash
npx wrangler deploy
```
# cloudflare-worker-demo
Cloudflare Worker demo deployed from a GitHub repository
