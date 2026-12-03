# Typed components: design proposal

Status: **implemented** with the decisions recorded at the end. Differences from this proposal:
registration returns `Result<Self, ComponentError>`; render-time failures are ordinary located
render errors rather than a new `Error::Component` variant; strict attributes are the
`STRICT_ATTRIBUTES` associated const; a literal-named `<x-dynamic-component>` is typed and a
runtime name that resolves to a typed component is an error.

## What problem this solves

Today a component is a template plus an optional `@props([...])` line. Props are untyped, a
misspelled or missing prop is silently blank or a strict-undefined error deep in the template,
and defaults live in template text. Blade's answer is a PHP class that is built from the tag
attributes by the container. Sword should not copy that: there is no container, no reflection
and, per the workspace rules, no string-keyed service lookup.

The Rust-native answer is a **props struct** that serde fills from the tag. The compiler and
serde then give the checking: missing fields, wrong types, defaults, renames, and enums for
closed sets such as `kind="warning"`.

## What it looks like

```rust
use rust_avel_sword::{Component, ComponentError, Html, Sword};
use serde::{Deserialize, Serialize};

#[derive(Deserialize, Serialize)]
#[serde(rename_all = "snake_case")]
enum Kind { Info, Warning, Danger }

#[derive(Deserialize, Serialize)]
struct Alert {
    kind: Kind,                       // required: `<x-alert>` without it is an error
    #[serde(default)]
    dismissible: bool,                // default false
    #[serde(default)]
    label: String,                    // computed in `prepare` when empty
    message: Option<Html>,            // trusted markup, printed unescaped
}

impl Component for Alert {
    fn prepare(mut self) -> Result<Self, ComponentError> {
        if self.label.is_empty() {
            self.label = format!("{:?} alert", self.kind);
        }
        Ok(self)
    }
}

let sword = Sword::new(config).with_component::<Alert>("alert");
```

The template stays an ordinary file, `components/alert.sword.html`, and reads the props as plain
variables, exactly like an anonymous component:

```html
<div {{ attributes.merge(['class' => 'alert']) }}>
    <strong>{{ label }}</strong>
    @if(dismissible)<button>x</button>@endif
    {{ slot }}
</div>
```

```html
<x-alert kind="warning" :dismissible="true" class="mt-4">Disk almost full</x-alert>
```

A component with no registration is exactly what exists today. Registering one adds a typing
step in front of its template; nothing else about it changes.

## Semantics

| Aspect | Behaviour |
| --- | --- |
| Input | Tag attributes, with `-` read as `_` (as for `@props`). Literal attributes are strings; `:name="expr"` bindings keep their type. |
| Strings vs numbers | No implicit coercion. `size="3"` is a string, so a `u32` field fails with a hint to write `:size="3"`. Explicit beats guessing. |
| Required fields | A missing field is an error that names the component, the field and the tag's line and column in the caller. |
| Defaults | `#[serde(default)]` and `Option`. They live in Rust, not in `@props`. |
| Unknown attributes | Not passed to the struct. Sword splits them off and they become the `attributes` bag, as `@props` does today. A typo in a prop name therefore becomes an HTML attribute, as in Blade. Strict mode below. |
| Computed values | `prepare(self)` runs after deserialization and may fill fields. It is synchronous and must not block. |
| Template variables | Every field of the struct, by name. Slots stay template variables (`slot`, `header`), untyped. |
| `@props` in the template | An error for a registered component ("props are declared in Rust"). One source of truth. |
| `@aware` | Unchanged. A typed component's passed props join the same chain. |
| Dynamic components | `<x-dynamic-component component="alert">` uses the same typing. |
| Trusted markup | The `Html` newtype marks a prop as markup that is printed unescaped. Plain `String` is always escaped. This makes the escaped/trusted split visible in the type and matches `View::with_html` in the Laravel adapter. |

### How the declared names are found

The template compiler needs the field names, because MiniJinja binds variables by name when the
tag is translated. Serde already knows them: a derived `Deserialize` passes its field list to
`deserialize_struct`. At registration, Sword runs the type once through a probing deserializer
that records that list and stops. No derive macro and no hand-written list are needed. The
same list drives the attribute split above. A struct that uses `#[serde(flatten)]` has no
field list and is rejected at registration with a clear error.

