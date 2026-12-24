# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

# @infinitetoken/site-kit

A Nuxt 4 layer shared by Jay's Nuxt sites: InfiniteToken-WWW (www.infinitetoken.com), Games-Web (games.infinitetoken.com) and JayDeaton-Web (jaydeaton.com). Created 2026-11-13, when Lumber shipped on Windows and Linux and the games and Swirlio headed to Google Play: each site showed platforms its own way (InfiniteToken-WWW a row of Apple-logo badges plus a separate "Download on ..." link list, Games-Web App Store and Google Play buttons, jaydeaton.com text links), so Jay chose one shared layer over copying, and named it (a layer rather than a narrow package, so `useSectionNav` and `LogoStack.vue`, copied between the sites today, can move in later).

## Commands

```bash
npm run lint       # eslint .
npm run fix        # eslint . --fix
npm run typecheck  # vue-tsc --noEmit
npm test           # Vitest (test/), happy-dom, @vitejs/plugin-vue
npm run verify     # lint + typecheck + test; CI runs this
npm run release:patch / :minor / :major   # Jay's release flow: bump, tag, push; the tag publishes
```

## Layout

- `nuxt.config.ts` is the layer's config (empty) and the package's `main`. Write `main` without a leading `./`: with `./nuxt.config.ts`, npm 11 left the file out of the tarball although `package-json/no-redundant-files` says `main` is always packed, so the layer would have published without its config.
- `app/` is the layer's source (Nuxt 4's default `srcDir`, for layers too): `app/components`, `app/composables` and `app/utils` are auto-imported in every site that extends it, and `public/` is served, always under `public/site-kit/` so nothing lands on a site's own paths (a layer `favicon.ico` at the root would have shown the rings on jaydeaton.com). `./platforms`, `./games` and `./apps` are also exported for a site's data files, which import its types (`import type { Platforms } from '@infinitetoken/site-kit/platforms'`). The package ships TypeScript and SFCs as source; Nuxt transpiles layers.
- Components import each other explicitly (`PlatformChips` imports `PlatformIcon`), so the tests can mount them without Nuxt.

## Platform chips

