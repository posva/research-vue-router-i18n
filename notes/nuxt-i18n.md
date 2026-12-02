# @nuxtjs/i18n and Vue Router

Repo: `repos/nuxt-modules_i18n` (shallow clone of `main`, commit `c867354`). All paths below are relative to that repo.

## 1. Architecture overview

The module produces locale routes at **build time** by duplicating every page route once per locale. The runtime then works with this route table by doing string operations on route names and paths.

### Build time (`src/pages.ts`, `src/routing.ts`, `src/kit/gen.ts`)

1. Hook `pages:extend` (or `pages:resolved`) receives the `NuxtPage[]` tree (`src/pages.ts:106`).
2. Custom paths come from three sources and are normalized into `page.meta.i18n` (`src/pages.ts:466`):
   - `pages` config in `nuxt.config` (keyed by route name or file path),
   - `defineI18nRoute({ paths, locales })` macro. The module **parses the SFC and evaluates the argument with `new Function`** (`src/pages.ts:564-625`),
   - `definePageMeta({ i18n: { paths, locales } })` (meta wins).
3. `localizeRoutes()` (`src/routing.ts:176`) calls `localizeSingleRoute()` (`src/kit/gen.ts:117`) for each route. For each locale it clones the route, prefixes the path with `/<locale>`, renames it `name___<locale>`, prefixes aliases, and recurses into children (the children get the locale suffix too).
4. Strategy decides the variants:
   - `prefix`: `/en/about` (`about___en`), `/fr/about` (`about___fr`). The unprefixed `/` index is kept as an extra route (`src/pages.ts:138-141`).
   - `prefix_except_default`: `/about` (`about___en`), `/fr/about` (`about___fr`).
   - `prefix_and_default`: `/about` (`about___en___default`), `/en/about` (`about___en`), `/fr/about` (`about___fr`).
   - `no_prefix`: no duplication (unless domains are used).
5. Experimental `compactRoutes` (`src/routing.ts:194-271`): routes with no custom paths and all locales become one route `/:locale(en|fr|ja)/about`, which keeps the base name and gets `meta.__i18nCompact = true`.
6. A side table is generated, `#build/i18n-route-resources.mjs` (`src/pages.ts:59-68`, collector `src/routing.ts:27-78`): plain path to localized path per locale, reverse map, disabled paths. The server uses it because it has no router.
7. `meta.i18n` object form is removed from the manifest after use (`src/pages.ts:447`).
8. Typed routes: a **second** `vue-router/unplugin` context is created with the non-localized pages, and the generated `.d.ts` is rewritten with a regex to rename `RouteNamedMap` to `RouteNamedMapI18n` (`src/pages.ts:238-332`). Then `TypesConfig.RouteNamedMapI18n` is augmented and a full family of `RouteLocation*I18n` types is re-declared (`src/gen.ts:139-226`).

### Runtime

- `RoutingContext` (`src/runtime/routing/context.ts`) wraps the router and implements `localePath`, `localeRoute`, `switchLocalePath`, `getRouteBaseName` by:
  - string split of the name on `___` to get the base name (`src/runtime/kit/routing.ts:22-24`),
  - string concat to make `name___locale` and probing with `router.hasRoute()` (`src/runtime/routing/utils.ts:12-28`, `context.ts:84-105`),
  - for paths, string prefixing `/locale` + path, or scanning `router.options.routes` (`utils.ts:41-61`),
  - finally `router.resolve()`.
- Locale detection from a route = split route name on `___`, or read the first path segment (`src/runtime/kit/routing.ts:48-77`).
- Redirects: a global Nuxt route middleware `locale-changing` (`src/runtime/plugins/route-locale-detect.ts:33-43`) detects the locale, loads messages, and redirects via `navigateTo` to `switchLocalePath(...)`.
- Server redirect: a Nitro hook `onBeforeRender` (`src/runtime/server/plugin.ts:99-143`) uses a **second, private `createRouterMatcher`** filled with the paths from the generated resources (`src/runtime/shared/matching.ts:23-83`) to know if a path is a page and to map it to the localized path.
- Domains with `*_default` strategies: the route table is pruned and rewritten per host in `router.options.routes` (`src/runtime/router.options.ts`, `src/runtime/routing/domain.ts:71-88`). If the app replaces `routes`, a fallback uses `removeRoute`/`addRoute` on the live router (`domain.ts:95-127`).
- Localized dynamic params (`useSetI18nParams`) are stored by **mutating `router.currentRoute.value.meta`** under the key `nuxtI18nInternal` (`src/runtime/routing/head.ts:130-149`).
- `NuxtLinkLocale` wraps `NuxtLink` and passes `localeRoute(to, locale)` as `to` (`src/runtime/components/NuxtLinkLocale.ts:75-83`).
- `SwitchLocalePathLink` wraps a NuxtLink in HTML comments, and on SSR a plugin **regex-replaces the `href` in the rendered HTML** after render (`src/runtime/plugins/switch-locale-path-ssr.ts`), because params set by `useSetI18nParams` arrive after the link is rendered.

