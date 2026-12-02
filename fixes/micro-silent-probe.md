# Ask "does a record match" with createRouterMatcher, not by muting console.warn

Problem: `probe()` replaces `console.warn` with a no-op around `router.resolve()` in dev. This hides the "No match found" warning. It also hides every other warning that happens in that call, from any code.

Where:

- https://github.com/s00d/nuxt-i18n-micro/blob/682fd7a59e00659594e34134c98687a37af5b259/packages/path-strategy/src/strategy.ts#L248-L260
- Callers: https://github.com/s00d/nuxt-i18n-micro/blob/682fd7a59e00659594e34134c98687a37af5b259/packages/path-strategy/src/strategy.ts#L282-L310 (`matchPage`), `#L549`, `#L557`, `#L579`, `#L621`, `#L826`, `#L842`, `#L448`, `#L463`
- https://github.com/s00d/nuxt-i18n-micro/blob/682fd7a59e00659594e34134c98687a37af5b259/src/localized-paths.ts#L131-L132
- https://github.com/s00d/nuxt-i18n-micro/blob/682fd7a59e00659594e34134c98687a37af5b259/src/runtime/utils/i18n-api.ts#L158

Current code:

```ts
/** Resolves a URL that may match nothing, without vue-router's dev "No match found" warning. */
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

Replace with:

The Nuxt side builds a silent "matches" check. `path-strategy` has no `vue-router` dependency, so it gets the check through its context.

```ts
// src/runtime/utils/route-matches.ts (Nuxt side, used in dev only)
import {
  createRouterMatcher,
  START_LOCATION,
  type Router,
  type RouteRecordRaw,
} from 'vue-router'

/** Whether any record matches `path`, without the "No match found" warning of router.resolve(). */
export function createRouteMatches(router: Router): (path: string) => boolean {
  let count = -1
  let matcher: ReturnType<typeof createRouterMatcher>
  return path => {
    const records = router.getRoutes()
    // addRoute / removeRoute: rebuild
    if (records.length !== count) {
      count = records.length
      // getRoutes() is flat, with full paths and alias records. A fresh symbol keeps a named record
      // matchable without name clashes between a record and its aliases.
      matcher = createRouterMatcher(
        records.map(
          r =>
            ({
              path: r.path,
              name: r.name == null ? undefined : Symbol(),
              components: r.components,
              redirect: r.redirect,
            }) as RouteRecordRaw
        ),
        router.options
      )
    }
    return matcher.resolve({ path }, START_LOCATION).matched.length > 0
  }
}

// template: createI18nStrategy(router, config)
new Strategy({
  ...ctx,
  router,
  matches: import.meta.dev ? createRouteMatches(router) : undefined,
})
```

```ts
// packages/path-strategy/src/strategy.ts
/** The route a URL matches, or null when no record matches it. No dev warning. */
public probe(to: RouteLike | string): ResolvedRouteLike | null {
  const path = typeof to === 'string' ? to : to.name ? undefined : to.path
  if (this.ctx.matches && path?.[0] === '/' && !this.ctx.matches(splitUrl(path).path)) return null
  const route = this.resolve(to)
  return route?.matched?.length ? route : null
}
```

Then the three callers that need a location for a URL with no page (`localized()` at L448 and L463, `DomainPathStrategy.switchLocaleRoute` at L842) call `this.resolve(...)` directly. The other callers only read `name`, `params`, or `matched`, and `null` gives the same answer for them.

Why it works: the warning is only in `router.resolve()`. `createRouterMatcher().resolve({ path }, START_LOCATION)` returns `matched: []` and logs nothing. I checked this with the built dist: the matcher gave no warnings, and `router.resolve('/nope')` logged `VUE_ROUTER_R0004`. A path match only runs `re.test` on every record, so a flat copy of `getRoutes()` gives the same yes/no answer as the router. I checked nested children, a parent alias, an encoded alias, a redirect record, a route from `addRoute`, and `/DE/...` case folding. All of them gave the same result as `router.resolve()`. Sources:

- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L300-L307 and #L380-L387 (warning)
- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/matcher/index.ts#L316-L327 (path branch, no warning)
- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/matcher/index.ts#L717-L723 (`isMatchable`: name, components or redirect)
- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/matcher/index.ts#L168-L172 (same name replaces a record, so the names must be unique symbols)
- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/index.ts#L10 and #L38 (`createRouterMatcher`, `START_LOCATION` exported)

Caveats:

- In dev, the three link callers can now warn for a link to a URL with no page. `<RouterLink>` / `<NuxtLink>` warns for the same link anyway.
- Per-record `strict` / `sensitive` options are not kept in `getRoutes()` records. The flat copy only uses the global `router.options`. If an app sets them per record, the check can be wrong for that record.
- The count check misses an `addRoute` + `removeRoute` pair that keeps the count. The strategy index has the same limit.
- This adds a second compiled matcher in dev only. Cache it per route table (they already key tables by `router.options.routes`) so that SSR requests in dev do not rebuild it.
- `probe` now also returns `null` in production for an unmatched URL. All match-only callers already treat `null` and `matched: []` the same, but test it.
