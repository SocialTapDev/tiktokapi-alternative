# TikTokApi and tiktok-scraper alternative: TikTok data with the SocialTap API

Working code for the SocialTap guides for TikTokApi and tiktok-scraper users. Each program calls the published SocialTap SDK, catches the errors the endpoint can return by their classes and, on a list, walks its pages with a page and a credit guard.

Get an API key at [socialtap.dev/signup/](https://socialtap.dev/signup/?ref=gh-tiktokapi-alternative). Every account starts with 100 free credits.

## Python: replacing TikTokApi

TikTokApi needs a headless browser, an ms_token from your own TikTok cookies and usually a proxy, and it still breaks when TikTok changes its signatures. Here is the same data from one request.

The guide: [TikTokApi Alternative: TikTok Data in Python Without Playwright](https://socialtap.dev/guides/tiktokapi-alternative/?ref=gh-tiktokapi-alternative)

```sh
cd python
pip install -r requirements.txt
export SOCIALTAP_API_KEY=<your key>
python tiktok_posts.py
```

## Node.js: replacing tiktok-scraper

The tiktok-scraper npm package hasn't had a release since 2021 and returns zero posts today. Here is the same TikTok data in Node.js, from one request, with no session cookie.

The guide: [tiktok-scraper Alternative: TikTok Data in Node.js That Works](https://socialtap.dev/guides/tiktok-scraper-alternative/?ref=gh-tiktokapi-alternative)

```sh
cd node
npm install
export SOCIALTAP_API_KEY=<your key>
node tiktok_posts.mjs
```

The code here is generated from the SocialTap SDK's own examples, so it matches the published package.

## More from SocialTap

- For other libraries: [instaloader-alternative](https://github.com/SocialTapDev/instaloader-alternative) (Instaloader and instagram-private-api), [praw-alternative](https://github.com/SocialTapDev/praw-alternative) (PRAW and snoowrap), [snscrape-alternative](https://github.com/SocialTapDev/snscrape-alternative) (snscrape and twitter-scraper) and [youtube-transcript-api-alternative](https://github.com/SocialTapDev/youtube-transcript-api-alternative) (youtube-transcript-api and youtube-transcript).
- The SDKs: [TypeScript](https://github.com/SocialTapDev/socialtap-node), [Python](https://github.com/SocialTapDev/socialtap-python) and [Go](https://github.com/SocialTapDev/socialtap-go).
- [Docs](https://socialtap.dev/docs/?ref=gh-tiktokapi-alternative), [pricing](https://socialtap.dev/pricing/?ref=gh-tiktokapi-alternative) and [the changelog](https://socialtap.dev/docs/changelog/?ref=gh-tiktokapi-alternative).
