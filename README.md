# i18n libraries and Vue Router

Research on how i18n libraries integrate with Vue Router, the hacks they need, and what Vue Router can change to make them simpler.

## Sources

| Codebase                                      | Notes                                                  | Clone                        |
| --------------------------------------------- | ------------------------------------------------------ | ---------------------------- |
| `@nuxtjs/i18n` (main, c867354)                | [notes/nuxt-i18n.md](notes/nuxt-i18n.md)               | `repos/nuxt-modules_i18n`    |
| `nuxt-i18n-micro` (main, 682fd7a)             | [notes/nuxt-i18n-micro.md](notes/nuxt-i18n-micro.md)   | `repos/s00d_nuxt-i18n-micro` |
| `vue-i18n-routing` (intlify/routing, dead)    | [notes/vue-i18n-routing.md](notes/vue-i18n-routing.md) | `repos/intlify_routing`      |
| vue-lang-router, vite-ssg i18n, vue-i18n docs | [notes/ecosystem.md](notes/ecosystem.md)               | `repos/` (3 more clones)     |

The ecosystem notes also have the tables of the related `vuejs/router` and `nuxt-modules/i18n` issues.

Outside Nuxt, there is almost nothing. Users either use the Nuxt module or write a `/:locale(en|fr)?` parent route and a `beforeEach` guard themselves. `vue-i18n-routing` was merged into `@nuxtjs/i18n` in 2023-2024 (intlify/routing#79).

## Common use cases (ranked)

1. Locale prefix in the URL (`/fr/about`).
2. Default locale without a prefix (`prefix_except_default`).
3. Keep the current locale on every link (`localePath`, `NuxtLinkLocale`).
4. Language switcher that keeps params, query and hash (`switchLocalePath`).
5. Load messages lazily in a guard before the page renders.
6. Detect the locale on the first visit and redirect.
7. Translated path segments (`/en/about`, `/fr/a-propos`) and translated slugs (dynamic params).
8. Then: hreflang and SEO head tags (one resolve per locale), SSG/prerender of all locales, one domain per locale, keep scroll and component state when the locale changes.

## Approaches

| Approach                                | Used by                                 | Good                             | Bad                                                                                                                                                                          |
| --------------------------------------- | --------------------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A. Optional `:locale` param on a parent | DIY, Quasar, vite-ssg, `compactRoutes`  | Few records, component is reused | No translated segments. Ambiguous with a top level `/:slug`. Relies on implicit param inheritance, which optional params already lose (#1682, #1697) and v6 removes (#2801). |
| B. One record per locale                | `@nuxtjs/i18n`, vue-i18n-routing, micro | Translated paths                 | pages x locales records (#2132). Locale encoded in the name (`about___fr`). Typed routes leak suffixes. Page remounts and scrolls to top on locale switch.                   |
| C. One alias per locale                 | vue-lang-router                         | One name per page                | Same matcher cost as B. A named location cannot target an alias, so a guard redirects after the click.                                                                       |

nuxt-i18n-micro mixes A and B: one `/:locale(de|fr)/about` record for the locales without a custom path, plus one record per locale with a custom path.

All the approaches try to model one thing that the router does not have: **one logical route that has a locale dimension**.

## Hacks (ranked by how common and how fragile)

### 1. Locale encoded in the route name

`about___fr`, `about___en___default`. Every library gets the base name back with `name.split('___')[0]`, builds the target name with string concatenation, and uses `router.hasRoute()` to check it.

- Typed routes break. `@nuxtjs/i18n` runs a second unplugin context and renames `RouteNamedMap` to `RouteNamedMapI18n` with a regex on the generated `.d.ts` (`src/pages.ts:238-332`).
- User code must compare base names, not `route.name`.
- Symbol names become `symbol.toString()` (vue-i18n-routing).
- Duplicate names make `addRoute` silently replace a route (nuxt-modules/i18n PR #4131). micro has a rename step for this.

### 2. No quiet way to match a path

`router.resolve()` warns "No match found" in dev and throws for unknown names. The libraries need "does this path exist in locale X?" all the time.

- `@nuxtjs/i18n` scans `router.options.routes` with `r.path === '/fr/about'` (`src/runtime/routing/utils.ts:41-61`). The comment says why: _"`router.resolve` prints warnings when resolving non-existent paths and `router.hasRoute` only accepts named routes"_. This only finds top level static paths. The warnings still leak (#2935).
- nuxt-i18n-micro replaces `console.warn` with a no-op around `router.resolve` (`packages/path-strategy/src/strategy.ts:254`).
- vue-i18n-routing catches `e.type === 1`, a number from the internal `ErrorTypes` enum (`compatibles/routing.ts:262`). micro also hardcodes `NavigationFailureType` numbers (16, 4).

### 3. A second matcher for the server and build time

Nitro redirects and prerender need matching without a router or history.

- `@nuxtjs/i18n` builds two `createRouterMatcher([], {})` instances from a generated path table (`src/runtime/shared/matching.ts:24-29`).
- nuxt-i18n-micro creates a full `createRouter` with memory history and `component: {}` stubs at build time (`src/localized-paths.ts:123`).

### 4. Reverse lookup from a URL to the same page in another locale

`switchLocalePath` and `localePath('/about')` must find the logical page behind a URL, then build the URL for another locale.

- micro can call `router.resolve` 2 + N times for one URL and caches 1000 URLs. A code comment measures 25-50 us per path match at 1000 records, against 2.5 us by name.
- vue-i18n-routing parses with ufo, resolves, strips the suffix, rebuilds a named location and resolves again.
- micro and vue-i18n-routing use regexes on `record.path` to find param keys, catch-alls and the locale prefix.

### 5. Resolved locations used again as input

The libraries spread `route` back into `router.resolve()` and hit unclear rules:

- When `name` and `path` are both present, `resolve` takes the path branch, skips `encodeParams()` and decodes escapes. `@nuxtjs/i18n` must remove `path` first (`src/runtime/routing/routing.ts:62-77`, #4079, #4098). `head.ts:186` does `{ ...route, path: undefined, name }`.
- Params that do not exist in the target record give "Discarded invalid param(s)" warnings on a locale switch (#3702, #3978, #4002).
- Nuxt's route is a proxy, so vue-i18n-routing copies it getter by getter (`routeToObject`).
- `resolve()` with an object drops the trailing slash.

### 6. Route table mutation per request or per host

- Domain locales: `@nuxtjs/i18n` rewrites names and paths with string replace in the `routes` router option. When the app also replaces that option, it falls back to `removeRoute`/`addRoute` on the live router. Known bugs (#4194): a parent without a name cannot be removed, and the re-added records lose `strict`, `sensitive` and `end`.
- micro caches its route index by the identity of `router.options.routes`, plus a record count and a signature of all records. Routes added with `addRoute` are not seen until `setRouter()` is called (`strategy.ts:170-224`).

### 7. Per-location state stored in `meta`

Translated slugs (`/en/products/shoe`, `/fr/produits/chaussure`) are stored by `useSetI18nParams` in `currentRoute.value.meta` and applied again on every navigation. For SSR, a plugin rewrites `href` values in the final HTML with a regex. micro does the same.

### 8. Link wrappers and router method wrappers

- `NuxtLinkLocale` copies all `NuxtLink` props only to change `to`.
- vite-ssg wraps `push`, `replace` and `resolve` to add the locale.
- vue-lang-router patches `router.install` and redirects in a guard after the click.
- vue-i18n-routing stores plugin state under a symbol on the router object and mutates `options.routes` in a `createRouter` wrapper.

### 9. Guard timing

Messages load in `beforeEach` and apply in `afterEach`, because a later guard can cancel the navigation (#3894: the locale is set before the navigation is confirmed). micro also uses a `MutationObserver` to know when the old page leaves the DOM.

### 10. Smaller items

- Case folding for `/DE/about`.
- Percent-encoded aliases for static non-ASCII segments.
- Default locale fixed at build time (#4016).
- `localeHead` resolves the route once per locale on every head update.

## What Vue Router already has (experimental, this branch)

- `MatcherPatternPath` is an interface with `match(path)` and `build(params)`. A custom locale-aware matcher can implement it now. For example, one record matches `/about`, `/fr/a-propos` and `/de/ueber-uns` and returns `{ locale }` as a param.
- `createDynamicResolver` has `addRoute` and `removeRoute(nameOrRecord)`. Removing a record also removes its children.
- The resolver returns `NO_MATCH_LOCATION` without a warning. The "No match found" warning is only in `router.resolve()` (`experimental/router.ts:749-751`). The resolver is reachable as `router.options.resolver`, but this is not documented as a public use.
- A resolver works without a router or history. This can replace the server matchers in hack 3.

## Fixes available today

See [fixes/README.md](fixes/README.md): hacks that released v5.5.3 APIs can replace, with code, and one router bug (`name` + `path` in `resolve()`).

## Improvement ideas

Each idea lists the hacks it removes. They are in priority order.

### P1. Locale as a matcher dimension (hacks 1, 4, 6, 10)

Ship (or document as a recipe) a path matcher that wraps another matcher and adds a prefix param with per-value path variants:

```ts
// sketch
const about = new MatcherPatternPathLocalized(
  { en: '/about', fr: '/a-propos', de: '/ueber-uns' },
  { param: 'locale', defaultValue: 'en', prefix: 'except-default' }
)
about.match('/fr/a-propos') // { locale: 'fr' }
about.build({ locale: 'de' }) // '/de/ueber-uns'
```

One record per page. One name per page, so typed routes work without a second map. `switchLocalePath` becomes `router.resolve({ name: route.name, params: { ...route.params, locale } })`. The default locale can be a runtime value.

This deletes `localizeRoutes`, the `___` name protocol, `getRouteBaseName`, `compactRoutes`, the `RouteNamedMapI18n` rename, micro's index and rename step, and the locale regexes. The page also stays mounted on a locale switch, so scroll and state can stay (approach B problems).

Open question: a generic "wrap a matcher with a prefix param" is useful beyond i18n (tenants, regions, versions). Translated segments for dynamic params (slugs) are a param parser concern, see P5.

### P2. Quiet match API (hack 2)

A public `router.match(location)` (or `resolve(loc, { silent: true })`) that returns `null` or a no-match location with no warning and no throw. Also export a tree-shakable `isNavigationFailure`-style helper for "no match" errors, so nobody compares `e.type === 1`. On the experimental router this is mostly documenting `router.options.resolver.resolve()` or exposing `router.resolver`.

This deletes the `router.options.routes` scan, the `console.warn` swap, the `e.type === 1` check and the double resolves.

### P3. Standalone resolver for server and build time (hack 3)

Document that a resolver built from the same records works in Nitro, prerender and build scripts, with no router, no history and no components. With the codegen resolver (unplugin-vue-router), the same generated module can be imported on the server.

This deletes `matching.ts`, the generated path tables and the stub `createRouter`.

### P4. Clear rules for a resolved location as input (hack 5)

- Define what `resolve()` does when `name` and `path` are both given (prefer `name`, or warn in dev).
- Add a documented way to turn a resolved route into raw input, or a helper "same route, patch params" that drops params that do not apply, with no warning.
- Keep the trailing slash when the input is an object.

This deletes the `path: undefined` spreads, `routeToObject`, and fixes #4079, #4098, #3702, #3978, #4002.

### P5. Explicit sticky or default params (hacks 7, 8, and approach A)

Implicit param inheritance is the base of the most common DIY pattern, and v6 removes it (#2801). Replace it with an explicit feature: a record (or the resolver) declares that `locale` is kept from the current location when the target does not give it. With per-locale param parsers, translated slugs can live in the param parser and not in `meta`.

This removes most uses of `localePath` and the need for `NuxtLinkLocale`, and the `meta` writes in `useSetI18nParams`. It is also needed for a safe v6 migration of approach A.

### P6. A location transform hook (hack 8)

One documented hook that runs before `resolve` for `push`, `replace`, `resolve` and `RouterLink`/`useLink`. Libraries stop wrapping router methods and link components. P5 may make it unnecessary for i18n, so do P5 first.

### P7. Route groups and better `removeRoute` (hack 6)

- Remove a group of records in one call. `removeRoute(record)` already exists on the dynamic resolver.
- Records keep `strict`, `sensitive` and `end` after `getRoutes()`, so they can be added again.
- A route table version number or change event, so caches know when to invalidate.
- Routes transformers that compose, instead of options that replace each other (Nuxt side).

### P8. Guard timing guidance (hack 9)

Document where to run locale side effects so that a later guard cannot cancel them: `beforeResolve`, `afterEach` with a failure check, or a data loader. This is docs only.

### P9. Docs

An official guide page for i18n routing: the optional `/:locale(en|fr)?` pattern, its pitfalls (absolute child paths, top level `/:slug`, passing the locale on every link), and the P1 matcher once it exists. Today the only official guidance is an example in the vue-i18n lazy loading guide.

## Suggested next steps

1. Prototype P1 as a custom `MatcherPatternPath` in the experimental resolver, in a playground. Measure the record count and the resolve cost against approach B with 100 pages x 10 locales.
2. Ask the `@nuxtjs/i18n` and nuxt-i18n-micro maintainers to check the sketch against their strategies (`prefix`, `prefix_except_default`, `prefix_and_default`, `no_prefix`, domains).
3. Decide P2 and P4 together, because both are about `resolve()` behavior and are small.
4. Design P5 as part of the v6 param inheritance work (#2801).
