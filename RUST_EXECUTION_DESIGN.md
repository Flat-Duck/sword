# Rust computation in templates: evaluation and proposal

Status: **closed, nothing implemented.** Milestone 5 was cancelled: computation stays in
handlers (option A). This evaluation is kept for reference if the question returns.

## What problem this solves

Blade has `@php ... @endphp`, so a template can compute a value, format a price, or branch on
something awkward to express in markup. Sword's expressions are deliberately small: no
function calls, no filters, no `~`. Everything a template needs must already be in its data.
That keeps templates safe to read and cheap to reason about, but it has a cost: presentation
helpers such as money, dates, pluralization, or "initials of a name" must be computed in the
handler for every view that shows them.

The question is whether Sword should let a template run Rust, and if so, how.

## Options

### A. Compute in the handler (today)

Keep calculations and I/O in the Rust handler and pass serializable results. Nothing to build.
Fully typed, fully testable, and the data boundary stays obvious.

Its weakness is only repetition: the same formatting is prepared in many handlers, and a
template that loops over rows cannot format each row without the handler pre-formatting them.

### B. Registered typed helpers

Register named, pure Rust functions with the engine and call them in expressions:

```rust
fn money(cents: i64) -> String { format!("${}.{:02}", cents / 100, cents % 100) }

let sword = Sword::new(config).with_helper("money", money)?;
```

```html
<td>{{ money(row.price) }}</td>
```

Properties, following the typed-components design:

- **Typed, not stringly.** A helper is a Rust function over `Deserialize` arguments returning
  `Serialize`, `Result<_, HelperError>`, or `Html` for trusted markup. serde converts the
  arguments from template values, so a wrong type is an error at the call site that names the
  helper and the line, not a silent coercion.
- **Explicit registration at startup**, in an immutable per-engine registry, like components.
  No global registry and no lookup by a name chosen at runtime. A template can call only what
  the application registered.
- **Pure and synchronous.** A helper receives its arguments and nothing else: no request, no
  session, no database. It must not block. Anything needing I/O stays in the handler.
- **Escaping.** Return values are escaped like any value unless the helper returns `Html`.
- **Arity** is fixed by the function; `Option` trailing arguments are allowed.
- **No MiniJinja types leak.** Helpers are written against serde, never `minijinja::Value`.

What has to change in the code:

1. The expression contract gains one form, `name(args)`, where `name` must be a registered
   helper. Calls to anything else stay a syntax error, with a message that lists the
   registered names. Today that error says function calls are not supported, so this is a
   deliberate, documented relaxation, and it is the main cost of this option.
2. Translation consults the registry, as it already does for typed components, so the cache
   key already covers it.
3. A runtime function dispatches to the registered closure, with errors mapped to the call
   site by the existing source map.
4. Adapter: `SwordServiceProvider::new().helper("money", money)?`.
5. Tests, README, checklist.

Risks: helpers invite logic into templates, which is the thing the small expression language
prevents. Keeping them pure and synchronous bounds that, and it is the same trade the typed
components already made.

### C. Compile-time `@rust` blocks

A procedural macro or build script compiles trusted template blocks into Rust in the
application binary and reports compiler errors against the template. This would give real Rust
in templates with full type checking, but it needs a concrete design for scope and borrowing
(which variables a block sees and by what type), incremental builds, diagnostics, and
interoperability with runtime-loaded `.sword.html` files, which by definition are not known at
compile time. It would be a separate opt-in crate and workflow, not a feature of the runtime
engine, and is large enough to deserve its own proposal if there is demand.

### D. Runtime execution of Rust text

An installed application cannot execute Rust from an edited template without a compiler or an
interpreter. Embedding either turns the template directory into a code-execution surface.
**Rejected.** It is not part of the Sword contract and this document does not propose it.

## Recommendation

1. **Keep A as the default** and say so in the docs: calculations and I/O belong in handlers.
2. **Build B only if you want it.** It is the one option that removes real repetition without
   adding an execution surface, and it fits the project's typed-registration style. It also
   changes the expression contract, so it is a decision, not a default.
3. **Do not build C now.** Revisit it as a separate crate if B is not enough.
4. **Reject D.**

`@rust` as a directive is not proposed. Under B the call syntax is an ordinary expression, so
there is nothing for a block directive to add.

## Decisions I need from you

1. Build registered typed helpers (option B), or stay with handler-side computation (option A)
   and close Milestone 5 as documentation only?
2. If B: are `name(args)` calls in expressions an acceptable change to the expression
   contract, limited to registered helpers?
