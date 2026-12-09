# @froq/og-covers-layer

Headless Nuxt layer for **nuxt-og-image v7** share cards (Takumi renderer): the module config,
the font pipeline that keeps Han glyphs on a card, cover precedence, and the props contract.
It ships **no card template** — the share card is a site's own design, so it lives in the site.

## Use

Pin the layer as a dependency and extend the installed package. Extending a `github:` spec in
`extends` instead of the package makes Nuxt fetch a second, identical copy into
`node_modules/.c12`, and the two are free to drift apart.

```jsonc
// package.json
"dependencies": {
  "@froq/og-covers-layer": "github:0froq/og-layer#v0.3.0"
}
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@froq/og-covers-layer'],
  site: {
    url: 'https://your-worker.workers.dev', // absolute `og:image` origin
    name: 'your-site',
  },
  devtools: { enabled: true }, // OG Image tab in DevTools
})
```

Import `countCardWords` from `@froq/og-covers-layer/card-words` in host `nuxt.config` hooks.

## Your card

Provide `app/components/OgImage/Paper.takumi.vue` in the site. `defineOgImage(ogComponentName(page), …)`
resolves that name, and the props come from `paperFields()`:

| Prop          | Type      | Notes                                             |
| ------------- | --------- | ------------------------------------------------- |
| `title`       | `string`  | Frontmatter title, falls back to the site name     |
| `description` | `string`  | `cardDescription(frontmatter, siteDescription)`    |
| `evergreen`   | `boolean` | Evergreen note, drawn as a small label             |
| `created`     | `string`  | `YYYY-MM-DD`                                       |
| `updated`     | `string`  | `YYYY-MM-DD HH:mm`                                 |
| `words`       | `number`  | `countCardWords()` result                          |

Default every prop so the DevTools panel can preview the template without a page.

Frontmatter `ogImage.component` swaps the template; `ogImage.props` adds pass-through props
(`ogExtraProps()` returns them).

## Card colors

Keep site taste in `app.config`, and declare the shape in the site (the layer no longer does):

```ts
// app.config.ts
export default defineAppConfig({
  ogCovers: {
    mark: 'froQ', // bottom-right watermark
    colors: { title: '#1a1917', description: '#5c5a54', paper: '#f4f2ec', border: '…', mark: '…', meta: '…', evergreen: '…' },
  },
})
```

## Site-specific values

| Setting            | Where                                | Purpose                                          |
| ------------------ | ------------------------------------ | ------------------------------------------------ |
| Share image origin | `site.url` (Nuxt Site Config)        | Absolute `og:image` / `twitter:image` host       |
| i18n `baseUrl`     | `i18n.baseUrl`                       | Match `site.url` when using `@nuxtjs/i18n`       |
| Canonical origin   | host `useShareMeta` / `canonicalUrl` | `og:url` (often a different domain than images)  |
| Public share files | `runtimeConfig.public.publicFiles`   | Image paths under `public/` for cover precedence |

## Cover precedence

For each content entry:

1. Frontmatter `cover` (https URL or existing `public/` path)
2. Frontmatter `ogImage.url`
3. `public/covers/<collection>/<locale>/<slug>.png` when present
4. Generated card via `defineOgImage` (the site's `Paper.takumi.vue`)

`ogImage: false` skips the generated image.

The generated card draws frontmatter `description` under the title (`paperFields(page, siteDescription)`
falls back to the site description). Pass it from the site:

```ts
defineOgImage('Paper', {
  title: () => paperFields(page, siteDescription).title,
  description: () => paperFields(page, siteDescription).description,
})
```

## Content pages

Auto-imported helpers from this layer:

- `contentOgOverride`, `explicitContentCover`, `paperFields`, `cardDescription`, `ogComponentName`, `ogExtraProps`
- `countCardWords` — import `@froq/og-covers-layer/card-words` in `nuxt.config` hooks

## Fonts

The layer registers the recommended stack for a paper card: EB Garamond 400 roman (title) and
italic (watermark), plus Noto Serif SC (Han). It ships no mono face: a card that sets a meta line
brings its own, so this layer never loads a face nothing draws. Page CSS keeps the
`chinese-simplified` cut of Noto Serif SC: one file, with common Han and the usual punctuation
(em dash, fullwidth marks, middle dot, brackets). Share cards also receive every `unicode-range`
slice of the full weight-400 face, so a character that cut omits — U+6E9E 溞 in `透明溞不是老鼠` —
still draws. A site that wants different faces replaces `fonts.families`, but keep the whole list
(a `provider: 'none'` entry per system face) or `@nuxt/fonts` downloads stand-ins for the card.

The OFL notice for EB Garamond ships in `public/fonts/EB-Garamond-OFL.txt` (font license only;
layer source is MIT).

## Migrating from v0.2

The card moved out of the layer:

- `app/components/OgImage/Paper.takumi.vue` → `app/components/OgImage/Paper.takumi.vue` in the site
- `app/app.config.ts` (`ogCovers` defaults) → the site's `app.config.ts`
- `app/types/og-covers.d.ts` (`ogCovers` appConfig shape) → the site

Nothing else changed, so carrying those three files into the site keeps the output identical.

v0.3.2 drops two faces nothing drew any more: Instrument Serif (the old title face) and Geist
Mono (the old meta face). A card that needs a mono line registers its own, e.g. a Latin cut of
the site's mono in `public/fonts/` plus an `@font-face` at an absolute URL, which is what the
froQ site does.

## License

Layer source code is [MIT](LICENSE). EB Garamond used on share cards is under SIL OFL-1.1
(`public/fonts/EB-Garamond-OFL.txt`).

Pin releases with the dependency spec: `github:0froq/og-layer#v0.3.0`.
