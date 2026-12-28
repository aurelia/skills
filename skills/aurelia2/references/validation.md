# `@aurelia/validation` — Form & Model Validation

Aurelia 2 validation is split across packages:

- **`@aurelia/validation`** — the core rules engine (fluent rule API, validator, messages).
- **`@aurelia/validation-html`** — the UI layer: the `& validate` binding behavior, the
  validation controller, and the error-display custom element/attribute. **Register this one** —
  it pulls in the core.
- **`@aurelia/validation-i18n`** — optional, localizes validation messages via `@aurelia/i18n`.

## Registration

```typescript
import Aurelia from 'aurelia';
import { ValidationHtmlConfiguration } from '@aurelia/validation-html';
import { MyApp } from './my-app';

Aurelia
  .register(ValidationHtmlConfiguration)
  .app(MyApp)
  .start();
```

Customize defaults (default trigger, etc.) when needed:

```typescript
import { ValidationHtmlConfiguration, ValidationTrigger } from '@aurelia/validation-html';

ValidationHtmlConfiguration.customize(options => {
  options.DefaultTrigger = ValidationTrigger.change;   // default is focusout
});
```

## Defining rules (fluent API)

Resolve `IValidationRules` and define rules in the constructor with `.on(target).ensure(prop)`.

```typescript
import { resolve } from 'aurelia';
import { IValidationRules } from '@aurelia/validation';

export class SignupForm {
  private rules = resolve(IValidationRules);

  username = '';
  email = '';
  age: number | null = null;

  constructor() {
    this.rules
      .on(this)
      .ensure('username')
        .required()
        .minLength(3).withMessage('Username must be at least 3 characters')
      .ensure('email')
        .required()
      .ensure('age')
        .satisfies(v => v == null || v >= 18).withMessage('Must be 18 or older');
  }
}
```

Built-in rules: `required()`, `minLength(n)`, `maxLength(n)`, `minItems(n)`, `maxItems(n)`,
`min(n)`, `max(n)`, `range(min, max)`, `between(min, max)`, `equals(value)`, `matches(regex)`,
`satisfies(fn)` (custom predicate, may be async), `satisfiesRule(ruleInstance)`.

Modifiers: `.withMessage(text)` (supports `$displayName`, `$value`, `$rule` placeholders),
`.withMessageKey(key)`, `.displayName(name)`, `.when(predicate)` (conditional), `.tag(tag)`
(selective validation), `.then()` (run the next rule only if the previous passed — good for
gating an expensive async check behind a cheap one).

`required()` rejects `null`, `undefined`, and empty or whitespace-only strings — not `false` or `0`. Use `.satisfies(...)`
for strict boolean/zero checks.

The built-in `email()` rule is deprecated in RC.1/RC.2. If email format checking is needed, use a custom rule backed by a maintained parser; a short regular expression is not a complete email validator.

## The validation controller

The controller orchestrates validation and tracks results. Create one **scoped to the form
component** with `newInstanceForScope` so the `& validate` bindings in the template find it.

```typescript
import { resolve, newInstanceForScope } from 'aurelia';
import { IValidationController } from '@aurelia/validation-html';
import { IValidationRules } from '@aurelia/validation';

export class SignupForm {
  private controller = resolve(newInstanceForScope(IValidationController));
  private rules = resolve(IValidationRules);

  username = '';
  email = '';

  constructor() {
    this.rules.on(this)
      .ensure('username').required().minLength(3)
      .ensure('email').required();
  }

  async submit() {
    const result = await this.controller.validate();
    if (result.valid) {
      // proceed
    }
  }
}
```

Child components that share the same form resolve the parent's controller with plain
`resolve(IValidationController)` (no `newInstanceForScope`).

Controller API: `validate(instruction?)` → `Promise<{ valid, results }>`, `reset(instruction?)`,
`revalidateErrors()`, `addObject(obj)` / `removeObject(obj)`, `addError(message, obj, prop?)` /
`removeError(result)`, `addSubscriber(sub)` / `removeSubscriber(sub)`. Current results are on
`controller.results` (each has `valid`, `message`, `propertyName`, `object`).

## Template: `& validate` and showing errors

Apply the `& validate` binding behavior to the bindings you want validated. Trigger forms:
`& validate` (default trigger), `& validate:'blur'`, `& validate:'change'`,
`& validate:'changeOrBlur'`, `& validate:'focusout'`, `& validate:'manual'`.

```html
<form submit.trigger:prevent="submit()">
  <input value.bind="username & validate">
  <input value.bind="email & validate:'blur'">

  <!-- Manual error list from the controller -->
  <ul>
    <li repeat.for="result of controller.results" if.bind="!result.valid">
      ${result.message}
    </li>
  </ul>

  <button type="submit">Sign up</button>
</form>
```

For per-field display, the `validation-errors` custom attribute collects a field's errors:

```html
<div validation-errors.from-view="usernameErrors">
  <input value.bind="username & validate">
  <span class="error" repeat.for="err of usernameErrors">${err.result.message}</span>
</div>
```

A ready-made `validation-container` custom element is also registered for wrapping an input plus
its error output.

## Custom rules

```typescript
import { BaseValidationRule } from '@aurelia/validation';

class UniqueEmailRule extends BaseValidationRule {
  async execute(value: string): Promise<boolean> {
    return !(await emailExists(value));   // true === valid
  }
}

// rules.on(this).ensure('email').required().then().satisfiesRule(new UniqueEmailRule());
```

## Gotchas

- If a field is skipped or focusout fails while reading `validateBinding`, check that the binding uses the
  same controller you validate. Create one in scope as above or pass one explicitly, for example
  `value.bind="email & validate:'focusout':controller"`. A missing controller can go unnoticed until focusout.
- Without arguments, `controller.validate()` checks active validation bindings and objects registered
  with `addObject()`. An omitted field can leave the result valid. To check a specific property, use
  `await controller.validate({ object, propertyName })`.
- Register `ValidationHtmlConfiguration` (the `-html` package), not the bare core configuration.
- `required()` passes for `false`/`0`; use `satisfies` for those.
- For localized messages, register `@aurelia/i18n` first, then `ValidationI18nConfiguration`.

## Sources

- [Official validation packages](https://github.com/aurelia/aurelia/tree/v2.0.0-rc.2/packages/validation)
- [RC.1 and RC.2 deprecations](https://aurelia.io/blog/2026/10/5/aurelia-2-rc1-rc2-what-you-missed/)
