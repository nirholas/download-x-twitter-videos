# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

An X/Twitter video downloader that runs as a Cloudflare Pages app: a static page plus three Pages Functions that extract every MP4 variant of a public post. See `README.md`.

- Homepage: https://xactions.app/video
- Source: https://github.com/nirholas/download-x-twitter-videos
- License: Apache License 2.0 (see the LICENSE file)

## Repository layout

- `public/index.html`: the page (works without JavaScript through a form POST). `public/_redirects` serves it at `/video`.
- `functions/api/video/extract.js`, `download.js`, `extract-form.js`: the three endpoints.
- `src/edgeExtractor.js`: the extraction lanes (syndication, fxtwitter, optional guest-token GraphQL) and URL validation. Plain `fetch`, no Node built-ins.
- `src/edgeHttp.js`: CORS and JSON helpers.
- `tests/`: vitest suites. `plugins/x-video-downloader/` and `.claude-plugin/`: the Claude Code plugin.

## Setup

```bash
npm install
```

Node `^22.20.0 || >=24.5.0` (see `engines`).

## Commands

| Task | Command |
|---|---|
| dev (port 8788) | `npm run dev` |
| test | `npm test` |
| deploy | `npm run deploy` (Cloudflare Pages) |

Run the tests before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Rules specific to this repo

- `/api/video/download` must stay restricted to `ALLOWED_MEDIA_HOSTS` over HTTPS. Never turn it into a general proxy.
- Redirect targets built from request data (the Referer path in `extract-form.js`) must stay same-origin paths.
- `TWITTER_BEARER_TOKEN` is an optional secret read from the environment. Never commit it.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/download-x-twitter-videos/issues
- Questions and ideas: https://github.com/nirholas/download-x-twitter-videos/discussions
- Security issues: report privately at https://github.com/nirholas/download-x-twitter-videos/security/advisories/new, never in a public issue.
