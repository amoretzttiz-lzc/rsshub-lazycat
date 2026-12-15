# RSSHub for LazyCat MicroServer

Automated LazyCat LPK v2 packaging for [RSSHub](https://github.com/DIYgod/RSSHub) with bundled Redis cache and Browserless Chromium renderer.

- **Package ID**: `community.lazycat.app.rsshub`
- **Upstream Images** (direct official OCI pull, no third-party mirror rewrite):
  - `docker.io/diygod/rsshub` (date tags `YYYY-MM-DD`, synced twice weekly on Mon/Thu)
  - `ghcr.io/browserless/chromium:v2.6.0`
  - `docker.io/library/redis:8.2-alpine`
- **Automation**: Scheduled check (Mon/Thu 05:19 UTC / 13:19 CST) via [`ca-x/lazycat-github-action@v1`](https://github.com/ca-x/lazycat-github-action)
- **Privacy**: Open-source packaging templates only; no personal domains, tokens, or cache data are stored in this repository.
