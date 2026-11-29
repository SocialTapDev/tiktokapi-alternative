# TikTokApi and tiktok-scraper alternative: TikTok data with the SocialTap API

Working code for the SocialTap guides for TikTokApi and tiktok-scraper users. Each program calls the published SocialTap SDK, catches the errors the endpoint can return by their classes and, on a list, walks its pages with a page and a credit guard.

Get an API key at https://socialtap.dev/signup/. Every account starts with 100 free credits.

## Python: replacing TikTokApi

TikTokApi needs a headless browser, an ms_token from your own TikTok cookies and usually a proxy, and it still breaks when TikTok changes its signatures. Here is the same data from one request.

The guide: [TikTokApi Alternative: TikTok Data in Python Without Playwright](https://socialtap.dev/guides/tiktokapi-alternative/)

```sh
cd python
pip install -r requirements.txt
export SOCIALTAP_API_KEY=<your key>
python tiktok_posts.py
```

## Node.js: replacing tiktok-scraper

The tiktok-scraper npm package hasn't had a release since 2021 and returns zero posts today. Here is the same TikTok data in Node.js, from one request, with no session cookie.

The guide: [tiktok-scraper Alternative: TikTok Data in Node.js That Works](https://socialtap.dev/guides/tiktok-scraper-alternative/)

```sh
cd node
npm install
export SOCIALTAP_API_KEY=<your key>
node tiktok_posts.mjs
```

The code here is generated from the SocialTap SDK's own examples, so it matches the published package.
