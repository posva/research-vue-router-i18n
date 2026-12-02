# nuxt-i18n-micro: Vue Router integration notes

Repo: `research-i18n/repos/s00d_nuxt-i18n-micro` (shallow clone, latest main). Paths below are relative to that root.

## Overview of architecture

Two-phase design. The router is the single source of truth at runtime.

1. **Build time: `packages/route-strategy`** (Nuxt `pages:resolved` hook, `src/module.ts:785`).
   `RouteGenerator.extendPages()` replaces the `NuxtPage[]` in place with localized records
   (`packages/route-strategy/src/route-generator.ts:77-97`, `generate.ts:129-350`). Per page:
   - Locales whose tree equals the page as written share ONE record: `/:locale(de|fr)/about`, named `localized-about`.
   - Locales with a custom path (or a different child tree) get their own record: `/:locale(de)/ueber-uns`, named `localized-about-de`.
   - The default locale (`prefix_except_default`, `prefix_and_default`) keeps the original unprefixed record and name.
   - Extra records: `redirect-<name>` records for `prefix` (original URL to `/en/custom`), unprefixed "host default" records for multi-domain, aliases for the original path and for percent-encoded variants of non-ASCII paths.
   - Every localized record gets `meta.i18n = { name: <base name>, locales: [...], noMeta?, original?, paths? }`.
     The runtime reads only this meta, never the name convention (`generate.ts:12-14`, `:205`).
2. **Runtime: `packages/path-strategy`** (`I18nPathStrategy`, `strategy.ts`). Built from `router.getRoutes()` once
   (`buildIndex`, `strategy.ts:676-714`): `base name -> locale -> record name`. Every answer (`localeRoute`,
   `switchLocaleRoute`, `getRouteBaseName`, `shouldReturn404`, `getClientRedirect`) is "one Map lookup + one
   `router.resolve`". For a URL input it "probes" the router with several candidate paths.
3. **Nuxt runtime** (`src/runtime`): plugin `01.plugin.ts` creates the strategy with the app router
   (`createI18nStrategy(router, config)`, generated template `src/module.ts:232-275`). Guards in
   `utils/i18n-navigation.ts` load dictionaries. SSR plugin `06.redirect.ts` does 404s and locale redirects;
   client global middleware `i18n-redirect.global.ts` does the same in SPA navigations.
4. **Build-time router for prerender**: `src/localized-paths.ts:112-157` creates a real `createRouter({ history:
   createMemoryHistory(), routes })` with stub components `{}` only to run the same strategy over generated pages
   during `prerender:routes`.
5. **Plain Vue: `packages/vue`** (`@i18n-micro/vue/router`). Very thin and NOT based on path-strategy.
   The user writes the locale routes by hand; the adapter strips/adds a locale prefix by string operations.

## Use cases supported

- 4 strategies: `prefix_except_default` (default), `prefix`, `prefix_and_default`, `no_prefix`. Plus `hashMode`.
- Custom localized paths per page and locale: `globalLocaleRoutes: { about: { de: '/ueber-uns' } }` or
  `$defineI18nRoute({ localeRoutes })` in the page (statically extracted from SFC source, `src/define-i18n-route.ts`).
- Per-page locale restriction (`locales: ['en','de']`), page opt-out (`false`), `excludePatterns`.
- Nested routes with custom child paths (relative or absolute), with warning when the child leaves its parent.
- Translated slugs: `$setI18nRouteParams({ de: { slug: 'roter-schuh' } })` feeds `switchLocalePath`.
- `localePath`, `localeRoute`, `switchLocalePath`, `switchLocaleRoute`, `$switchLocale`, `$switchRoute`, `getRouteBaseName`.
- Locale detection and redirects: cookie, `Accept-Language`, state; SSR 302 and client middleware.
- 404 rules: wrong prefix (`/en/about` under `prefix_except_default`), disabled locale, unknown locale-like segment
  (`customRegexMatcher`), locale not allowed for page, unlocalized page with a prefix.
- Case/encoding respelling: `/DE/about` and `/%64e/about` redirect to `/de/about`.
- Multi-domain (`baseUrl` per locale, `DomainPathStrategy`): links to other hosts become absolute URLs.
- SEO head (`hreflang`, canonical) from `switchLocalePath` for each locale.
- Per-page translation chunks loaded in `beforeEach`, applied in `afterEach`.
- `noPrefixRedirect` under `no_prefix`: redirect the original path to the locale's custom path.

