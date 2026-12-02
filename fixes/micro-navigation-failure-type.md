# Use isNavigationFailure instead of hardcoded failure numbers

Problem: `settleSwitch` reads `failure.type` and compares it with the hardcoded numbers `16` and `4`. These numbers are internal values of `ErrorTypes`. Also, any `Error` counts as a failure, not only navigation failures.

Where:

- https://github.com/s00d/nuxt-i18n-micro/blob/682fd7a59e00659594e34134c98687a37af5b259/src/runtime/utils/i18n-api.ts#L50-L53
- https://github.com/s00d/nuxt-i18n-micro/blob/682fd7a59e00659594e34134c98687a37af5b259/src/runtime/utils/i18n-api.ts#L154-L162

Current code:

```ts
/** `NavigationFailureType.duplicated`. */
const DUPLICATED = 16
/** `NavigationFailureType.aborted`. */
const ABORTED = 4

const settleSwitch = (toLocale: string, failure: unknown) => {
  const type =
    failure instanceof Error
      ? (failure as Error & { type?: number }).type
      : undefined
  const reloaded =
    serverPathFallback &&
    type === ABORTED &&
    !i18nStrategy.probe(provide.switchLocalePath(toLocale))?.matched?.length
  if (reloaded) setLocale(toLocale)
  else if (failure instanceof Error && type !== DUPLICATED)
    setLocaleState(i18n.getLocale())
  else if (type === DUPLICATED || i18n.getLocale() === toLocale)
    setLocale(toLocale)
}
```

Replace with:

```ts
import { isNavigationFailure, NavigationFailureType } from 'vue-router'

const settleSwitch = (toLocale: string, failure: unknown) => {
  const duplicated = isNavigationFailure(
    failure,
    NavigationFailureType.duplicated
  )
  const aborted = isNavigationFailure(failure, NavigationFailureType.aborted)
  const reloaded =
    serverPathFallback &&
    aborted &&
    !i18nStrategy.probe(provide.switchLocalePath(toLocale))?.matched?.length
  if (reloaded) setLocale(toLocale)
  else if (isNavigationFailure(failure) && !duplicated)
    setLocaleState(i18n.getLocale())
  else if (duplicated || i18n.getLocale() === toLocale) setLocale(toLocale)
}
```

Why it works: both names are public exports. `isNavigationFailure(error, type)` checks the failure symbol and the type bit. `aborted` is 4 and `duplicated` is 16. I checked this with the built dist: `await router.push('/')` twice gives `type: 16`, and a guard that returns `false` gives `type: 4`. Sources:

- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/errors.ts#L37-L53
- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/errors.ts#L176-L192
- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/index.ts#L135

Caveats:

- The file already imports values from `vue-router` (`viewDepthKey` in `src/runtime/utils/page-head.ts`), so there is no "no runtime import" rule. `NavigationFailureType` is a plain TS enum: the import adds a small object to the bundle, because the router itself uses only the inlined `ErrorTypes` const enum.
- Behavior change: before, a non-navigation `Error` went to the second branch. With this code it goes to the third branch. `switchLocaleLogic` gets thrown errors through its own `catch`, so `failure` here is only a `NavigationFailure`, `void`, or the `navigateTo` result. Check that `navigateTo` never resolves with a plain `Error`.
