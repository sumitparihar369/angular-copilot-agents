# Angular Standards

## Components

* Standalone components only.
* OnPush mandatory.
* Signals preferred.

## Templates

* Avoid complex logic in HTML.
* Move logic to component.

## Services

* Business logic belongs in services.
* Components should remain lean.

## RxJS

* Avoid nested subscriptions.
* Use switchMap.
* Use combineLatest when needed.
* Use takeUntilDestroyed.

## TypeScript

* No any type.
* Use interfaces.
* Enable strict mode.

## Styling

* Use SCSS.
* Follow BEM conventions.
