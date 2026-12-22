🌐 [Tiếng Việt](N%E1%BB%99i-dung-v%C3%A0-website-c%C3%B4ng-khai)

## Start with the cms template

```sh
pnpm create bieberkit mysite --template cms --db postgres
```

It adds `apps/site` (a server-rendered TanStack Start website), a `forms` module for public forms, and these plugins: pages, categories, tags, menus, seo, theme, redirects, privacy, media.

In the admin, editors write pages with a block editor, build menus, set SEO fields and redirects. The site renders them with a sitemap, `robots.txt`, a preview for drafts, one address per language (`/en/...`, `/vi/...`) and a cache that is cleared when content changes.

- The template starts with one language, `en`. Add others to `locales.supported`, or `/vi/...` answers `404`. A publication can only be written in a language that the site serves (`locales.supported`), and a site with more than one language lists them also in `apps/site/src/locales.ts`.
- The sitemap is served only when the site runs with `APP_ENV=production` and `SITE_URL`.
- `pnpm check` reports 4 warnings about personal data with no retention rule (forms and consent). Decide how long you keep it before you go live.

## Content documents

Rich content is stored as blocks, never as raw HTML:

```ts
{ version: 1, blocks: [ /* paragraph, heading, list, image, ... */ ] }
```

```ts
import { createContent } from '@bieberkit/content';

const content = createContent();
const document = content.parse(input);   // strict: refuse bad input on write
const html = content.html(document);     // lenient: skip what cannot be drawn
```

Videos are limited to YouTube and Vimeo. To add your own block, use `defineBlock({ type, schema, render })` and give it to `createContent({ blocks: [...] })`.

## Public routes

The public site calls the API like any client. A route for visitors is declared with `public: true`; it has no user and gets a rate limit. Return only what a visitor may see, and validate strictly. The `forms` module of the template is a worked example.

## Add your own public pages

`apps/site` is your code. Add routes under `apps/site/src/routes/`. Keep secrets on the server side of the site.

Reference: [content](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/content.md), [composition](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/composition.md), [public forms](https://github.com/kieutrongthien/bieberkit/blob/main/docs/modules/public-forms.md).

---

<sub>BieberKit 1.0.0. This wiki is generated: an edit made here is overwritten by the next publish.</sub>