## Router touch points

Hack level: 0 = normal public API, 1 = public API used in a workaround way, 2 = relies on internals / undocumented
behavior / string manipulation, 3 = re-implements router logic or patches globals.

| file:line                                                | what                                                                                                                                                          | why                                                                                                                                                     | hack |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| `packages/route-strategy/src/generate.ts:129-350`        | Duplicates every page into N records (shared `/:locale(a\|b)` + one per custom-path locale + unprefixed default + redirect records)                           | No way to give one record several localized paths keyed by a param, or to match a locale prefix outside the record                                      | 2    |
| `generate.ts:132`                                        | Builds `/:locale(de\|fr)/...` path strings by concatenation                                                                                                   | Locale prefix must live inside every record path                                                                                                        | 1    |
| `generate.ts:90-109` `uniqueNames`                       | Renames generated names that collide (`-2`, `-3`)                                                                                                             | "vue-router keeps one record per name, so a generated name that repeats silently drops a page"                                                          | 1    |
| `generate.ts:205`                                        | `meta.i18n = { name, locales }` on every localized record                                                                                                     | Needs to group records by page; there is no record grouping concept                                                                                     | 1    |
| `generate.ts:209-229`, `paths.ts:88-99` `encodedVariant` | Adds percent-encoded aliases for static non-ASCII segments (`/über` + `/%C3%BCber`)                                                                           | Router does not match an encoded URL against a non-ASCII static segment                                                                                 | 2    |
| `generate.ts:316-320`                                    | Adds the original path as alias of the custom-path default record, marks `meta.i18n.original`                                                                 | So the redirect middleware can find the page from its old URL                                                                                           | 1    |
| `generate.ts:333-338`                                    | `redirect-<name>` records `/about -> /en/about-custom`                                                                                                        | Static redirect; under `prefix` nothing is unprefixed                                                                                                   | 0    |
| `generate.ts:289`                                        | `meta.i18nStub` marks Nuxt routeRules stub records                                                                                                            | Cannot tell a stub from a real unnamed page by the record                                                                                               | 1    |
| `paths.ts:26-37` `normalizeRouteKey`                     | Regex converts Nuxt file syntax and vue-router syntax (`:id()` -> `:id`, `[...slug]` -> `:slug(.*)*`) to a lookup key                                         | Custom paths keyed by page path or name; no parser for path syntax is exposed                                                                           | 2    |
| `paths.ts:72-78` `rulePattern`                           | Regex turns a route path into a nitro routeRule pattern (`/a/:rest(.*)*` -> `/a/**`)                                                                          | Nitro rules need the URL patterns of localized pages                                                                                                    | 2    |
| `strategy.ts:689`                                        | `record.path.matchAll(/:(\w+)/g)` to get param keys                                                                                                           | `RouteRecordNormalized` does not expose the parsed param keys                                                                                           | 2    |
| `strategy.ts:692`                                        | `record.path.includes('(.*)')` to detect catch-all                                                                                                            | No `isCatchAll` / score info on records                                                                                                                 | 2    |
| `strategy.ts:690`                                        | `record.path.startsWith('/de/')` to detect own-prefixed records                                                                                               | Locale only encoded in the path string                                                                                                                  | 2    |
| `strategy.ts:194-224`                                    | Index built from `router.getRoutes()`, cached in a `WeakMap` keyed by `router.options.routes` identity + record count, else a signature string of all records | Rebuilding per SSR request is costly; no stable id or version of the route table                                                                        | 3    |
| `strategy.ts:170-176` `setRouter`                        | Deletes the cache keyed by `options.routes` when a router is set                                                                                              | "routes added with addRoute leave options.routes as it was"                                                                                             | 2    |
| `strategy.ts:200-203`                                    | Reads `router.options.strict / sensitive` into the cache key                                                                                                  | Cached `router.resolve` answers depend on them                                                                                                          | 2    |
| `strategy.ts:248-260` `probe`                            | Replaces `console.warn` with a no-op around `router.resolve` in dev                                                                                           | "Resolves a URL that may match nothing, without vue-router's dev 'No match found' warning"                                                              | 3    |
| `strategy.ts:240-246`                                    | `try { router.resolve(to) } catch { return null }`                                                                                                            | `resolve` throws for unknown name or missing params; no non-throwing variant                                                                            | 1    |
| `strategy.ts:282-310` `matchPage`                        | Up to 2 + N `router.resolve` calls per URL: the path, the path without its prefix, `/${code}${path}` for each locale group; plus a URL cache of 1000 entries  | Find "which page is this URL in any locale form". No reverse lookup from URL to logical page                                                            | 3    |
| `strategy.ts:134` comment                                | Path match "25-50 us at 1000 records against 2.5 us by name"                                                                                                  | Linear matcher; they prefer named locations and cache everything                                                                                        | perf |
| `strategy.ts:130-140` `byPath`                           | Drops `name` and `params` when the resolved path has `%`                                                                                                      | "The router encodes params only for a location without path, yet goes by name when it has one": reusing a resolved route as raw location double-decodes | 2    |
| `strategy.ts:658-667` `ownName`                          | Ignores `name` when `path` does not match `fullPath`                                                                                                          | `{ ...route, path }` spreads keep a stale `name`; router prefers `name`                                                                                 | 2    |
| `strategy.ts:364-374`                                    | Only caches `resolve({name, params})` when all params given                                                                                                   | "the current route's params fill missing ones inside router.resolve", so the result depends on the current route                                        | 2    |
| `strategy.ts:154`, `:546-558`, `:617-627`                | Folds locale case, redirects `/DE/about` to `/de/about`                                                                                                       | `/:locale(de)` matches case-insensitively by default; locale in param is not canonical                                                                  | 2    |
| `strategy.ts:312-318` `isDeclaredAlias`                  | Reads `matched[].aliasOf` to know if the URL hit a user alias                                                                                                 | Needs to keep the alias URL on switch                                                                                                                   | 1    |
| `strategy.ts:621`                                        | `probe(path).matched.at(-1).path` compared with the first segment                                                                                             | Distinguish `pages/FR/about.vue` from a locale prefix in another case                                                                                   | 2    |
| `strategy.ts:493-506` `getCurrentLocale`                 | Locale from `route.params.locale`, else first path segment string, else default                                                                               | Locale is a param on some records and a literal segment on others                                                                                       | 2    |
| `strategy.ts:488-490`                                    | Strips `localized-` prefix and `-<locale>` suffix from a name                                                                                                 | Fallback when the name is unknown to the index                                                                                                          | 2    |
| `strategy.ts:85-93` `splitUrl`                           | Own URL split into path, query (`routeQuery`), decoded hash                                                                                                   | Needs URL parts without resolving (and without the warning)                                                                                             | 2    |
| `strategy.ts:106-128` `OFF_ORIGIN`, `sameOrigin`         | Rewrites `//evil` to `/evil` in generated links                                                                                                               | Stripping a prefix or filling a catch-all can create `//host`                                                                                           | 1    |
| `src/localized-paths.ts:112-125`                         | `createRouter({ history: createMemoryHistory(), routes })` with `component: {}` at build time                                                                 | Need a matcher (no app, no history) to compute localized prerender URLs                                                                                 | 2    |
| `src/runtime/utils/i18n-navigation.ts:140-166`           | `beforeEach`: computes locale, may redirect, loads dictionary chunk, stores it in a `WeakMap` keyed by `to`                                                   | Load must run before render                                                                                                                             | 0    |
| `i18n-navigation.ts:105-110`, `:168-202`                 | `afterEach`: applies the loaded chunk only when the navigation committed                                                                                      | "A guard is too early: a later guard can abort, and the router cancels a pending navigation for a duplicate of the current page without running one"    | 1    |
| `i18n-navigation.ts:144`                                 | Reads `to.matched.at(-1).meta.i18n.paths` to redirect under `no_prefix`                                                                                       | Custom path per locale lives in meta                                                                                                                    | 1    |
| `i18n-navigation.ts:185-187`                             | `from.matched.at(-1).instances.default` and `MutationObserver` on `document` to know when the old page left the DOM                                           | No signal for "old view unmounted" with transitions; keys of the leaving page must stay                                                                 | 3    |
| `i18n-navigation.ts:171-174`                             | Compares `to.path !== from.path`, not names                                                                                                                   | "Nuxt clears `name` on the current route before its hydrating replace"                                                                                  | 1    |
| `src/runtime/utils/i18n-api.ts:50-53`                    | Hardcoded `DUPLICATED = 16`, `ABORTED = 4`                                                                                                                    | Avoids a runtime import of `NavigationFailureType`                                                                                                      | 2    |
| `i18n-api.ts:102-104`                                    | Pushes a URL string when a trailing slash rule is on                                                                                                          | "A route object loses a trailing slash in router.resolve"                                                                                               | 1    |
| `i18n-api.ts:138-143`                                    | `router.replace({ ...named, force: true })` under `no_prefix`                                                                                                 | Same URL, other locale: needs a re-navigation without a new history entry                                                                               | 1    |
| `i18n-api.ts:106-111`                                    | Drops the hash from `currentRoute` during hydration                                                                                                           | Server never sees the hash; avoid hydration mismatch                                                                                                    | 1    |
| `i18n-api.ts:156-158`                                    | Detects Nuxt `serverPathFallback` abort by probing the switched path                                                                                          | Navigation to an unmatched URL becomes a document load                                                                                                  | 1    |
| `src/runtime/plugins/01.plugin.ts:123-139`, `:273`       | After SSR render, regex-rewrites `<a class="switcher-locale-xx" href>` in the HTML                                                                            | Layout switcher renders before the page's async setup calls `$setI18nRouteParams`; translated params are not part of route state                        | 3    |
| `src/runtime/utils/i18n-api.ts:301-318`                  | `setI18nRouteParams` bound to the page route; ignores calls when `page.path !== router.currentRoute.value.path`                                               | Late async calls from a page that was left                                                                                                              | 1    |
| `src/runtime/plugins/06.redirect.ts:48-52`, `:71-75`     | SSR: `shouldReturn404` then reads `router.currentRoute.value.matched.length` and `router.getRoutes().length === 0`                                            | 404 and "is this a page" decisions on the server                                                                                                        | 1    |
| `src/runtime/middleware/i18n-redirect.global.ts:57-59`   | Client redirect through `navigateTo` with own `query`/`hash` copy                                                                                             | Same decision as SSR                                                                                                                                    | 0    |
| `packages/vue/src/router/adapter.ts:12-48`               | `router.resolve(to).fullPath`, then `localizedPath()` string prefix strip/add (`packages/core/src/link.ts:172-184`); `push(...).catch(() => {})`              | Plain Vue has no route generation; user routes are hand written `/:locale(de)?/about`                                                                   | 2    |
| `packages/vue/playground/src/routed.ts:21-37`            | Every page written twice (unprefixed + `/:locale(...)` prefixed), locale set from `to.path` in `beforeEach`                                                   | No helper to localize a route table                                                                                                                     | 1    |

