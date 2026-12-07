# ValveCalm

Sleep sounds for people with mechanical heart valves.

ValveCalm matches the tick and thump of your own valve, then hides it with a soft, personal mix of
tick rain, distant thunder and pink noise. Works with regular headphones, a pillow speaker or
bone conduction headphones. Free, no ads, no sign-up.

**Use it:** https://valvecalm.org

On a phone, open the link and add it to your home screen (iPhone: Share > Add to Home Screen;
Android: menu > Install app). It then opens full screen with its own icon and works offline.

## Files

- `index.html`: the whole app (no build step, no server, no tracking)
- `favicon.ico`, `favicon.svg`, `favicon-*.png`: browser tab icon (heart only, for small sizes)
- `manifest.webmanifest`, `*.png`, `icon.svg`: app name and home-screen icons
- `og-image.png`, `robots.txt`, `sitemap.xml`: link previews and search engines
- `sw.js`: offline support. Bump `CACHE` when publishing changes so installed copies update.

## Versioning

ValveCalm is in beta (0.x). The version shows at the bottom of the About tab and comes from
`VERSION` in `index.html`. Each published change bumps it (0.9.1, 0.9.2, …), sets `CACHE` in
`sw.js` and `version.json` to match (the app compares `version.json` with its own `VERSION`
and offers an Update button when they differ), and names the version in the commit message. 1.0 will mark the end of the beta.