### Errors

A new `Error::Component { component, source }`, mapped to the tag's call site by the existing
caller-context machinery, so the message reads like other render errors:

```text
page:12:5: <x-alert>: missing field `kind`
page:14:5: <x-alert>: invalid type: string "3", expected u32 (write :size="3" for a number)
```

Serde's text can contain the offending value. It is for the developer and the HTML error
page, not for logs: tracing keeps recording only the error kind, `component`, never the text.

## What has to change in the code

1. **Registry on `Sword`.** An immutable `Arc` map from component name to an erased
   `Fn(Value) -> Result<Value, ComponentError>`, filled by `with_component` while building and
   never mutated afterwards. It is `Send + Sync` and it is a startup-time registration like
   routes, not a runtime service locator. The name is the one that already appears in markup.
2. **Translation consults the registry** for the field list of a tag's component. The
   translation cache key must therefore include the registry, which is the point to fix a
   latent issue anyway.
3. **Adapter.** `SwordServiceProvider` becomes a builder (`SwordServiceProvider::new()
   .component::<Alert>("alert")`) and the adapter gets a cache per engine instead of one
   process-wide 128-entry cache. That also resolves the open note that the adapter cache is
   not keyed by `ViewFinder` and is shared between applications.
4. **Codegen at the tag.** For a registered component, the tag compiles to the existing
   `with` bindings followed by one call, `__sword_typed("alert", props)`, whose result binds the
   declared names for the include. Anonymous components compile exactly as now.
5. **Docs and tests.** README section, checklist entry, roadmap tick.

Nothing in the framework-neutral core needs Laravel. Request data does not reach a
component, so a component cannot read the session or database; pass what it needs as props.

## Alternatives considered

- **`@props` plus validation only.** Smallest, but defaults and types stay in template text and
  nothing is checked by the compiler. This is the fallback if the registry is too much.
- **A `Component` trait with a hand-written `PROPS` list or a derive macro.** More explicit, but
  the probing deserializer gives the same list for free and avoids a proc-macro crate.
- **Props as one object (`{{ props.kind }}`).** Needs no registry at translation time, but
  makes typed and anonymous templates read differently and breaks moving a component between
  the two.
- **Blade-style classes with injected services.** Rejected on the workspace rules above.

## Risks and open questions

- **Silent typos in strict-looking APIs.** An unknown attribute becomes an HTML attribute, as in
  Blade. Offering `strict_attributes()` per component (unknown attribute is an error) is cheap;
  it needs your preference.
- **Literal numbers.** Requiring `:size="3"` is explicit but verbose for authors used to HTML.
  Attribute-style coercion can be added later without breaking anything.
- **Error text and values.** See Errors. If you want values never to appear in error text, I
  would strip serde's quoted value, at some cost in clarity.
- **Cost.** One JSON conversion of the props per typed tag. Anonymous components are unaffected.
- **Compile time.** Components are registered in Rust, so adding a typed component is a rebuild.
  That is the trade for the checking, and template-only components remain available.

## Staged plan

1. `Component`, `Html`, the probing deserializer and the registry, with unit tests for field
   discovery (renames, defaults, `Option`, `flatten` rejection).
2. Tag codegen and `__sword_typed`, with fixtures proving a typed component renders the same
   bytes as the equivalent anonymous one, plus error-location tests.
3. Adapter builder and the per-engine cache, with the existing adapter tests plus a
   two-applications-in-one-process test.
4. Docs, `@aware` and dynamic-component interaction tests, and a concurrency test.

## Decisions I need from you

1. Go ahead with the props-struct design above, or fall back to `@props` plus validation?
2. Unknown attributes: Blade-style (become attributes) by default, with an opt-in strict
   mode, or strict by default?
3. Literal numbers: require `:size="3"` (proposed) or coerce `size="3"`?
4. Is a per-engine adapter cache, replacing the process-wide one, acceptable?

## Decisions taken

1. Props-struct design. 2. Unknown attributes become attributes, with opt-in strictness. 3. Literals are
not coerced. 4. Per-engine adapter cache.