## Pain points / hacks ranked

1. **Route duplication per locale group** (`generate.ts`). A site with P pages and L locales with custom paths ends
   with up to P x (L + 2) records plus aliases. Every record carries `meta.i18n` so the runtime can group them back.
   Name collisions must be fixed by hand (`uniqueNames`). This is the root of most other hacks.
2. **No reverse lookup "URL -> logical page, any locale"** (`strategy.ts:282-310`). They probe the router with
   up to 2 + N candidate paths per URL, swallow throws, silence warnings, and cache 1000 URLs. The comment at
   `strategy.ts:134` measures 25-50 us per path match at 1000 records vs 2.5 us by name.
3. **Silencing the "No match found" warning by patching `console.warn`** (`strategy.ts:248-260`). A clear sign
   that `router.resolve` lacks a quiet "try" mode.
4. **Caching the index across SSR requests by `router.options.routes` identity** (`strategy.ts:194-224`), with a
   full record signature fallback and an `addRoute` caveat. A route table has no version or stable identity.
5. **Parsing `record.path` strings with regex** for param keys, catch-all, own locale prefix
   (`strategy.ts:689-692`, `paths.ts:26-78`). The parsed path (keys, optional, repeatable, score) is internal.
6. **Location ambiguity when reusing resolved routes** (`byPath`, `ownName`, partial-params cache rule). `name` wins
   over `path`, params are encoded only without `path`, missing params come from the current route.
