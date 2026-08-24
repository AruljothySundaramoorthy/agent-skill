# Angular implementation guidance

Inspect the repo before writing files: `angular.json`, `tsconfig*.json`, `app.config.ts`, existing feature folders, and one nearby component/service/spec. Match naming, standalone vs NgModule, and DI style already in use.

## Default choices

- Standalone components with `ChangeDetectionStrategy.OnPush`.
- `inject()` for DI. Constructor injection only if the surrounding file already uses it.
- `input()` / `output()` / `model()` instead of decorator `@Input` / `@Output` in new code.
- Signals for local and derived UI state. `computed()` for anything that can be derived. Do not use `effect()` to copy one signal into another.
- `HttpClient` in a focused service. Components consume the service via signals (`toSignal`) or the existing store/facade pattern.
- Functional routes. Lazy-load feature routes. Colocate a feature's routes next to that feature.
- `takeUntilDestroyed()` when a subscription is unavoidable. Prefer `toSignal()` or `async` so teardown is implicit.
- `@if` / `@for` / `@switch` in new templates. Always `track` in `@for`.

## Files to create

Create the minimum:

- A page or component the route already needs.
- A service only when HTTP, shared mutable state, or non-trivial domain logic does not belong in the component.
- A spec only if the project tests this layer, or the user asked for tests.

Do not create: barrels, abstract base components, facades over a single service, NgRx/stores, interceptors, or shared "utils" modules unless the same pattern already exists and this change must join it.

## Forms and async UI

- Reactive forms when validation is cross-field or dynamic; otherwise template-driven is fine.
- Submit handler: guard invalid state, set an in-flight signal, call the service, map errors, reset in-flight in `finalize` or `try/finally`.
- Render loading, empty, and error in the template. Do not leave a blank screen on failure.

## Accessibility and types

- Real `<button>` / `<a routerLink>`. Label every control. Give icon-only actions an `aria-label`.
- Type API payloads. Narrow `unknown` at the boundary. Do not add `any` to "just compile".

## When to deviate

If the app is NgModule-based, OnPush-inconsistent, or uses NgRx, follow that architecture for the touched area. Modernize only the code you are already changing, and only when it does not expand scope.

Explain deviations from these defaults in one or two sentences.
