# newsdesk-image-api-js

**Node.js api client** for reporters verifying user-generated images.

## What is it?

Steps and tools for checking a photo's origin before it goes in a story. It embeds the face search widget.

## How do I use it?

1. Node 18 or newer; no dependencies to install.
2. Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

```bash
node -e "import('./src/client.mjs').then(async m => console.log(m.normalise(await new m.FaceApiClient().search('me.jpg'))))"
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## How does it work in this stack?

A dependency-free ES module client using `fetch` and `FormData` (Node 18+): rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. Endpoint, key and field name come from environment variables you set from the provider's docs.

## Anything that can go wrong?

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Is it okay to run searches on anyone?

No. A match is a lead; confirm with a second independent source. Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Is there more?

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

## License

MIT