7. **Translated params are not route state** (`$setI18nRouteParams` + regex rewrite of SSR HTML, `01.plugin.ts:123`).
8. **Dictionary load must wait for commit** (`beforeEach` load + `afterEach` apply + `WeakMap<to>`), plus a
   `MutationObserver` to know when the leaving page is gone.
9. **Case-insensitive locale param**: `/DE/about` matches `/:locale(de)`; they must fold and redirect.
10. **Encoded aliases for non-ASCII static segments** (`encodedVariant`).
11. **Build-time router just to match** (`localized-paths.ts:123`): `createRouter` + memory history + fake components.
12. Small: hardcoded failure type numbers, trailing slash lost in `resolve`, `push().catch(() => {})`.

Note on perf claims: the docs and benchmark (`docs/content/guide/performance*.md`, `benchmark/timings.md`) are about
translation payloads, bundle size and SSR throughput. Route count is not discussed there. The only router perf
notes are the code comments (`strategy.ts:134`, cache sizes `:720-741`). Route count grows with locales times
custom paths, and matching is linear, so they avoid matching by path and cache aggressively.

Related issues: #239 (`localePath({ name })` built paths by string ops, duplicated segments, leaked param regex;
fixed by going through `router.resolve`), #244 (wants localized paths declared in `route.meta` for routes added in
`pages:extend`), #187 (cannot `router.push` to a non-existent URL), #17 (`addRoute` path must start with `/` for
`\:locale(...)` on Windows).

