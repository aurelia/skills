# Debugging & Troubleshooting

Read this when Aurelia 2 code "doesn't work" — especially silent failures (no error, wrong
behavior) and coded `AURxxxx` errors. The fastest path is usually the triage checklist at the end.

## Common symptoms and errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| A custom element renders nothing / a custom attribute does nothing | The resource isn't registered in scope. A value converter or binding behavior that isn't registered isn't silent: AUR0009 | Add `<import from="./x">`, list it in the component's `dependencies`, or register it globally in `main.ts` |
| Array change doesn't update the view | Direct index assignment (`arr[0] = x`) or `arr.length = 0` isn't observable | Use `push`/`splice`/`pop`/`shift` or replace the reference (`this.items = [...]`) |
| A plain property change does not update the view | Wrong binding scope, one-time mode, or an untracked dependency | Bound properties are observed automatically; inspect the binding and object instance before adding decorators |
| A link to a page does nothing, or a component doesn't render, and the console says something like `this._instance.loading is not a function` | A property has the name of a hook, such as `loading = true` or `loaded = false` | Rename the property (`isLoading`). Applies to `binding`/`bound`/`attached`/`loading`/`canLoad`/etc. |
| `ref` element is `undefined` | Accessed in `constructor`/`binding` | Read refs in `bound()` or later; do DOM work in `attached()` |
| SVG attribute bindings (`cx`, `r`, `d`, `viewBox`) silently do nothing | `SVGAnalyzer` not registered | Register `SVGAnalyzer` from `@aurelia/runtime-html` in `main.ts` |
| A component doesn't render, with AUR0009 on RC.2 or AUR0713 on the unreleased compiler | An unregistered binding command such as `.delegate`, `.call`, or `.one-way` | Use `.trigger`, [an arrow that matches the callback](migration.md#templates), or `.to-view` |
| A row's Remove button deletes another item | An observed getter such as `[...this.items].sort(...)` can return proxies. Then `this.items.indexOf(item)` can be `-1` | Sort a copy with an inline comparator in the template, or find the item by a stable unique ID. Only splice if the index is nonnegative. |
| A custom element shows an edit but the parent still has the old value | Check whether the property is bindable. On a component, `.bind` follows its declared mode (normally to-view) | If the parent should receive edits, use `.two-way` at the call site or declare `@bindable({ mode: BindingMode.twoWay })` for all `.bind` callers. Check the parent's value. |
| A form reloads the page on submit | `submit.trigger` does **not** preventDefault by default | Use `submit.trigger:prevent="..."` (see [forms.md](forms.md)) |

## Reading `AURxxxx` errors

Aurelia throws coded errors. In a **dev build** (`aurelia({ useDev: true })` in `vite.config.ts`)
the message is expanded with a human-readable description and a docs link. In a **production
build** you get a terse `AURxxxx:param1:param2` — look the code up in the core docs under
`developer-guides/error-messages/` (grouped by code range), or search the framework's `errors.ts`
files. When you hit a code you don't recognize, switch to a dev build first to get the full text.

Rough map of where codes come from (range → package):

- `AUR00xx` — `@aurelia/kernel` (dependency injection): no registration found, cyclic dependency,
  `resolve()` called with no active container. AUR0009 is also what a value converter or binding
  behavior gives that isn't registered or is misspelled.
- `AUR01xx` — `@aurelia/runtime-html` (bindings and expressions).
- `AUR07xx` — `@aurelia/template-compiler` (template compilation): unknown binding command,
  malformed template, binding to a non-bindable.
- `AUR3xxx` — `@aurelia/router`. `AUR5xxx` — `@aurelia/fetch-client`.

Don't trust a specific number from memory — confirm it against the dev-build message or the docs.

## Debugging techniques

**Lifecycle logging** — confirm a hook runs and see ordering. For example, to see debug messages, register
`LoggerConfiguration.create({ level: LogLevel.debug, sinks: [ConsoleSink] })` in `main.ts` before startup:

```typescript
import { resolve } from 'aurelia';
import { ILogger } from '@aurelia/kernel';

export class MyComponent {
  private log = resolve(ILogger).scopeTo('MyComponent');
  binding() { this.log.debug('binding'); }
  attached() { this.log.debug('attached'); }
}
```

**Inspect a live component** using `CustomElement` imported from `aurelia` and its host element:

```javascript
// From application/debug code where the public API is imported:
const controller = CustomElement.for(element);
const vm = controller.viewModel;
```

**Router logging** — configure Aurelia logging with `LoggerConfiguration` and `LogLevel` from the public kernel API; check the installed router options before adding logging settings.

**Check DI resolution** — wrap a `resolve`/`container.get` in try/catch and log; "no registration"
means the service was never registered (or the key/interface doesn't match exactly), and a cyclic
dependency means two services inject each other (break the cycle or use `lazy`).

## What AI/agents struggle to debug (slow down and reason about the runtime)

Per the framework's own guidance, these need understanding of Aurelia internals rather than
pattern-matching: lifecycle **timing** problems, DI **container configuration** issues, **template
compilation** errors, and **cross-component communication**. When stuck on one of these, verify the
lifecycle order in [components.md](components.md), the registration, and the binding scope
before rewriting code.

## Quick triage checklist

1. **Nothing rendered?** Is the component imported/registered in scope? Check the console for an
   `AUR` error. Is the custom element name kebab-case and the file paired correctly?
2. **Binding not updating?** Is the binding reading the intended object and scope? Array mutated with
   `push`/`splice` (not index assignment)? Binding mode not `one-time`? Converter/behavior registered?
3. **Hook never fires?** Does a property share the hook's name (`loading`, `bound`, …)? Rename it.
4. **`ref`/DOM null?** Access in `bound()`/`attached()`, not `constructor`/`binding`.
5. **Unknown binding command?** Check the command named in the error. For example, use `.trigger` instead of `.delegate` without the compatibility shim. Form reloading? Add `:prevent`.
6. **DI error?** Service registered? Key/interface matches exactly? No injection cycle?
7. **Still cryptic?** Switch to a dev build (`useDev: true`) to expand the `AUR` message + docs link.

Restore normal Vite configuration after forcing a diagnostic `useDev: true` build.

## Sources

- [Developing with AI](https://docs.aurelia.io/developer-guides/developing-with-ai)
- [Official error documentation](https://docs.aurelia.io/developer-guides/error-messages)
