# Apply the route locale in `afterEach`, only for confirmed navigations

Problem: the global `locale-changing` middleware sets the new locale before the navigation is confirmed. If a later guard aborts the navigation, the page stays where it was but the locale has changed.

Where:

- https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/plugins/route-locale-detect.ts#L33-L43
- https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/utils.ts#L15-L39
- https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/context.ts#L284-L301
- related: #3894 (open). Using `skipSettingLocaleOnNavigate` as a workaround also skips redirects, because `navigate()` treats a pending locale as "do not redirect": https://github.com/nuxt-modules/i18n/blob/c8673543802f322c66d25ee55de286d09694750f/src/runtime/routing/navigation.ts#L64-L65

Current code:

```ts
addRouteMiddleware(
  'locale-changing',
  defineNuxtRouteMiddleware(async to => {
    // loads messages AND sets the locale (setLocaleSuspend resolves at once)
    const locale = await nuxt.runWithContext(() =>
      loadAndSetLocale(nuxt, detectLocale(nuxt, to))
    )
    ctx.initial = false
    return nuxt.runWithContext(() => navigate(nuxt, to, locale))
  }),
  { global: true }
)
```

Replace with:

```ts
// route-locale-detect.ts (client, after hydration)
let staged: { to: RouteLocationNormalized; locale: string } | undefined

nuxt.$router.afterEach((to, _from, failure) => {
  // another navigation may have staged its own locale in the meantime
  if (staged?.to !== to) {
    return
  }
  const { locale } = staged
  staged = undefined
  if (!failure) {
    ctx.setCookieLocale(locale)
    void ctx.setLocale(locale) // sets `i18n.locale` synchronously, before the new page renders
  }
})

addRouteMiddleware(
  'locale-changing',
  defineNuxtRouteMiddleware(async to => {
    const locale = detectLocale(nuxt, to)
    // load messages before the navigation is confirmed, so the new page has them
    const resolved = await nuxt.runWithContext(() => loadLocale(nuxt, locale)) // loadAndSetLocale without setLocaleSuspend
    if (import.meta.client && !nuxt.isHydrating) {
      staged = { to, locale: resolved }
    } else {
      await ctx.setLocaleSuspend(resolved)
    }
    ctx.initial = false
    return nuxt.runWithContext(() => navigate(nuxt, to, resolved))
  }),
  { global: true }
)
```

Why it works: `afterEach` guards get the navigation failure as their third argument. Aborted and cancelled navigations call them with a failure, and successful ones call them with `undefined` after `currentRoute` is updated ([router.ts#L596-L611](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L596-L611), [#L762-L772](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L762-L772), [#L808](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L808)). A navigation that a guard redirects does not call `afterEach`. Only the final navigation does ([router.ts#L548-L594](https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L548-L594)), and the middleware runs again for it and stages it again. Guards and `afterEach` receive the same `to` object. Checked with the built dist: `beforeEach` returns `false` for `/fr/a-propos` and `afterEach` gets `failure.type === 4` (aborted) with `to === <guard to>`. A redirected push calls `afterEach` once, for the target.

Caveats:

- This relies on Nuxt passing the router guard's `to` object to route middleware. If it does not, compare `to.fullPath` instead.
- `i18n:beforeLocaleSwitch` still runs in the middleware. `i18n:localeSwitched` and the locale cookie now happen after confirmation. Middleware or guards that run later in the same navigation and read `locale` see the old value.
- Keep `__pendingLocale` out of this staging. Otherwise `navigate()` skips the locale redirect (the side effect described in #3894).
- `onRouteRendered` from `vue-router/experimental` would also skip failed navigations, but it runs after the new page has rendered, so the page would show the old locale for one render. `afterEach` runs before that render.