## Concrete Vue Router improvement ideas

### 1. Locale (or generic) path prefix handled by the resolver, not by records

A resolver-level prefix segment with its own matcher (a set of values, optional for the default) that runs before
record matching and is exposed as a route field or param. One record per page, not one per locale group.
Deletes: most of `generate.ts` (`localePath`, `localeRecords`, `unprefixedGroups`, `uniqueNames`, the redirect
records), `getLocaleFromPath` string parsing, `probeCodes` probing loops, own-prefix detection
(`strategy.ts:690`). With the experimental resolver (`createFixedResolver` / `createDynamicResolver`) this can be a
custom `MatcherPatternPath` wrapper that strips a locale segment and forwards the rest.

### 2. Multiple localized paths per record (keyed variants)

Something like `path: { en: '/about', de: '/ueber-uns' }` or a matcher that matches any of N patterns and reports
which one matched (a `variant` key) and can build the URL for a given variant. `resolve({ name, params, variant: 'de' })`.
Deletes: the per-locale records, `meta.i18n` grouping, `buildIndex` (`strategy.ts:676-714`), `routeTo`,
`switchLocaleRoute` mostly becomes `resolve({ ...current, variant: 'fr' })`. Nested custom child paths
(`childSegment`, `joinChild`, `staysUnderParent`) become a router concern.

### 3. A quiet, non-throwing resolve / match

`router.resolve(to, { silent: true })` or `router.match(path)` returning `null` on no match and on missing
params, no dev warning. Deletes: the `console.warn` patch (`strategy.ts:248-260`), the `try/catch` wrapper
(`:240-246`), and the build-time `probe` use in `localized-paths.ts:132`.

### 4. A standalone resolver usable without a router or history

Expose the resolver (the experimental fixed/dynamic resolver) as a public, app-free object: `resolve`,
`getRecords`, `addRoute`. Deletes: `createRouter({ history: createMemoryHistory(), routes })` with `component: {}`
stubs in `src/localized-paths.ts:112-125`. Also lets nitro/server code match routes without a Vue app.

### 5. Public parsed path info on records

Expose `record.keys` (name, optional, repeatable), `isCatchAll` / score, and a `buildPath(params)`.
Deletes: `record.path.matchAll(/:(\w+)/g)` and `includes('(.*)')` (`strategy.ts:689-692`), `rulePattern` and
`normalizeRouteKey` regexes (`paths.ts`), the name/path string building that caused #239.

### 6. A route table version / change event

`router.routesVersion` (incremented on `addRoute` / `removeRoute`) or an `onRoutesChange` hook, plus a stable id for
a route table shared by many per-request routers (or share one compiled resolver across SSR requests).
Deletes: the `WeakMap` keyed by `options.routes`, the record count guard, `signatureOf` (`strategy.ts:194-224`,
`:716-734`), and the `setRouter` cache drop (`:170-176`).

### 7. Clear rules for reusing a resolved location as raw input

Document or add a helper: `toRaw(resolved)` that gives a safe location (path XOR name+params), and do not mix
current params into a named resolve unless asked. Deletes: `byPath`, `ownName`, `isPathOf`, and the
"complete params only" cache rule (`strategy.ts:130-140`, `:364-367`, `:658-667`).

