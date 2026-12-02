# Drop `.catch(() => {})` on router.push in the Vue adapter

Problem: the plain Vue adapter swallows every rejection of `router.push` / `router.replace`. In vue-router 4 and 5, navigation failures (duplicated, aborted, cancelled) do not reject. Only real errors reject, for example an error thrown in a guard. So the catch only hides user bugs.

Where:

- https://github.com/s00d/nuxt-i18n-micro/blob/682fd7a59e00659594e34134c98687a37af5b259/packages/vue/src/router/adapter.ts#L34-L40

Current code:

```ts
push: (target: { path: string }) => {
  router.push(target.path).catch(() => {})
},

replace: (target: { path: string }) => {
  router.replace(target.path).catch(() => {})
},
```

Replace with:

```ts
push: (target: { path: string }) => {
  void router.push(target.path)
},

replace: (target: { path: string }) => {
  void router.replace(target.path)
},
```

Why it works: `pushWithRedirect` catches navigation failures and resolves with them. It rejects only for unknown errors, through `triggerError`, which also calls `router.onError` handlers. I checked this with the built dist: a duplicated push and an aborted push both resolved with a failure object.

- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L536-L545
- https://github.com/vuejs/router/blob/v5.5.3/packages/router/src/router.ts#L962-L978

Caveats:

- Behavior change: a guard that throws now gives an unhandled rejection, not silence. This is the point of the change. If the authors want no console noise, users can register `router.onError()`.
