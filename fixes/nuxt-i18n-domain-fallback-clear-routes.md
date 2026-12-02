# Rebuild the domain route table with `clearRoutes()` and raw records

Problem: when the app replaces the `routes` router option, the domain setup edits the live router. It removes records by name and adds normalized records back. Unnamed parents cannot be removed, and `strict`, `sensitive` and `end` are lost on re-add.

Where:

- https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/routing/domain.ts#L95-L127
- caller: https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/plugins/i18n.ts#L48-L50
- related: #4194, #4177

Current code:

```ts
for (const record of router.getRoutes()) {
  if (rules.prunes(record.name)) {
    router.removeRoute(record.name!)
  } else if (record.aliasOf) {
    aliases.set(record.aliasOf, [
      ...(aliases.get(record.aliasOf) ?? []),
      record.path,
    ])
  } else {
    records.set(record.name, record)
  }
}
for (const route of routes) {
  // ...
  if (record) {
    router.addRoute(
      rules.unprefixRoute({
        ...record,
        alias: aliases.get(record) ?? [],
      } as RouteRecordRaw)
    )
  }
}
```

Replace with:

```ts
export function setupMultiDomainLocales(
  defaultLocale: string,
  strategy: Strategies,
  router: Router
) {
  if (
    strategy !== 'prefix_except_default' &&
    strategy !== 'prefix_and_default'
  ) {
    return
  }
  const routes = router.options.routes as readonly RouteRecordRaw[] | undefined
  if (!routes || domainRouteTableLocales.get(routes) === defaultLocale) {
    return
  }

  // same table the `routes` router option would have produced, from raw records
  const table = resolveDomainRoutes(routes, defaultLocale, strategy)
  router.clearRoutes()
  for (const route of table) {
    router.addRoute(route)
  }
}
```

Why it works: `clearRoutes()` removes every record, named or not ([router.ts#L261-L264](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L261-L264)). Raw records keep `strict`, `sensitive` and `end`, because the matcher reads them from the raw record ([matcher/index.ts#L95](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/matcher/index.ts#L95)). Normalized records do not have them ([matcher/index.ts#L418-L440](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/matcher/index.ts#L418-L440)). Aliases and children come from the raw record, so the `aliasOf` rebuild is not needed. Checked with the built dist: a `strict: true` record re-added from `getRoutes()` matches `/about/`, and the same record re-added raw does not. After `clearRoutes()` the unnamed `/fr/group` parent is gone.

Caveats:

- Runtime changes made before this plugin runs (`addRoute`/`removeRoute` from another plugin) are lost. The current code tries to keep them. If that matters, keep the functions that `addRoute()` returns for records you add ([router.ts#L243-L248](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L243-L248)), because they also remove unnamed records. Records that come from the `routes` option have no such handle.
- With Nuxt `experimental.staticRoutes`, `addRoute`, `removeRoute` and `clearRoutes` are not available. This fix does not change that.
- The absolute nested path bug from #4194 (`/fr/elsewhere` stays prefixed) is in `unprefixRoute`, not in this code. It is not changed.

## Later (unreleased, this branch only)

With `createDynamicResolver`, the host default locale can be a runtime value of a custom path matcher, and no per-host route table is needed.
