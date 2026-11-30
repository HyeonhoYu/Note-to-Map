# Notes to Map

Type rough notes into the box at the bottom. Each new note rewrites a clean document on the left and redraws a mind map or infographic on the right.

Free for everyone, no account needed. The page picks the best engine available:

| Engine | Where it runs | Cost | Notes |
|---|---|---|---|
| On-device AI | The visitor's own computer (Chrome built-in Gemini Nano) | Free | Desktop Chrome with a capable computer only. English notes work best. |
| Cloud AI | Your Cloudflare Worker, calling the Gemini API free tier | Free (no billing account) | Shared daily limit across all visitors. |
| Basic | The browser, no AI | Free, unlimited | Groups notes into topics and draws the map, but does not rewrite sentences. |

In **Auto**, the page uses on-device AI if it is already installed, otherwise cloud AI, otherwise basic mode. Visitors can also pick an engine.

## Files

- `index.html`: the whole web page
- `worker.js`: the Cloudflare Worker that keeps the Gemini API key secret (do not need to be in the repo, but it is safe to keep: it has no key in it)
- `assets/frog/`: Frog Baby character images used around the page
- `assets/fonts/`: Fredoka and Nunito fonts, self-hosted
- `assets/js/html-to-image.js`: small MIT-licensed library used for Copy as image and Download as PNG
- `assets/js/docx.min.js`: MIT-licensed library used for Download Word (.docx), loaded only when someone clicks it
- `favicon.ico`, `favicon-16.png`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`: browser tab icon, phone home-screen icon
- `og-image.png`: the preview image shown when the link is shared (1200 x 630)

The share preview and canonical link point to `https://hyeonhoyu.github.io/Note-to-Map/`. If your repository has a different name, search `index.html` for `Note-to-Map` and change those four lines.

## Setup

### 1. Put the page on GitHub Pages
1. Create a repository named `Note-to-Map` and upload everything in this folder, keeping the `assets` folder structure.
2. Settings > Pages > Deploy from branch > `main` / root.
3. Your site will be at `https://YOURNAME.github.io/REPO/`.

At this point the page already works in basic mode (and on-device mode where supported).

### 2. Get a Gemini API key (free tier)
1. Go to Google AI Studio and create an API key.
2. **Do not link a billing account to that Google Cloud project.** Without billing, the free tier simply stops when its limit is reached, so you can never be charged.

### 3. Deploy the Worker
1. Cloudflare dashboard > Workers & Pages > Create > Worker > name it (for example `notes-to-map`) > Deploy.
2. Edit code > replace everything with the contents of `worker.js` > Deploy.
3. Settings > Variables and Secrets:
   - `GEMINI_API_KEY` (Secret): your key
   - `ALLOWED_ORIGINS` (Text): `https://YOURNAME.github.io`
   - `ACCESS_CODE` (Secret, optional): a class code, if you want only your students to use the cloud AI
   - `GEMINI_MODEL` (Text, optional): defaults to `gemini-3.5-flash-lite`. If that model is not on the free tier for your key, pick one that is in AI Studio.
4. Copy the Worker URL, for example `https://notes-to-map.YOURNAME.workers.dev`.

The Workers free plan is enough; no card is required.

### 4. Connect the page to the Worker
At the top of the script in `index.html`:

```js
const CONFIG={
 CLOUD_URL:'https://notes-to-map.YOURNAME.workers.dev',
 ACCESS_CODE_REQUIRED:false   // set true if you set ACCESS_CODE
};
```

Commit, wait a minute for Pages to update, and you are done.

## Features

- Several maps per browser (My maps), a welcome tour with templates, click-to-edit text with autosave
- Copy with formatting, copy as image, PNG, Word (.docx), print or save as PDF
- Visitors can add their own free Gemini key in Settings. It is stored only in their browser and sent only to Google, so heavy users do not use up the shared limit.
- Notes typed in quick succession are sent as one request, and unchanged notes are never sent twice.

## Updating the Worker

When `worker.js` changes, open the Worker in Cloudflare, click Edit code, replace everything with the new file and click Deploy. Your secrets stay as they are. The current version tries several Gemini models in turn (each has its own free limit) and can also use a free Groq key if you add `GROQ_API_KEY`.

## Safety and privacy

- The API key lives only in the Worker as a secret. It never appears in the page or the repository. Never paste a key into `index.html`.
- The Worker builds the prompt itself and caps note length, so it cannot be used as a general free AI relay. It also limits each visitor to 40 requests per hour (change with `RATE_PER_HOUR`).
- On the Gemini free tier, Google may use submitted content to improve its products. Tell students not to type personal or sensitive information when cloud AI is on. On-device and basic modes never send notes anywhere.
- Notes are saved only in each visitor's own browser.