### 8. Navigation commit hook for async side data

A guard that runs after all guards pass and before the commit (like `beforeResolve` but guaranteed not to be
cancelled by a later guard), or data loaders. Lets them load and apply translations in one place.
Deletes: the `WeakMap<to, target>` and the split load/apply in `i18n-navigation.ts:118-202`. The
`MutationObserver` for the leaving view (`:40-68`) would need a "previous view unmounted" signal from `RouterView`.

### 9. Smaller ones

- Export `NavigationFailureType` values as constants that tree-shake (or document the numbers): deletes
  `DUPLICATED = 16`, `ABORTED = 4` (`i18n-api.ts:50-53`).
- Match percent-encoded URLs against non-ASCII static segments (decode before compare, or encode static
  segments at compile time): deletes `encodedVariant` aliases (`paths.ts:88-99`, `generate.ts:225`).
- Case-sensitive param regex per param, or a canonical value: the `/DE/about` folding and redirect logic
  (`strategy.ts:154`, `:546-627`).
- Keep the trailing slash when resolving an object location under `strict`: deletes `withSlashRule`
  (`i18n-api.ts:102-104`).
- Per-route "extra params" for the target of a locale switch (translated slugs) could be route state that SSR
  knows before render: would delete the HTML regex rewrite (`01.plugin.ts:123-139`). This is more of a
  data-loading problem (the slug comes from async page data), so data loaders may cover it.

## Short code excerpts

Silencing the warning (`packages/path-strategy/src/strategy.ts:248-260`):

```ts
public probe(to: RouteLike | string): ResolvedRouteLike | null {
  if (isProduction()) return this.resolve(to)
  const warn = console.warn
  console.warn = () => {}
  try {
    return this.resolve(to)
  } finally {
    console.warn = warn
  }
}
```

Probing every locale form of a URL (`strategy.ts:285-293`):

```ts
const forms = [path]
const locale = this.getLocaleFromPath(path)
if (locale) forms.push(path.slice(locale.length + 1) || '/')
else if (this.ctx.strategy !== 'no_prefix')
  for (const code of [...this.index.probeCodes, ...others]) forms.push(`/${code}${path === '/' ? '' : path}`)
for (const form of forms) {
  const route = this.probe(form)
  ...
```

Index from records with regex on the path (`strategy.ts:689-692`):

```ts
const keys = Array.from(record.path.matchAll(/:(\w+)/g), m => m[1]!)
const own = i18n.locales.filter(
  code => record.path === `/${code}` || record.path.startsWith(`/${code}/`)
)
const prefixed = keys.includes('locale') || own.length > 0
index.records.set(name, {
  base: i18n.name,
  locales: i18n.locales,
  keys,
  catchAll: record.path.includes('(.*)'),
  prefixed,
})
```

Cache keyed by route array identity (`strategy.ts:204-211`):

```ts
// vue-router keeps the route array it was created with: every SSR request's router has the
// same one, so it keys the table without walking the records ...
const all = this.ctx.router.getRoutes()
const routes = (this.ctx.router as { options?: { routes?: unknown } }).options
  ?.routes
const tables =
  routes && typeof routes === 'object' ? tablesOf(routes as object) : null
const tableKey = `${config}\0${all.length}`
```

Build-time router only for matching (`src/localized-paths.ts:123-124`):

```ts
const { createMemoryHistory, createRouter } = await import('vue-router')
const router = createRouter({
  history: createMemoryHistory(),
  routes: pages.map(toRecord),
})
```

Generated records for one page (docs `guide/strategy.md`):

```
// prefix_except_default, locales en (default), de, fr, globalLocaleRoutes: { about: { de: '/ueber-uns' } }
// about                 /about
// localized-about       /:locale(fr)/about
// localized-about-de    /:locale(de)/ueber-uns
```

Plain Vue: hand-written duplicated routes (`packages/vue/playground/src/routed.ts:21-27`):

```ts
const prefix = `/:locale(${localeCodes.join('|')})`
export const routes = [
  ...pages.map(({ path, name, component }) => ({
    path: `/${path}`,
    name,
    component,
  })),
  ...pages.map(({ path, name, component }) => ({
    path: `${prefix}${path ? `/${path}` : ''}`,
    name: `${name}-prefixed`,
    component,
  })),
  { path: '/:rest(.*)*', name: 'not-found', component: NotFound },
]
```
