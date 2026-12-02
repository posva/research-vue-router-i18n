# Resolve the localized server path by record name, not by pattern string

Problem: the Nitro path matcher builds the localized path by resolving the target pattern string (for example `/utilisateur/:id(\d+)`) as if it were a URL. This fails when the pattern does not match its own regexp. Custom regexp params throw `No match for`.

Where:

- https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/shared/matching.ts#L23-L27
- https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/shared/matching.ts#L65-L80
- used by the server redirect: https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/server/plugin.ts#L82-L86

Current code:

```ts
const matcher = createRouterMatcher([], {})
for (const path of [
  ...resources.localizedPaths,
  ...Object.keys(resources.i18nPathToPath),
]) {
  matcher.addRoute({ path, component: () => '', meta: {} })
}
// ...
const alternate = getI18nPathToI18nPath(resolvedMatch.matched[0]!.path, locale)
// relative resolve: the matcher tests `alternate` against every record regexp
const match = matcher.resolve(
  { params: resolvedMatch.params },
  { ...emptyRoute, path: alternate }
)
```

Replace with:

```ts
const matcher = createRouterMatcher([], {})
for (const path of new Set([
  ...resources.localizedPaths,
  ...Object.keys(resources.i18nPathToPath),
])) {
  // the pattern is unique in this table, use it as the record name
  matcher.addRoute({ path, name: path, component: () => '', meta: {} })
}
// ...
const resolvedMatch = matcher.resolve(
  { path: parsed.pathname || '/' },
  START_LOCATION
)
if (resolvedMatch.matched.length === 0) {
  return
}
const alternate = getI18nPathToI18nPath(resolvedMatch.name as string, locale)
if (!alternate) {
  return
}
const match = matcher.resolve(
  { name: alternate, params: resolvedMatch.params },
  START_LOCATION
)
```

Why it works: with a `name`, the matcher looks up the record in its name map and stringifies the params with that record ([matcher/index.ts#L255-L315](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/matcher/index.ts#L255-L315)). The relative form instead picks the first record whose regexp tests the current `path` ([matcher/index.ts#L341-L360](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/matcher/index.ts#L341-L360)). Here that path is a pattern string, not a URL. Checked with the built dist:

| default path -> localized path, URL                     | current               | by name           |
| ------------------------------------------------------- | --------------------- | ----------------- |
| `/blog/:slug()` -> `/article/:slug()`, `/blog/hello`    | `/article/hello`      | `/article/hello`  |
| `/user/:id(\d+)` -> `/utilisateur/:id(\d+)`, `/user/42` | throws `No match for` | `/utilisateur/42` |
| `/docs/:slug(.*)*` -> `/doc/:slug(.*)*`, `/docs/a/b`    | `/doc/a/b`            | `/doc/a/b`        |
| `/p/:a/:b` -> `/q/:b/:a`, `/p/1/2`                      | `/q/2/1`              | `/q/2/1`          |

Caveats:

- Custom regexp params reach this table through `definePageMeta({ path: '/user/:id(\\d+)' })`. Nuxt file names produce `:param()`, which works today.
- Params from a path match are not decoded, and the current code has the same behavior. The output stays encoded.
