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


### Preferred

Use Angular Signals for component-local state management.

```typescript
signal()
computed()
effect()
```

#### Use Cases

| API        | Purpose                    |
| ---------- | -------------------------- |
| signal()   | Store reactive state       |
| computed() | Derive values from signals |
| effect()   | React to signal changes    |


### Avoid

Do not use RxJS Subjects for local component state.

Avoid:

```typescript
private customerSubject = new BehaviorSubject<Customer[]>([]);
customers$ = this.customerSubject.asObservable();
```

### Exceptions

Subjects are allowed when:

* Integrating with external RxJS streams.
* Working with WebSockets.
* Handling complex event streams.
* Existing architecture requires RxJS state management.

### Validation Checklist

* Prefer Signals over Subjects.
* Prefer computed() over manual derived state.
* Avoid unnecessary effects.
* Keep state reactive and predictable.