## 2. Use cases supported

1. Locale prefix in URL with 4 strategies (prefix, prefix_except_default, prefix_and_default, no_prefix).
2. Translated paths per locale (`/about` vs `/a-propos`), static and dynamic segments, nested routes. Per-locale disable (`locales: ['en']`) or fully disabled (`i18n: false`).
3. `localePath(nameOrPathOrObject, locale?)`: get the URL of a route for the current or another locale.
4. `localeRoute()`: same, returns a resolved route.
5. `switchLocalePath(locale)`: URL of the current page in another locale. Keeps params, query, hash.
6. Translated **param values** per locale (slug `my-post` vs `mon-article`) with `useSetI18nParams({ en: { slug }, fr: { slug } })`.
7. `getRouteBaseName(route)`: name without locale suffix (for comparisons, typed routes).
8. SEO: `useLocaleHead()` creates `hreflang` alternate links for each locale, canonical link (query filtered), `og:locale`, `<html lang dir>`.
9. Locale detection (cookie, `Accept-Language`, navigator, path, domain) and redirect on root, on non-prefixed paths, or always. Root redirect option. SSR redirects with status codes.
10. Domain locales: one domain per locale (`differentDomains`) or several locales per domain (`multiDomainLocales`), with a per-domain default locale (unprefixed on its own domain).
11. Typed routes with base names (`localePath({ name: 'about' })` typed).
12. `NuxtLinkLocale` and `SwitchLocalePathLink` components.
13. SSG/prerender of all locale paths.

## 3. Router touch points

Hack level: L = normal public API use, M = workaround on public API (string protocols, probing, duplication), H = internals, private API, mutation, or re-implementation.

