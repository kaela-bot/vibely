# VIBELY — Discover Your Vibe

A mobile-first, static quiz website starter. No backend, paid API, account system or build step is required.

## Included
- Responsive editorial-style homepage and quiz explorer
- 15 original quizzes across Personality, Aesthetic, Fantasy and Knowledge
- Multiple-choice quiz engine, progress indicator and results
- Downloadable result cards (generated in the browser) and native share / clipboard fallback
- Favorites and recent quiz history using localStorage
- Dark/light theme and English/Indonesian interface toggle
- About, Contact, Privacy and Terms starter pages
- Basic page metadata and robots.txt / sitemap.xml

## Run locally
Open `index.html` in a local static server. For example, in a terminal:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

Some browsers restrict `fetch()` from `file://`, so use a local server rather than opening the file directly.

## Publish free with GitHub + Cloudflare Pages
1. Create a GitHub repository named `vibely`.
2. Upload the contents of this folder (not the ZIP file itself) to the repository root.
3. In Cloudflare, open Workers & Pages → Create → Pages → Connect to Git.
4. Select the repository. Choose **None** as the framework preset.
5. Leave Build command empty. Set Build output directory to `/` (or the repository root, depending on the current dashboard UI).
6. Deploy. Cloudflare will provide a free `*.pages.dev` address.

## Before public launch
- Search for `YOUR-SITE.pages.dev` and replace it with your real Pages URL in canonical tags and sitemap.xml.
- Replace `hello@yourdomain.example` with a contact email you control.
- Review the Privacy and Terms pages. They are starter templates, not legal advice.
- Test all quiz routes, language toggle, sharing and mobile layout.
- Add analytics or advertising only after updating the privacy disclosures and reviewing the provider's rules. Do not use deceptive ads, popups or forced redirects.
- If applying for an advertising account while under 18, a parent/guardian must own and manage the account according to the provider's requirements.

## Notes
- The quizzes are entertainment, not psychological or scientific assessments.
- Favorites, history, language and theme are stored in the visitor's browser only.
- This version does not use external quiz APIs or send answers to a server.
