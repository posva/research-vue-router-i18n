# Rejected ideas (@nuxtjs/i18n, vue-router v5.5.3)

- Typed routes `.d.ts` regex rename (`RouteNamedMap` to `RouteNamedMapI18n`): unplugin options in v5.5.3 have no way to rename the interface or emit a second map (`dts` is only `boolean | string`).
- Remove `@ts-expect-error` on `EditableTreeNode.insert(page.path, page.file)`: `insert(path, filePath: string)` needs a file, and some Nuxt pages have none. The error comes from Nuxt data, so there is nothing to replace on the router side.
- Replace `NuxtLinkLocale` with `useLink`: it wraps `NuxtLink` (prefetch, external links, Nuxt defaults). `useLink` would drop those, and vue-router has no hook to transform `to`.
- `localized.path = undefined` before `router.resolve()` (#4079, #4098): this already uses `resolve()` correctly (name branch encodes params). Nothing to replace.
- `isUnlocalizedRoute` with `to.meta.i18n === false` instead of N `hasRoute()` probes: this is not the same for routes added by other modules or at runtime without that meta. Not sure enough.
- Compact route detection with `record.meta.__i18nCompact` instead of a regexp on `record.path`: child records do not have the meta, and normalized records have no parent link. No gain.
- `useSetI18nParams` meta mutation replaced with `onRouteRendered`: the timing changes, and the data still needs a place per location. There is no clean equivalent today.
- Locale switch in `onRouteRendered` instead of `afterEach`: it runs after the new page has rendered, so the page would show the old locale for one render.
- Build the server matcher from the app router: Nitro has no router instance. `createRouterMatcher` is already the right public tool (see the by-name fix).
- `___` route name format for base name and locale: there is no released alternative. It needs record groups or the unreleased dynamic resolver.
- Copying the route getter by getter in `switchLocalePath`: this is caused by Nuxt's route proxy, not by vue-router.
- Per-host table in `router.options.ts` (`routes` option): this already uses the documented Nuxt `routes` option. Nothing to replace.