- `Platforms` is `Partial<Record<'web' | 'ios' | 'android' | 'mac' | 'windows' | 'linux', PlatformLink>>`. A link is `https://...` (a store listing or download page, opened in a new tab), `/...` (a page on the same site), or `'soon'` (a dashed chip with no link: a platform the product is coming to). Store listings are linked only once live; the site-alignment skill checks each game against the stores.
- `ios` is labelled "iPhone and iPad". Chips list live platforms first, then `'soon'` ones, each in `PLATFORMS` order.
- The icons are device shapes from Lucide (ISC, notice in `LICENSE`), not brand logos: Apple's trademark rules keep its logo off third-party pages outside its official badges, and the old InfiniteToken-WWW badges used it.
- Styling is scoped plain CSS driven by `currentColor` (`color-mix` for borders and hover), so a site sets one text color on the component and it fits dark-only InfiniteToken-WWW and Games-Web and light/dark jaydeaton.com without Tailwind scanning `node_modules`.
- The caption defaults to "Available On" (Title Case, Jay's rule for UI copy).

## Logo and section nav (2026-11-20, Jay)

- Moved in from www and the games site, which kept identical copies by hand: `LogoStack.vue` (Games-Web copied it 2026-10-22, when Jay chose copying over a shared package "while there are two"), now loading `/site-kit/brand/ring.svg`, and `public/site-kit/brand/`: `logo.svg` (the ring stacked three times, one ring `1022 * 19/96 * 0.75` = 152 units below the last, LogoStack's spacing), `ring.svg`, and the favicons (`favicon.svg` the logo centered in a square, `favicon.ico` 48px and `favicon.png` 192px rendered from it). jaydeaton.com has its own favicons. The sites link the favicons from `app.head` and redirect `/favicon.ico`.
- `useSectionNav` (`app/composables/`) is the three sites' copies merged: www's and the games site's (a hero first, so nothing current until a section reaches the nav) and jaydeaton.com's (`firstIsTop: true`: the first section is the top of the page, current from the start, its tab scrolling to the very top). Each site had kept its copy "in step" by hand. Its tests came from jaydeaton.com's `sectionNav.test.ts`. The header markup stays in each site: www's and the games site's are alike but carry their own tabs and button, and jaydeaton.com's is another design.

## Game icons (2026-11-20, Jay)

- The three sites drew each game's icon their own way from their own copies: www the app icon in a rounded square (CardTastic's still the black icon from before its felt came back on 2026-11-05), the hub and jaydeaton.com the transparent splash art, except jaydeaton.com's HexFleet, its app icon as a tile. Jay: "there shouldn't be any differences at all", so the icons and the component that draws them live here.
- `GAME_ICONS` (`app/utils/games.ts`, also exported as `./games` for the sites' data files) maps each game's slug to an `AppIconImage`; the images are in `public/site-kit/games/` (Nuxt serves a layer's `public/`, so the sites' builds carry them; `files` ships `public`). The rule, Jay's: a game whose app icon is the same in light and dark mode is drawn as that icon, a tile (HexFleet's `icon.png`, and the light icons of AtlasTastic, CardTastic and How Big?, whose dark ones are the same picture); one whose icon changes with the mode is drawn as its transparent `splash-dark.png` (Hangman, DuelTastic, PuckTastic), and Swirlio, whose white spiral vanishes on white, carries its black `light-splash.png` as `light`. Each is `sips -Z 192` of the game repo's file: render it again when a game's icon or splash changes, and a test pins which games are tiles (HexFleet, AtlasTastic, CardTastic, How Big?).
- `AppIcon` is jaydeaton.com's old `AppIcon.vue` moved here, in plain CSS: a tile is rounded to 22% with a faint ring (black 5% on light, white 10% on dark). `color-mode="auto"` (jaydeaton.com) draws both images and lets `:root.dark` pick one, as @nuxtjs/color-mode sets the class (`classSuffix: ''`); the default, `'dark'`, draws only `src`, since www's @nuxt/ui can put a `light` class on `<html>` although the site is dark-only. Its style block isn't scoped (BEM names) so the `:root.dark` rules reach it.
- **AlphaTastic (2026-12-22):** `GAME_ICONS.alphatastic`, its orange A (AlphaTastic's `splash-dark.png`, new 2026-11-29), replaced `hangman`, whose gallows the sites had kept showing after Hangman became AlphaTastic on 2026-11-25. The old slug and image are gone, so a site moves its card to the new one with the upgrade.
- **AtlasTastic (2026-12-22):** `GAME_ICONS.atlastastic`, after AlphaTastic, is a tile, Texas lifted out of the map in color: `sips -Z 192` of its `icon-light.png`, with no `light`, since its dark icon is the same picture (Jay, 2026-12-22, 0.9.1). For a few hours before that (0.9.0) its dark icon was the map at night, drawn here with the day one as `light`. Rendered again on 2026-12-23 for the icon with the sea floor. The games site carried its own copy in `public/images/tastic/` until 0.9.0.
- A new game gets its slug in `GAME_SLUGS` (in the sites' order), its image, and its entry, then a release; each site then points its card at `GAME_ICONS.<slug>`.
- **How Big? (2026-12-16, Jay):** not a game (a true-size map comparison, on the App Store since 2026-12-05), but Jay put it with Swirlio ("it's not quite a web app, it fits more with swirlio"), so the sites list it with the games and its icon is `GAME_ICONS.howbig`, between the Tastic games and Swirlio (the two apps alphabetically). Since 2026-12-22 (0.9.2) it's a tile, `sips -Z 192` of HowBig's `assets/images/light-icon.png`, its new app icon, the same picture in light and dark, rendered again on 2026-12-23 for the icon with the sea floor. Until 0.9.2 its icon changed with the mode, so it was drawn as its transparent `dark-splash.png` (Africa over Greenland).
- **Apps (2026-11-20, Jay):** `APP_ICONS` (`app/utils/apps.ts`, exported as `./apps`, images in `public/site-kit/apps/`) does the same for Lumber and SlingScan, by the same rule. Both are tiles: Lumber's iPhone app uses `dark-icon.png` for light and dark (its blocks on near-black), SlingScan has one `icon.png`. Until then www drew both app icons in its own rounded squares, and jaydeaton.com drew SlingScan's as a tile but Lumber as Jay's transparent redraw of the blocks (2026-10-21, from Lumber's `splash-icon.png`), which the rule replaced with the app icon. **Web tools, CashierFu and the older apps** (2026-11-20, Jay: "Put the web tools' icons in Site-Kit too ... why is it missing a bunch of stuff") went into `APP_ICONS` the same day, so www and jaydeaton.com keep no app icons of their own. A full-bleed icon is a tile, a transparent glyph or round logo is drawn bare. Sources, each `sips -Z 192`: GraPDF and SnaPDF from `GraPDF-Web` and `SnaPDF-Web`'s `public/icon-512.png`, TrimBox and MapFolio from their repos' `public/icon-512.png`, Pixelated rendered from `Pixelated-Web/public/icon.svg` with `@resvg/resvg-js` (jaydeaton.com's choice: its `icon-512.png` puts the P on a gray PWA tile, which www had shown), and CashierFu (cashierfu.com's `/icons/icon-192.png`), Barcoder, Metronomia and Pixel Designer from www's old copies, the only ones on hand. Where the two sites had differed, jaydeaton.com's documented choice won: MapFolio's glyph as its icon-512 draws it, and Pixelated's bare P. Expo Starter's icon stays on jaydeaton.com, the only site that shows it.
- **Crumby (2026-12-16, Jay),** the day it went live on the App Store: its app icon changes with the mode (toasted bread on near-black in dark, light bread on off-white in light), so by the games' rule it's drawn as `sips -Z 192` of Crumby's `assets/images/dark-splash.png` (dark bread, tan crust, teal pin), which reads on light cards too, so it carries no `light`. It sits after CashierFu in `APP_SLUGS`, alphabetical after the paid apps like www's cards.

## Dependencies

TypeScript is on 6.x on purpose: typescript-eslint 8.72.2 (the newest, 2026-11-13) only supports TypeScript below 6.1 and crashes on 7.0 (`ts-api-utils` reads `TypeFlags.Intrinsic`). Move to 7 when typescript-eslint's peer range allows it. Everything else is on its latest.

## Release

Tag-based like the other `@infinitetoken` packages: `publish.yml` runs `npm publish` on `v*` tags with npm trusted publishing (configured on npmjs.com for `infinitetoken/Site-Kit` and `publish.yml`). 0.1.0 was published by hand on 2026-11-13, the first publish of a new package; setting up trusted publishing before the package existed left npm's `0.0.0-stage` placeholder version ("Temporary package placeholder for staged publishing"), which no `^` range matches. The three sites depend on `^0.1.0`. To try a change in a site before releasing it, `npm pack` here and install the tarball there (a `file:../Site-Kit` folder link would load this repo's own Vue), then restart its dev server, which caches the old copy.