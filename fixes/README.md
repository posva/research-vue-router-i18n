# Fixes with existing Vue Router APIs

Hacks that released Vue Router (v5.5.3) can replace today. Each file: problem, permalinks, current code, replacement, why it works, caveats. Each fix was checked against the v5.5.3 source and a node script on the built dist.

Clones: `@nuxtjs/i18n` at `c8673543`, `nuxt-i18n-micro` at `682fd7a5`.

## @nuxtjs/i18n

| File                                                                                   | Replaces                                                    | With                                          |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------- | --------------------------------------------- |
| [nuxt-i18n-silent-path-match.md](nuxt-i18n-silent-path-match.md)                       | `router.options.routes` string scan (misses nested/dynamic) | `createRouterMatcher().resolve({ path })`     |
| [nuxt-i18n-domain-fallback-clear-routes.md](nuxt-i18n-domain-fallback-clear-routes.md) | `removeRoute(name)` + re-add normalized records (#4194)     | `clearRoutes()` + `addRoute()` of raw records |
| [nuxt-i18n-set-locale-after-each.md](nuxt-i18n-set-locale-after-each.md)               | locale set before the navigation is confirmed (#3894)       | `afterEach((to, from, failure))`              |
| [nuxt-i18n-nitro-matcher-by-name.md](nuxt-i18n-nitro-matcher-by-name.md)               | server matcher resolves a pattern string as a URL (bug)     | record named by its pattern, resolve by name  |

Rejected: [nuxt-i18n-REJECTED.md](nuxt-i18n-REJECTED.md) (12).

## nuxt-i18n-micro

| File                                                                 | Replaces                                     | With                                              |
| -------------------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------- |
| [micro-silent-probe.md](micro-silent-probe.md)                       | `console.warn = () => {}` around `resolve()` | `createRouterMatcher` built from `getRoutes()`    |
| [micro-navigation-failure-type.md](micro-navigation-failure-type.md) | hardcoded failure numbers `16`, `4`          | `isNavigationFailure(f, NavigationFailureType.x)` |
| [micro-vue-push-catch.md](micro-vue-push-catch.md)                   | `.catch(() => {})` on `push` / `replace`     | nothing: failures resolve, only errors reject     |

Rejected: [micro-REJECTED.md](micro-REJECTED.md) (12).

## Router bug found

`router.resolve()` with both `name` and `path` takes the path branch and skips `encodeParams()`, but the matcher then resolves by `name` with the raw params. The slash is not encoded:

```ts
const router = createRouter({
  history: createMemoryHistory(),
  routes: [{ name: 'a', path: '/a/:slug', component: {} }],
})
router.resolve({ name: 'a', params: { slug: 'x/y' } }).path // '/a/x%2Fy'
router.resolve({ name: 'a', path: '/a/x%2Fy', params: { slug: 'x/y' } }).path // '/a/x/y'
```

- Router: [router.ts#L338](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L338) checks `path` first, [matcher/index.ts#L255](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/matcher/index.ts#L255) checks `name` first.
- Workarounds it causes: `@nuxtjs/i18n` [routing.ts#L62-L77](https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/routing/routing.ts#L62-L77) and [head.ts#L186](https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/kit/head.ts#L186) (#4079, #4098); micro `byPath` / `ownName` [strategy.ts#L130-L140](https://github.com/s00d/nuxt-i18n-micro/blob/682fd7a59e00659594e34134c98687a37af5b259/packages/path-strategy/src/strategy.ts#L130-L140).
- Fix in the router: make both checks agree (prefer `name`, encode params). Then the workarounds can go.

## Not fixable today

The `___` name format, per-locale route copies, typed route rename, `NuxtLinkLocale`, translated slugs in `meta`, and the route table version need new router features. See [../README.md](../README.md) (P1 to P7).
