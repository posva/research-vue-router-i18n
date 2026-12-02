# Use a silent matcher instead of scanning `router.options.routes`

Problem: under `strategy: 'prefix'`, `localePath('/some/path')` finds the target route with an exact string compare on the top-level records of `router.options.routes`. Dynamic paths (`/en/blog/:slug`) and nested routes (`/en/group/nested`) never match, so the code falls back to string prefixing and a `router.resolve()` that warns when the path does not exist.

Where:

- https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/routing/utils.ts#L41-L61
- fallback that resolves (and warns) twice: https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/routing/routing.ts#L70-L76
- related: #2935, #2995, #3887 (`[Vue Router warn]: No match found for location with path`)

Current code:

```ts
/**
 * The `router.resolve` function prints warnings when resolving non-existent paths and `router.hasRoute` only accepts named routes.
 * ... We work around this by manually prefixing the path and finding the route in `router.options.routes`.
 */
return (route, locale) => {
  const targetPath = '/' + locale + (route.path === '/' ? '' : route.path)
  const _route = router.options.routes.find(r => r.path === targetPath)
  if (_route != null) {
    return router.resolve(assign({}, route, _route, { path: targetPath }))
  }
  return route
}
```

Replace with:

```ts
import { createRouterMatcher, START_LOCATION } from 'vue-router'

// built once, from the same records the router was created with
let matcher: ReturnType<typeof createRouterMatcher> | undefined
const getMatcher = () =>
  (matcher ??= createRouterMatcher(router.options.routes, router.options))

return (route, locale) => {
  const targetPath = '/' + locale + (route.path === '/' ? '' : route.path)
  // no warning, `matched` is empty when nothing matches
  if (
    getMatcher().resolve({ path: targetPath }, START_LOCATION).matched.length
  ) {
    return router.resolve(assign({}, route, { path: targetPath }))
  }
  return route
}
```

Why it works: the "No match found" warning is only emitted by `router.resolve()` ([router.ts#L301-L307](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L301-L307), [#L380-L387](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L380-L387)). The matcher's path branch only tests each record regexp and returns `matched: []` without a warning ([matcher/index.ts#L316-L340](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/matcher/index.ts#L316-L340)). `createRouterMatcher` and `START_LOCATION` are public exports ([index.ts#L10](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/index.ts#L10), [#L38](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/index.ts#L38)). Checked with the built dist: `/en/blog/hello` and `/en/group/nested` match, `/en/nope` returns `matched.length === 0` with zero warnings. The old scan finds neither.

Caveats:

- A second matcher keeps a copy of the route regexps in memory. It does not see routes added later with `router.addRoute()` (for example the domain fallback). Rebuild it if that matters.
- The merged location no longer carries the raw record (`name`, `component`) next to `path`. That merge made `router.resolve()` take its path branch anyway ([router.ts#L338](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L338)), so the result is the same.
- With a silent match, the code can also find the base name of a path in another locale (match `/<defaultLocale>/about`, then resolve `about___fr`). That would make `localePath('/about', 'fr')` return `/fr/a-propos` instead of `/about` plus two warnings. That is a behavior change and needs its own tests.

## Later (unreleased, this branch only)

With `createDynamicResolver` and a locale-aware `MatcherPatternPath`, one record per page matches every locale and this lookup goes away.
