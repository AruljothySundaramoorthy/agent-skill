# Angular review checklist

Use this after reading the code under review. Cite file paths and concrete snippets. Do not pad the review with items that do not apply.

## Architecture

- Feature folders own their routes, pages, and local services. Shared code lives only if two or more features need it.
- Smart/container components orchestrate data; presentational components receive `input()`/`output()` and stay UI-focused.
- Domain logic does not live in templates. Templates do not call HTTP or mutate stores.
- Do not introduce NgRx, Akita, or a new facade layer unless the project already uses that pattern and the problem needs it.

## Modern Angular

- Prefer standalone components, directives, and pipes. Do not add NgModules for new work unless the app is still module-based and a hybrid change is safer.
- Prefer `input()`, `output()`, `model()`, `computed()`, and `inject()`.
- Prefer control flow (`@if`, `@for`, `@switch`) over `*ngIf` / `*ngFor` in new or touched templates.
- `@for` must have a stable `track` expression.

## Signals and RxJS

- Local UI state, derived view state, and simple request results belong in signals (`signal`, `computed`, `linkedSignal` where it fits).
- Keep Observables at async boundaries: HTTP, router events, WebSockets, form `valueChanges` when streaming is required.
- Do not nest `subscribe` inside `subscribe`. Prefer `switchMap`/`exhaustMap`/`concatMap` with an explicit concurrency choice.
- Prefer `async` pipe, `toSignal()`, or `takeUntilDestroyed()` over manual `unsubscribe` lists.
- `OnDestroy` + `Subscription` bags are acceptable only when that is already the file's pattern and a rewrite is out of scope.

## Memory leaks

- Flag subscriptions that outlive the component: `subscribe()` in constructors/effects without teardown.
- Flag subjects/event buses that are never completed, or that components subscribe to without `takeUntilDestroyed`.
- Flag timers, `fromEvent(window/document)`, and `interval` without cleanup.

## Change detection and rendering

- Default new components to `ChangeDetectionStrategy.OnPush` unless the file is in a zone of the app that cannot use it yet.
- Templates must not call impure/heavy methods (`getItems()`, `sort()`, `new Date()`).
- Avoid default `track` on large lists. Avoid unbounded `ngFor`/`@for` without virtualization when lists can grow large.
- Do not trigger CD from services via leaked `ChangeDetectorRef`. Prefer signals.

## Routing

- Feature areas should be lazy-loaded unless the route is truly app-critical (shell, login).
- Guards and resolvers should be functional (`CanActivateFn`) when the app already uses them.
- Do not preload everything. Call out missing `title`, params typing, or route-level providers that belong on the feature.

## Dependency injection

- Components do not call `HttpClient` if a service already exists for that API, or if the call will be reused.
- Services stay focused: one API/domain area per service. No "god" `AppService`.
- `providedIn: 'root'` for true singletons. Feature `providers` for feature-scoped state. Component `providers` only for instance-local services.
- Do not inject a service only to pass its data through unchanged. Do not inject `ComponentFactoryResolver` or other deprecated APIs.

## Forms

- Template-driven for a few fields; reactive forms for cross-field rules, dynamic fields, or server-driven validation.
- Validators live with the form definition. Show errors only after touch/submit unless the UX already shows them live.
- Disable submit while invalid or in-flight. Do not patch form values in a way that fights user input.

## API, loading, empty, error

- Every user-facing request has loading, empty, and error states in the UI.
- Map HTTP failures to a user-readable message. Do not swallow errors or `console.log` them as the only handling.
- Prefer a shared interceptor or error helper if the app already has one. Do not invent a second error pipeline.

## Accessibility

- Interactive elements are buttons/links, not clickable `div`s, unless role + keyboard + focus are implemented.
- Images have `alt`. Icon-only buttons have an accessible name.
- Form controls have labels. Error text is associated with the field.
- Focus is not trapped or lost after navigation or dialog close.

## TypeScript and security

- No `any` unless a third-party type is genuinely inexpressible. Prefer `unknown` + narrowing.
- Models match the API. Do not type HTTP responses as `Object` or untyped arrays.
- Bind user/HTML content with `[innerHTML]` only after `DomSanitizer` and a documented reason. Prefer text interpolation.
- Do not store tokens in `localStorage` if the app already uses httpOnly cookies. Do not log PII or tokens.
- Bypass security (`bypassSecurityTrust*`) is Critical unless strictly justified.

## Tests and production

- Logic in services/functions should be unit-testable without compiling a full page.
- Components that are hard to test usually have too many injected collaborators or hidden global state.
- No leftover `console.log`, `fdescribe`, hardcoded localhost URLs, or secrets.
- Bundle-sensitive: do not import a whole library for one helper; do not eagerly import lazy feature code.

## Overengineering

- One extra interface/facade/store/base-class that does not remove duplication is a finding, not a virtue.
- Do not recommend a rewrite when a local fix restores the invariant.
