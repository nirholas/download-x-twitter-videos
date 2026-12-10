# download-x-twitter-videos

download-x-twitter-videos is an open-source X/Twitter video downloader that runs as a Cloudflare Pages app: paste the URL of a public post that contains a video, and it returns every MP4 quality for you to save, with no login, no database and no backend server. It also exposes the same extraction as a small JSON API.

Live at **https://xactions.app/video**. Extracted from [XActions](https://github.com/nirholas/XActions) with its commit history intact.

```bash
npm install
npm run dev        # http://localhost:8788
curl -s -X POST http://localhost:8788/api/video/extract \
  -H 'content-type: application/json' \
  -d '{"url":"https://x.com/SpaceX/status/1732824684683784516"}'
```

**Your responsibility.** Videos belong to the people who posted them. You are responsible for having the right to download, keep or reuse anything you save with this tool. It only reads public posts, is not affiliated with X Corp, and uses undocumented public endpoints that X can change or block at any time.

## How it works

```
public/index.html            the page (works without JavaScript via a plain form POST)
functions/api/video/
  extract.js                 POST /api/video/extract       { url } -> every MP4 variant
  download.js                GET  /api/video/download      streams the MP4 with a filename
  extract-form.js            POST /api/video/extract-form  no-JS fallback, redirects to the best MP4
src/edgeExtractor.js         the extraction lanes (plain fetch, no Node built-ins)
src/edgeHttp.js              CORS + JSON response helpers
```

Extraction tries each lane in order and returns the first success:

1. **X's public syndication endpoint.** No auth, returns the widest quality ladder.
2. **fxtwitter.** Independent third party, alive when syndication rate-limits.
3. **Guest-token GraphQL.** Richest metadata. Runs only when `TWITTER_BEARER_TOKEN` is set.

Successful extractions are cached at the edge for an hour per post ID. The download proxy only accepts `video.twimg.com` and `pbs.twimg.com` URLs, so it can never act as an open proxy.

## Run locally

Requires Node `^22.20.0 || >=24.5.0` (see `engines` in `package.json`).

```bash
npm install
npm run dev        # http://localhost:8788 (also served at /video)
npm test
```

The API call above responds with (trimmed):

```json
{
  "tweetId": "1732824684683784516",
  "username": "SpaceX",
  "videos": [
    { "url": "https://video.twimg.com/...1920x1080...mp4", "quality": "1080p", "width": 1920, "height": 1080, "bitrate": 10368000, "contentType": "video/mp4" }
  ]
}
```

Variants are sorted best first. Each is labeled by its longest side (1920 is 1080p, 1280 is 720p, 640 is 480p, 480 is 360p), so a 640x360 file shows as 480p. Pass any variant to `/api/video/download?url=<mp4>&author=<handle>&tweetId=<id>` to get it back as an attachment named `<handle>_<id>.mp4`.

Errors return `{ "error": "..." }` with `400` (bad URL), `404` (no video in the post), or `502` (every lane failed).

## Deploy

```bash
npx wrangler login
npm run deploy                                        # creates the Pages project on first run
npx wrangler pages secret put TWITTER_BEARER_TOKEN    # optional, enables lane 3
```

CORS allows `https://xactions.app` and `https://www.xactions.app` (see `src/edgeHttp.js`). Same-origin use needs no change; add your origin there if another site calls the API from the browser.

## FAQ

### How do I download a video from X or Twitter?

Open https://xactions.app/video, paste the post URL (an `x.com` or `twitter.com` link containing `/status/<id>`), and click the quality you want. Without JavaScript the page posts a plain form and redirects you to the best MP4.

### Does it need a login or an X account?

No. The first two lanes (X's public syndication endpoint, then fxtwitter) need no credentials. An optional third lane uses X's guest-token GraphQL API and only runs if the operator sets a `TWITTER_BEARER_TOKEN` secret on their own deployment.

### Which endpoints does it call?

For each extraction, from the edge: `cdn.syndication.twimg.com/tweet-result`, then, if that fails, `api.fxtwitter.com` (a third-party service that receives the handle and post ID), then, only with a bearer token configured, `api.x.com` (`guest/activate.json` and the `TweetResultByRestId` GraphQL query). Downloads are streamed from `video.twimg.com` or `pbs.twimg.com` through `/api/video/download`.

### What qualities and formats do I get?

Every MP4 variant the post carries, best first, with width, height, bitrate and a quality label (4K, 1440p, 1080p, 720p, 480p, 360p or the raw longest side). HLS playlists (`.m3u8`) are dropped because they cannot be saved as a file. What is available depends on what the poster uploaded.

### Can I download from private accounts or posts without video?

No. It reads public posts only. A post with no video returns 404 `No video found in this tweet`; if every lane fails it returns 502 and asks you to retry in a minute, since the upstream endpoints rate-limit.

### Is it legal to download videos from X?

That depends on the video, your jurisdiction and what you do with the file. The tool does not check rights for you. See the responsibility note at the top, and respect the poster's copyright and X's terms.

### Is the download proxy an open proxy?

No. `/api/video/download` only accepts HTTPS URLs on `video.twimg.com` and `pbs.twimg.com`, and the extract endpoint caches results at the edge for an hour per post ID.

### How do I run or deploy my own copy?

`npm install && npm run dev` runs it locally on port 8788. `npx wrangler login && npm run deploy` publishes `public/` and `functions/` to Cloudflare Pages under the name `download-x-twitter-videos`. Add your site to the allowed origins in `src/edgeHttp.js` if another origin calls the API from a browser.

### Is there a Claude Code plugin?

Yes. `plugins/x-video-downloader` adds a skill that calls the xactions.app API, and `.claude-plugin/marketplace.json` lists it.

## License

Apache-2.0. See [LICENSE](LICENSE). Not affiliated with X Corp.

<!-- three.ws:growth -->
## Support the project

If download-x-twitter-videos saves you time, **[star it on GitHub](https://github.com/nirholas/download-x-twitter-videos)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=download-x-twitter-videos%3A%20Download%20X%2FTwitter%20Videos%20Free&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fdownload-x-twitter-videos) · [Share on Bluesky](https://bsky.app/intent/compose?text=download-x-twitter-videos%3A%20Download%20X%2FTwitter%20Videos%20Free%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fdownload-x-twitter-videos) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fdownload-x-twitter-videos) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fdownload-x-twitter-videos&t=download-x-twitter-videos%3A%20Download%20X%2FTwitter%20Videos%20Free) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fdownload-x-twitter-videos&title=download-x-twitter-videos%3A%20Download%20X%2FTwitter%20Videos%20Free)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/download-x-twitter-videos` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/download-x-twitter-videos/issues) or [start a discussion](https://github.com/nirholas/download-x-twitter-videos/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/download-x-twitter-videos)](https://github.com/nirholas/download-x-twitter-videos/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
