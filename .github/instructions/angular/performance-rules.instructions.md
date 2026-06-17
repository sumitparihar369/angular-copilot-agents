# Angular Performance Rules

## Change Detection

Mandatory:

ChangeDetectionStrategy.OnPush

## Rendering

Always use:

trackBy

Example:

@for(item of items(); track item.id)

Avoid:

*ngFor without trackBy

## State Management

Preferred:

* Signals
* Computed Signals

Avoid:

* Unnecessary Subjects
* Excessive Event Emitters

## Lazy Loading

All feature routes should be lazy loaded.

Preferred:

loadComponent()

or

loadChildren()

## API Calls

Avoid duplicate requests.

Use:

* shareReplay
* caching services

## RxJS

Use:

* switchMap
* combineLatest
* forkJoin

Avoid:

* nested subscriptions

## Images

Prefer:

* WebP
* Lazy loading

## Bundle Size

Avoid:

* Large libraries
* Duplicate dependencies

Review bundle impact before adding packages.
