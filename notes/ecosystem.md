# i18n + Vue Router: ecosystem survey

Scope: libraries and patterns other than @nuxtjs/i18n, nuxt-i18n-micro and vue-i18n-routing (those are in the sibling notes). Data collected 2026-11-27.

Cloned repos (in `research-i18n/repos/`):

- `adbrosaci_vue-lang-router` (branch `vue-3`)
- `userquin_vite-ssg-i18n` (branch `feat/i18n-ssg-router`, never merged)
- `intlify_vue-i18n-examples` (sparse: `examples/lazy-loading`, `docs`)

## Libraries & patterns found

| Name                                                                                    | Version                         | Weekly downloads | Approach                                    | Notes                                                                                                                    |
| --------------------------------------------------------------------------------------- | ------------------------------- | ---------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `vue-i18n` (docs + `examples/lazy-loading/vite`)                                        | 11.4.24                         | ~5.07M           | required `/:locale/...` param in every path | The only "official" routing guidance. Lives in the lazy loading guide (`docs/guide/advanced/lazy.md`). No routing guide. |
| `@nuxtjs/i18n`                                                                          | 10.7.0                          | ~1.05M           | route per locale                            | Out of scope here, listed for scale.                                                                                     |
| `nuxt-i18n-micro` / `@i18n-micro/path-strategy`                                         | 4.1.4 / 2.1.0                   | ~10.2k / ~6.8k   | route per locale or prefix                  | Out of scope. `@i18n-micro/vue` (plain Vue) has ~94/wk.                                                                  |
| `vue-i18n-routing`                                                                      | 1.2.0 (2023-12)                 | ~8.2k            | route per locale                            | Out of scope. Stale, mostly pulled in by old Nuxt i18n.                                                                  |
| `vue-lang-router` (adbrosaci)                                                           | 1.3.1 (Vue 3 on `vue-3` branch) | ~270             | aliases per locale                          | Small, but the clearest example of the alias approach.                                                                   |
| vite-ssg i18n branch (userquin)                                                         | unreleased                      | n/a              | optional `/:locale?` parent                 | Shows the "wrap the router" hack. Discussion antfu/vite-ssg#58.                                                          |
| `vite-ssg`                                                                              | 28.3.0                          | ~60k             | none built in                               | Users list localized paths by hand in `includedRoutes(paths, routes)`.                                                   |
| Quasar                                                                                  | 2.36.0                          | ~600k            | none built in                               | i18n in a boot file. Users add `/:locale(...)` parent in `src/router/routes.js` and a `beforeEach` in the boot file.     |
| Ionic Vue                                                                               | 9.x                             | n/a              | none built in                               | Nothing i18n specific found for routing.                                                                                 |
| Blog/SO pattern (Phrase, Lokalise, StudyRaid, SO "Prefix routes with locale in vue.js") | n/a                             | n/a              | `/:locale?` or `/:locale(en                 | fr)?`parent +`beforeEach`                                                                                                | Most common DIY pattern. |

Packages that do not exist on npm: `vue-router-i18n`, `vue-i18n-router`, `vue-localized-router`, `vue-router-locale`, `vue-router-lang`. In practice the ecosystem is "Nuxt module or DIY".

### How each one touches the router

**vue-i18n official example** (`examples/lazy-loading/vite/src/router.ts`)

- Each route repeats `/:locale/` in its path: `{ path: '/:locale/', name: 'home' }`, `{ path: '/:locale/about', name: 'about' }`.
- Catch all `/:pathMatch(.*)*` redirects to `/${locale}`.
- `router.beforeEach` reads `to.params.locale`, checks it against `SUPPORT_LOCALES`, else redirects. It then lazy loads messages (await in the guard) and sets the i18n locale.
- No regexp on the param, so any first segment is a "locale". Validation is in the guard, not in the matcher.
- Links rely on implicit param inheritance (`{ name: 'about' }` keeps the current `locale`).

**vue-lang-router** (`src/plugin/index.js`)