| file:line                                                                                        | what                                                                                                                                                                              | why                                                                                                                                                                                      | hack                                                                    |
| ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `src/kit/gen.ts:117-160`                                                                         | Clone every route per locale, prefix path, suffix name `___<locale>`                                                                                                              | The router has no notion of a "locale" or route variants. One record per locale is the only way to match `/fr/a-propos`                                                                  | M (N x locales records)                                                 |
| `src/kit/gen.ts:225-237`, `src/runtime/kit/routing.ts:22-30,50`                                  | Route name protocol `base___locale[___default]`, base name with `split('___')[0]`, locale with `split('___')[1]`                                                                  | No way to attach "this record is variant X of logical route Y" and look it up                                                                                                            | M (string protocol, collides if user names contain `___`)               |
| `src/kit/gen.ts:51-66`                                                                           | Re-implement `joinPath` and "child keeps the part after its parent's localized path"                                                                                              | Custom paths are given as absolute full paths; must compute relative child path like the router does                                                                                     | M (duplicates router path joining)                                      |
| `src/routing.ts:194-271`                                                                         | `compactRoutes`: `/:locale(en\|fr)` regex prefix, `meta.__i18nCompact`, prefix absolute children and aliases by hand                                                              | Reduce route count; no router support for a shared prefix param                                                                                                                          | M                                                                       |
| `src/pages.ts:168-217`                                                                           | Expand `/:locale(...)` routes back to concrete paths for prerender with regex                                                                                                     | Nuxt's static route extractor does not understand the regex param                                                                                                                        | M                                                                       |
| `src/pages.ts:238-332`                                                                           | Second `createRoutesContext` from `vue-router/unplugin`, `@ts-expect-error parent.insert(path, file)`, regex-rename `RouteNamedMap` to `RouteNamedMapI18n` in the emitted `.d.ts` | Typed routes must expose base names, not `about___en`; no API to emit a second named map or add a route without a file                                                                   | H (private-ish API, d.ts string rewrite)                                |
| `src/gen.ts:139-226`                                                                             | Re-declare `RouteLocationNamedI18n`, `RouteLocationResolvedI18n`, `RouteLocationAsRelativeTypedI18n`, etc.                                                                        | Router types are bound to one `RouteNamedMap`                                                                                                                                            | M                                                                       |
| `src/pages.ts:564-625`                                                                           | Parse SFC, find `defineI18nRoute`, eval its argument with `new Function`                                                                                                          | Paths must be known at build time to generate records                                                                                                                                    | M (not router, but caused by build-time duplication)                    |
| `src/runtime/routing/context.ts:84-105`                                                          | Name resolution: `getRouteBaseName(name)` then `name___locale`, `router.hasRoute()`, else compact base name with `params.locale`                                                  | No "resolve this logical route for locale X"                                                                                                                                             | M                                                                       |
| `src/runtime/routing/utils.ts:21-27`                                                             | Probe `hasRoute(name___locale___default)` then fallback to `name___locale`                                                                                                        | Which locale has a `___default` tree depends on strategy and host pruning                                                                                                                | M                                                                       |
| `src/runtime/routing/utils.ts:41-61`                                                             | `prefix` strategy: build `/locale + path` and `router.options.routes.find(r => r.path === targetPath)`                                                                            | Comment: `router.resolve` warns for non-existent paths and `hasRoute` accepts only names. Need a silent "does this path match"                                                           | H (reads `router.options.routes`, only top-level, exact string compare) |
| `src/runtime/routing/context.ts:111-121`                                                         | Detect compact records with `router.getRoutes()` + regex `/^\/:locale\(/` on `record.path`                                                                                        | No metadata lookup by name without probing                                                                                                                                               | M                                                                       |
| `src/runtime/routing/context.ts:123-162`                                                         | Path to localized path: resolve path, take base name from the result, rename, else string prefix the path                                                                         | Path-based input has to go through name to change locale                                                                                                                                 | M                                                                       |
| `src/runtime/routing/routing.ts:62-77`                                                           | Remove `path` when `name` is set before `router.resolve`; resolve twice (localized, then original)                                                                                | Presence of `path` makes `resolve()` take the path branch which skips `encodeParams()` and decodes escapes (#4079, #4098)                                                                | M (works around resolve semantics)                                      |
| `src/runtime/routing/routing.ts:93-109`                                                          | Copy route getter by getter, drop `matched`, `redirectedFrom`, `path`                                                                                                             | Nuxt's route proxy cannot be spread                                                                                                                                                      | L/M                                                                     |
| `src/runtime/routing/navigation.ts:34-40`                                                        | "Is this route unlocalized?": name has no `___`, not compact, and no `name___<code>` exists for any locale (N x `hasRoute`)                                                       | No per-record flag readable from a location                                                                                                                                              | M                                                                       |
| `src/runtime/routing/navigation.ts:42-75`, `src/runtime/plugins/route-locale-detect.ts:33-43`    | Global middleware: detect locale, load messages, `navigateTo(switchLocalePath)`                                                                                                   | Redirect `/about` to `/fr/about`. Unprefixed paths under `prefix` produce `[Vue Router warn]: No match found` before the redirect (#2935)                                                | M                                                                       |
| `src/runtime/kit/routing.ts:48-77`, `src/runtime/shared/detection.ts:22`                         | Locale from route: name suffix, else first path segment (compact routes)                                                                                                          | Locale is not a param or record property                                                                                                                                                 | M                                                                       |
| `src/runtime/shared/matching.ts:23-83`                                                           | Private `createRouterMatcher([])` with stub components fed from generated path tables, `matched[0].path` lookup, then `resolve({ params }, { path: alternate })`                  | Server (Nitro) has no router instance. Needs "is this a page" and "translate path to locale X" before render                                                                             | H (uses legacy matcher API, second route table)                         |
| `src/runtime/router.options.ts:9-19`, `src/runtime/routing/domain.ts:27-88`                      | `RouterConfig.routes(routes)` returns a per-host table: drop `___default` variants of other hosts, string-replace `^/<locale>/?` to unprefix host default                         | Default locale depends on request host; routes are static                                                                                                                                | M (string surgery on paths and names)                                   |
| `src/runtime/routing/domain.ts:95-127`                                                           | Fallback: `router.getRoutes()`, `removeRoute(name)`, rebuild alias lists from `aliasOf`, `addRoute(unprefixed)`                                                                   | When the app replaces `routes`. Known bugs (#4194): unnamed parents cannot be removed, `strict/sensitive/end` not kept on records, removed children come back, breaks with static routes | H                                                                       |
| `src/runtime/routing/head.ts:130-149`                                                            | `router.currentRoute.value.meta.nuxtI18nInternal = params`, re-applied on every `fullPath` change, guarded by "does the page still own the current route"                         | No per-location state store for "localized params of this page"; page stays mounted while next route resolves (#4129)                                                                    | H (mutates resolved meta)                                               |
| `src/runtime/routing/head.ts:72-75`                                                              | `router.resolve({ query: {} })` merged with current meta to get route without query                                                                                               | Canonical URL without query                                                                                                                                                              | L                                                                       |
| `src/runtime/kit/head.ts:182-190`                                                                | `localeRoute({ ...route, path: undefined, name: baseName })` to get canonical query                                                                                               | Same resolve path/name issue                                                                                                                                                             | M                                                                       |
| `src/runtime/plugins/switch-locale-path-ssr.ts:6-31`, `components/SwitchLocalePathLink.ts:61-76` | Comments around link, regex-replace `href` in final HTML                                                                                                                          | Localized params are known only after the page setup, link already rendered                                                                                                              | H (post-render HTML rewrite)                                            |
| `src/runtime/composable-context.ts:101-104`                                                      | Read localized params payload from a `<script data-nuxt-i18n-slp>` to hydrate                                                                                                     | Same; route meta mutation is not serialized                                                                                                                                              | M                                                                       |
| `src/runtime/components/NuxtLinkLocale.ts:45-125`                                                | Wrapper copies all `NuxtLink.props`, replaces `to` with `localeRoute()` result                                                                                                    | No hook to transform `to` in `RouterLink`/`useLink`                                                                                                                                      | M                                                                       |
| `src/runtime/plugins/preload.ts:47-51`                                                           | `router.beforeResolve` once to load full messages                                                                                                                                 | Normal                                                                                                                                                                                   | L                                                                       |
| `src/runtime/composables/index.ts:72-73`                                                         | `useRoute()` compared to `nuxtApp._route` to know if inside a page                                                                                                                | Need the route that the page renders, not the global one                                                                                                                                 | M (Nuxt private)                                                        |

## 4. Pain points and hacks, ranked

1. **Route duplication per locale + `___` name protocol.** Everything else is derived from this. Route count is pages x locales (x2 for `prefix_and_default`). Base name and locale live inside a string. Users cannot use `useRoute('login')` with typed routes (#2976). Runtime default locale cannot change without a rebuild (#4016) because the name of the default tree is baked in.
2. **No "resolve logical route X for locale L".** `localePath`/`switchLocalePath` are 3 steps: strip suffix, re-suffix, `hasRoute` probe, compact fallback, then `resolve`. Path inputs need a first `resolve` to find a name. Many bugs around `Discarded invalid param(s) "locale"` (#4002, #3702, #3978) come from switching between compact and per-locale records.
3. **No silent "does this path match" check.** `router.resolve` warns on no match, `hasRoute` only takes names. Result: scanning `router.options.routes` with exact string compare (only top level) and a separate matcher on the server. Warnings still leak (#2935, #2995, #3887).
4. **Server needs a matcher without a router.** `shared/matching.ts` builds a private `createRouterMatcher` from a generated JSON of paths with stub components, to decide redirects in Nitro before Vue renders.
5. **Per-host route tables.** `router.options.routes` rewrite and `addRoute`/`removeRoute` surgery with name/path string replace. `removeRoute` only by name, records lose `strict/sensitive/end` (#4194).
6. **Localized param values stored by mutating `currentRoute.meta`.** Plus re-apply watchers, ownership check, an HTML regex rewrite for SSR links, and a JSON payload for hydration.
7. **`resolve()` path/name ambiguity.** Must delete `path` when `name` is set to keep encoding (#4079, #4098); resolve twice on failure.
8. **Typed routes.** A second unplugin context, `@ts-expect-error` on `insert`, regex rename of the generated `.d.ts`, and a full re-declaration of location types for the base-name map.
9. **Compact routes** are a manual re-implementation of "a param prefix shared by all routes", with regex parsing back for prerender and detection by `record.path` regex.
10. **Link wrapper.** `NuxtLinkLocale` copies all props of `NuxtLink` just to transform `to`.

## 5. Vue Router improvement ideas

Ordered by expected impact. Each lists what it would delete.

### A. Runtime (dynamic) resolver with locale-aware records, no duplication

With the experimental resolver (`createFixedResolver` / `createDynamicResolver`) a record matcher can be any object with `match(path)` / `build(params)`. i18n could register **one record per page** whose path matcher takes the locale into account:

```ts
// sketch
const about = {
  name: 'about',
  path: i18nPath(
    { en: '/about', fr: '/a-propos' },
    { strategy: 'prefix_except_default', defaultLocale }
  ),
  // match('/fr/a-propos') -> { locale: 'fr' }, build({ locale: 'fr' }) -> '/fr/a-propos'
}
```

- `locale` becomes a normal param (maybe a "global"/inherited param, see B). `localePath({ name: 'about' }, 'fr')` is just `router.resolve({ name: 'about', params: { locale: 'fr' } })`. `switchLocalePath('fr')` is `router.resolve({ params: { locale: 'fr' } })` (relative to current).
- Deletes: `src/kit/gen.ts` localizers and name suffixing, `compactRoutes` (`src/routing.ts:194-271`, `src/pages.ts:168-217`), `createLocaleRouteNameGetter`, `resolveLocalizedRouteByName/ByPath` (`context.ts:84-162`), `getRouteBaseName`, `isUnlocalizedRoute`, the `RouteNamedMapI18n` typed route rename (`src/pages.ts:238-332`, most of `src/gen.ts:139-226`), and the default-locale-at-build limitation (#4016): the default locale is a runtime value of the matcher.
- Needs: the dynamic resolver to accept custom path matchers from userland, and nested records to compose with them.

### B. Params that survive navigation unless changed ("sticky" or inherited params)

Allow a param like `locale` to be kept from the current location when a target does not specify it (like relative named resolution already does for params of the same name). Today `RouterLink to="{ name: 'about' }"` loses the locale; i18n needs `NuxtLinkLocale`.

- Deletes: most of `NuxtLinkLocale.ts`, `localePath` calls in user code, the "stale `locale` param" deletions (`context.ts:91-94`, `133-137`).

### C. `router.match(path)` / `resolve` with a no-warn option, and `hasRoute` for locations

A silent check returning `null` when nothing matches.

- Deletes: `router.options.routes.find(r => r.path === targetPath)` in `src/runtime/routing/utils.ts:41-61`, warning issues (#2935, #2995, #3887), the second `resolve(route)` fallback in `routing.ts:70-76`.

### D. Standalone, serializable resolver usable on the server

Export a pure resolver (no history, no components) that can be built from the same route data and used in Nitro.

- Deletes: `src/runtime/shared/matching.ts` (private `createRouterMatcher` with stub components), the generated `i18n-route-resources.mjs` tables and their collector (`src/routing.ts:12-78`, `src/pages.ts:52-69`). Server would call `resolver.resolve(path)` then `resolver.resolve({ name, params: { locale } })`.

### E. Record groups / variants and removal by record reference

If duplication stays (vue-router v4 path), give records a stable "group" or "logical name" so the router can answer "variants of X" and "base of this record":

```ts
router.addRoute({
  path: '/fr/a-propos',
  name: 'about___fr',
  meta: { i18n: { base: 'about', locale: 'fr' } },
})
// wanted: router.getRoutes({ group: 'about' }) or record.group
```

Also: `removeRoute` should accept the record (or return value of `addRoute` already does, but unnamed records from `routes` have no handle), and normalized records should keep `strict`, `sensitive`, `end` so a record can be re-added (#4194).

- Deletes: `___` string parsing, the `hasRoute` probe loops, the fallback bugs in `domain.ts:95-127`.

### F. Per-request route table, or a `routes` option that composes

A documented way for the router (per SSR request) to choose or filter records, or let several `routes` transformers compose instead of replace.

- Deletes: `setupMultiDomainLocales` fallback (`domain.ts:95-127`) and the `router.options.routes` replaced detection. With A this goes away fully (host default locale is a runtime value in the matcher).

### G. Per-location state that is not `meta`

An official place to attach data to the current location (cleared on navigation, serializable for SSR), for example "translated params for other locales".

- Deletes: `meta.nuxtI18nInternal` mutation and watcher (`head.ts:130-149`), the ownership check. The SSR href rewrite (`switch-locale-path-ssr.ts`) stays a Nuxt concern unless links can re-render after setup, but at least the data has a home.

### H. Clear `resolve()` contract when both `name` and `path` are given

Ignore `path` when `name` is present (or throw in dev), and always encode params the same way.

- Deletes: `localized.path = undefined` workaround (`routing.ts:65-69`), and the path-vs-name dance in `head.ts`/`kit/head.ts`.

### I. `RouterLink` / `useLink` `to` transform hook

A global option like `router.options.transformLink?(to)` or a documented composable to wrap `useLink`.

- Deletes: most of `NuxtLinkLocale.ts` (prop copying, `checkPropConflicts`, external detection) and its type gymnastics (`NuxtLinkLocale.ts:128-144`).

### J. Typed routes: emit a custom named map, insert routes without files

In `vue-router/unplugin`, let a module register an extra route map (base names) or post-process the named map, and type `EditableTreeNode.insert(path, file?)` without a file.

- Deletes: `@ts-expect-error` at `src/pages.ts:259`, the second context and the regex `.d.ts` rename (`src/pages.ts:286-302`).