- Mutates the user's route records before `createRouter()`: for each locale, it adds a translated alias with a locale prefix (`/cs/o-nas` as alias of `/about`). Translation is per path segment from a `localizedURLs[lang]` map (`{ about: 'o-nas' }`). Segments that start with `:` are kept.
- Monkey patches `router.install` to also install its own plugin and global components.
- `beforeEach` parses `to.path.split('/')[1]` to find the language, falls back to localStorage, then `navigator.languages`, then default. Redirects by building a new string path.
- `localizePath()` reverses a translated URL by calling `router.resolve(path)` and reading `matched.at(-1).aliasOf.path` to get the original path, then translates it again. Pure string work.
- `<localized-link>` only localizes string `to` or `{ path }`. Named locations are passed as is (issue adbrosaci/vue-lang-router#9), so it relies on the guard to redirect after the fact (extra navigation).
- Same component instance is reused across languages because all aliases share one record. Good for state; bad for per-locale `meta`, names and SEO.

**vite-ssg i18n branch** (`src/i18n/i18nRouter.ts`, `composables.ts`, `utils.ts`)

- Strips the leading `/` from every user route and nests all of them under one generated parent `/:locale?` with a `RouterView` render component.
- Writes i18n keys into `route.meta` (`pageI18nKey`, `titleKey`, `descriptionKey`) for head tags.
- If any top level child is dynamic (`:slug` or `*`), the optional locale becomes ambiguous, so it forces the default locale into the URL and warns. This is a direct cost of an optional first segment.
- Wraps the router: `newI18nRouter()` returns a hand-written object that copies every router method and overrides `push`, `replace` and `resolve` to inject the locale param via `router.resolve({ params: { locale } }, currentRoute)`. This relies on relative named resolution (params merge with the current route).
- `I18nRouterLink` wraps `RouterLink` and passes a resolved `fullPath` string as `to`.
- SSG: `includedRoutes` must expand `:locale?` into every locale by hand.

**Quasar / generic blog pattern**

```ts
const routes = [
  {
    path: '/:locale(en|fr|de)?',
    component: RouterView,
    children: [
      { path: '', name: 'home' },
      { path: 'about', name: 'about' },
    ],
  },
]
router.beforeEach(to => {
  const locale = to.params.locale || 'en'
  if (!SUPPORTED.includes(locale)) return { name: 'not-found' }
  i18n.global.locale.value = locale
})
```

Common pitfalls in posts: absolute child paths (`/about`) silently skip the prefix; without a regexp `/:locale?/bar` and `/:locale?/foo/bar` are ambiguous; every link and `push()` must carry the locale; `next()` style guards with an `await` for message loading.

## Common use cases ranked

Based on how often they show up in docs, posts, issues and the libraries above.

1. **Locale prefix in the URL** (`/en/about`, `/fr/about`). Read the locale from the URL and set the i18n locale in a guard.
2. **Default locale without prefix** (`/about` for `en`, `/fr/about` for others). Recommended by SEO folks. This is what makes the param optional and causes most pain (vuejs/router#1682, #1697).
3. **Keep the locale on every link** without writing it 500 times. Users rely on param inheritance, or wrap `RouterLink`, `push` and `resolve`.
4. **Language switcher**: get the same page in another locale, with the same params, query and hash (`switchLocalePath`). Needs "which route is this, without the locale" (base name, nuxt-modules/i18n#1897) and param translation (slugs differ per locale, `useSetI18nParams`).
5. **Lazy load messages before the page renders**: async `beforeEach`.
6. **Detect locale on first visit** (cookie, `Accept-Language`, `navigator.languages`) and redirect `/` to `/fr/`. Redirect loops are common (nuxt-modules/i18n#1412, #1856, #917).
7. **Translated path segments** (`/en/customer-service` vs `/nl/klantenservice`), vuejs/router#1861. Needs one record per locale or aliases.
8. **SSG / prerender all locales**: expand routes per locale (`includedRoutes`, Nuxt prerender).
9. **Head / SEO**: `hreflang` alternates and canonical URLs. Needs "resolve this route in every locale" cheaply.
10. **Domain per locale** (`example.fr`, `example.de`): different route tables per host at runtime (nuxt-modules/i18n#4194, uses `addRoute`/`removeRoute` or replaces the `routes` option).
11. **Keep page state and scroll on locale switch** (nuxt-modules/i18n#2853, #4155).

## Approaches compared

### (a) One route, optional `:locale` param

`/:locale(en|fr)?/about` or a parent `/:locale?` with children.

Pros:

- Route count stays N. Router creation cost does not grow with locales.
- One name per page. `useRoute('about')` and typed routes work unchanged.
- Switching locale is a param change: same record, so the component is reused and state is kept.
- Simple to explain. Works without any library.

Cons:

- Cannot translate path segments (`/klantenservice` vs `/customer-service`).
- Optional first segment is ambiguous with top level dynamic routes (`/:slug`). Needs a strict regexp, which must list every locale; this makes locales a build time constant unless routes are rebuilt.
- The locale must be passed on every link, or users rely on implicit param inheritance. With an optional param, inheritance does not happen when the current value is empty, and SSR links lose it (vuejs/router#1682, #1697). The v6 resolver removes implicit inheritance (#2801, section 6), which removes the main workaround.
- The default locale and "no locale" are the same thing (`params.locale` is `undefined`/`null`/`''`), so code must normalize.
- Per locale `meta` (title, translated slug) is not possible on the record.

Router features it stresses: optional params with custom regexp, param inheritance in named / relative locations, param normalization of absent optional params (`null` vs omitted, #1893), nested routes with an empty-path child, `beforeEach` with async work, ranking of optional static-vs-dynamic segments.

### (b) One route per locale, translated paths

`about___en: /about`, `about___fr: /fr/a-propos` (Nuxt style), or `about-en`, `about-fr`.

Pros:

- Paths can be fully translated, also nested children.
- Each record has its own name, so `meta`, redirects and guards can differ per locale.
- No ambiguity: every path is static apart from real params.
- Locale is known from the matched record (no param parsing).

Cons:

- N x L records. Router creation cost and memory grow linearly (vuejs/router#2132, nuxt-modules/i18n#690). SSR builds a router per request, so it hurts most there.
- Names need a suffix. User code says `about`, router knows `about___en`. Every `useRoute('about')`, `router.push({ name })`, `RouterLink`, typed routes need a translation layer (nuxt-modules/i18n#3771, #2976, #2813). Names must be unique or `addRoute` silently replaces the previous one (nuxt-modules/i18n PR #4131).
- Switching locale is a different record, so the page component is unmounted and mounted again (nuxt-modules/i18n#2853) and the default scroll behavior scrolls to top (#4155).
- Language switcher must map name `x___en` to `x___fr` and carry params. Params that do not exist in the target path trigger "Discarded invalid param(s)" warnings (nuxt-modules/i18n#3702, #3978, #4002).
- Runtime changes (domains, enabled locales) mean `addRoute`/`removeRoute` on many records. Removing records without a name is hard (#4194).

Router features it stresses: named route uniqueness, `addRoute`/`removeRoute` at runtime, router creation performance (`insertMatcher` sorting), redirects (one per locale for `/` and fallbacks), `resolve()` speed (called for every link in every locale for `hreflang`), component reuse across records, scroll behavior, typed route names.

### (c) Aliases per locale (vue-lang-router)

One record per page with translated aliases (`alias: ['/cs/o-nas', '/fr/a-propos']`).

- Keeps one name and one component instance, and supports translated paths.
- But alias records cannot be targeted by name, so a named location always resolves to the original path. Building a link in a locale needs string translation and `aliasOf` lookup.
- Active link classes and switching between aliases of the same record had bugs (vuejs/router#613).
- Still N x L matchers internally, same creation cost as (b).

## vuejs/router issues

| #    | Title                                                                              | State                | Ask                                                                                                                                                                                                                                                                   |
| ---- | ---------------------------------------------------------------------------------- | -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1861 | Localization in route paths                                                        | closed               | Same component under translated paths (`/klantenservice`, `/customer-service`) with one logical name. Asked for an API to override `push()` or route handling. Answer: use the i18n libs or override `router.push`. Follow up: how to do a lang prefix without a lib. |
| 1682 | Inheritance of optional URL parameters not working                                 | closed               | `/:locale(de\|en)?`: when the optional param is set, links built with `{ name }` drop it. Works when the param is required. Behavior is by design.                                                                                                                    |
| 1697 | Automatic inheritance of optional parameters                                       | closed (dup of 1682) | Option to inherit optional params automatically. `beforeEach` fallback does not help with SSR links (550+ links in the project). Required param is not an option because the default locale has no prefix (SEO).                                                      |
| 2132 | Router creation performance degradation when using many routes in comparison to v3 | closed               | Nuxt i18n multiplies routes per locale; SSR creates a router per request; `insertMatcher` was the hot spot. Fixed with binary insertion (#2137). Mentions a custom matcher (radix trie).                                                                              |
| 2590 | Matcher cannot resolve relative paths with i18n subdirectory                       | closed               | Nuxt i18n `prefix` + `baseURL` yields `stination-app/en` without a leading slash. Redirected to nuxt i18n (same as nuxt-modules/i18n#3887).                                                                                                                           |
| 613  | Cannot switch between aliased paths                                                | closed               | Navigation between aliases of the same record and exact active class. Relevant to the alias approach.                                                                                                                                                                 |
| 1893 | Changed behaviour for optional params                                              | closed               | Setting an optional param to `undefined` to unset it changed in 4.2. Affects "remove locale prefix" for the default locale.                                                                                                                                           |
| 1930 | Wrong routing with routes with same name but different path                        | closed               | Duplicate names silently replace the earlier route. Same root cause as nuxt-modules/i18n PR #4131.                                                                                                                                                                    |
| 2204 | Route Grouping                                                                     | closed               | Group routes for shared `meta` without a path. Similar to the pathless `/:locale?` parent need.                                                                                                                                                                       |
| 2791 | False "Conflicting files found" warning for intentional same-URL parallel routes   | open                 | Two records with the same URL on purpose. Translated routes in file-based routing can hit similar conflict checks.                                                                                                                                                    |
| 2801 | Breaking changes for v6                                                            | open                 | Section 6: named routes no longer inherit params implicitly. This breaks the most common DIY locale pattern (relying on `locale` inheritance). Needs a migration answer for i18n.                                                                                     |

Discussions: GraphQL search for i18n/locale/language in vuejs/router discussions returns nothing relevant.

Old vue-router v3 PR #1129 "addRoutes: optional parameter `overwriteNames`" (closed) was explicitly for runtime URL translation: re-add the same names with paths of the new language.

## nuxt-modules/i18n issues caused by vue-router

| #                | Title                                                                    | State         | Router cause                                                                                                                               |
| ---------------- | ------------------------------------------------------------------------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 690              | The more translations (routes) the lower performance                     | closed        | Route count x locales; router creation cost (see vuejs/router#2132).                                                                       |
| 1897             | Expose a way to get a route base                                         | closed        | No router concept of "the same route without the locale". Module adds `getRouteBaseName`.                                                  |
| 2853             | Re-use the page component when language switching changes the prefix     | open          | Different records per locale, so the component is mounted again.                                                                           |
| 2935             | Vue Router warning "No route found" when redirecting on no prefix        | open          | Redirect target resolved before the locale route exists / warning noise from `resolve()`.                                                  |
| 2976             | useRoute('login') expects 'login__LOCALE'                                | closed        | Suffixed names leak into typed routes.                                                                                                     |
| 3771             | useRoute needs suffix to work                                            | open          | Same as 2976 with Nuxt 4.                                                                                                                  |
| 2813             | Support typed routes inside localePath()                                 | closed        | Typed route names do not know the locale mapping.                                                                                          |
| 3582             | Multiple route aliases per language for the same page                    | open          | Custom paths per locale plus aliases per locale do not compose.                                                                            |
| 4204             | compactRoutes: absolute alias on nested child is not locale-prefixed     | closed        | Absolute aliases on children bypass the parent prefix.                                                                                     |
| 4177             | Route alias on the domain's own locale is lost with differentDomains     | closed        | Alias handling when route tables are rebuilt per domain.                                                                                   |
| 3702, 3978, 4002 | "Discarded invalid param(s)" on language switch                          | closed        | Params from the current route are carried into a target route that does not declare them (relative named resolution + per-locale records). |
| 4129, 4168       | useSetI18nParams params leak / lost with query or hash                   | closed / open | Translated slugs live outside the router; module stores them on the route and they leak.                                                   |
| 3887             | Matcher cannot resolve relative paths with baseURL + prefix              | closed        | String path joining of base and prefix (same as vuejs/router#2590).                                                                        |
| 4155             | Preserve scroll position when switching locales                          | open          | Default `scrollBehavior` cannot tell a locale switch from a page change.                                                                   |
| 3894             | Locale changes if navigation is aborted                                  | open          | Locale is set in a guard before the navigation is confirmed; no clean "commit" hook ordering.                                              |
| 4194             | Domain route fallback mishandles routes when `routes` option is replaced | open          | `addRoute`/`removeRoute` fallback: parent records without a name cannot be removed easily.                                                 |
| 1412, 1856, 917  | Redirect loops                                                           | closed        | Locale detection redirects in guards loop with redirects in records.                                                                       |
| 4098, 2909, 2698 | Encoding changes when localizing a path                                  | closed        | String path round trips through `resolve()` decode/encode params.                                                                          |

## Improvement ideas

Ordered from cheap to deep. Each one names the issue(s) it would help.

1. **Document the locale patterns.** A short guide page with (a) the `/:locale(en|fr)?` parent with children and (b) generated records per locale. Mention: strict regexp, relative child paths, normalizing an absent optional param, async guard for messages. Today the only official example is inside the vue-i18n lazy loading guide and uses a required param with no regexp.
2. **A way to keep some params "sticky" across named navigation** (explicit, not implicit inheritance). For example a resolver/router option or a per-param flag so `locale` is filled from the current route (or from a getter like `() => i18n.locale`) when missing, also when the param is optional and also during SSR link rendering. This replaces the current reliance on implicit inheritance (#1682, #1697) and is needed anyway since v6 drops implicit inheritance (#2801). Could be a hook like `resolveDefaults(location, currentRoute)` before matching.
3. **Location transform hook instead of wrapping the router.** vite-ssg i18n and Nuxt i18n wrap or override `push`, `replace`, `resolve` and `RouterLink` only to rewrite the target location (add locale, map `about` to `about___fr`). A single documented hook on `resolve()` (pre-resolve location rewrite) would let `RouterLink`, `useLink`, `push` and `resolve` all agree. Ask from #1861.
4. **Route groups / logical names.** Let several records share a "base name" or group key (`about` with variants `en`, `fr`), and allow `router.resolve({ name: 'about', variant: 'fr' })` or similar. Solves suffixed names in typed routes (nuxt-modules/i18n#3771, #2976, #2813), `getRouteBaseName` (#1897) and the language switcher. Typed routes could type the base name only.
5. **Component reuse across records.** Option to treat two records as "the same page" for `RouterView` reuse (same component, different record), so locale switch updates instead of remounting (nuxt-modules/i18n#2853). Also expose in `scrollBehavior` that `to` and `from` are variants of the same page (#4155).
6. **Runtime route tables cheap to build.** Router creation cost for N x L records (vuejs/router#2132, nuxt-modules/i18n#690) and runtime changes per domain (#4194). The dynamic resolver work on this branch (`createDynamicResolver` with `addRoute`/`removeRoute`) is the right base: make removing a whole group (e.g. all records of a locale, or records without a name) a single call, and keep a fast path for many static records.
7. **Prefix / mount point concept.** A resolver-level "path prefix" (like a base, but a param, can be empty) that applies to all records without rewriting each path. Would remove the "absolute child path skips the prefix" trap and the forced-default-locale-in-URL issue with top level `/:slug` (vite-ssg i18n warning), since the prefix is matched first and only against known values.
8. **Param transform per record for translated slugs.** Custom param parsers (already in the experimental resolver) could map a slug per locale, so the switcher can resolve `{ name: 'post', params: { id } }` in another locale without `useSetI18nParams` state on the route (nuxt-modules/i18n#4129, #4168).
9. **Quieter, more precise warnings.** "Discarded invalid param(s)" (#3702, #3978, #4002) fires when the module carries the current params into another locale record. If params come from an explicit merge, the warning is noise; with explicit locations (v6) this mostly goes away, but a way to drop unknown params silently on purpose would help today.
10. **Guard ordering for side effects.** Setting the i18n locale should happen after the navigation is confirmed (nuxt-modules/i18n#3894). Document using `afterEach` or a resolved-navigation hook for this; maybe a data-loader-style hook for "load messages for this locale" that is cancelled with the navigation.

## Sources

- https://github.com/adbrosaci/vue-lang-router (branch `vue-3`) and issue #9
- https://github.com/antfu/vite-ssg/discussions/58 and https://github.com/userquin/vite-ssg/tree/feat/i18n-ssg-router
- intlify/vue-i18n `examples/lazy-loading/vite/src/router.ts`, `docs/guide/advanced/lazy.md`
- https://phrase.com/blog/posts/ultimate-guide-to-vue-localization-with-vue-i18n/
- https://lokalise.com/blog/vue-i18n/
- https://app.studyraid.com/en/read/15039/520190/setting-up-localized-routes
- https://splunktool.com/prefix-routes-with-locale-in-vuejs-using-vuei18n (mirror of the SO answer)
- https://legacy-app.quasar.dev/quasar-cli-vite-v2/boot-files
- https://github.com/vuejs/vue-router/pull/1129
- https://github.com/nuxt-modules/i18n/pull/4131
- npm registry and api.npmjs.org weekly downloads, 2026-11-27
