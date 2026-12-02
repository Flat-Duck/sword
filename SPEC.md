# Sword implementation plan

Sword is Rustavel's server-side HTML template engine. It brings Blade-style
directives, components, and slots to Rust through `*.sword.html` files. The
Cargo package will be `rust-avel-sword`, imported as `rust_avel_sword`. It
will render through MiniJinja initially and offer an optional Laravel Rust
adapter.

## Architecture and ownership

| Piece | Owns |
| --- | --- |
| Sword engine | Grammar, template lookup, source diagnostics, component and slot semantics, escaping, render inputs, and typed errors |
| MiniJinja backend | Private translation and rendering through MiniJinja's public APIs, with errors mapped back to the original Sword template |
| Laravel adapter | Provider registration, view discovery, request context, framework helpers, and conversion to a Laravel view response |

The standalone engine must run without Laravel. Use an optional `laravel`
Cargo feature for the adapter. Keep both framework and MiniJinja types out
of the standalone API. Start with a private backend module and a small
Sword-owned render API with serializable data and typed errors.

MiniJinja initially evaluates expressions. Sword owns the supported
expression subset and its documented behavior. Keep a conformance suite
so that a future backend can implement the same contract. Application logic
and asynchronous I/O run in Rust handlers before rendering. Laravel
helpers receive the render context through the adapter.

## Template and compatibility contract

A Sword view lives at `resources/views/orders/index.sword.html`. In Laravel,
the target call is `view("orders.index", data)`.

```html
<x-layout title="Orders">
    <x-slot name="header">Your orders</x-slot>

    @forelse(orders as order)
        <x-order-row :order="order" />
    @empty
        <p>You haven’t placed any orders yet.</p>
    @endforelse
</x-layout>
```

Reuse Blade's directive and tag names with a documented expression subset.
Use `order.reference` for fields supplied by Rust. Quoted props such as
`title="Orders"` are literals, and `:order="order"` binds an expression.
Document the rules for truthiness, missing values, scope, and whitespace.
Arbitrary `@php` blocks and PHP function calls are outside the language
scope.

| Behavior | Delivery |
| --- | --- |
| Escaped interpolation, Blade comments, and literal directive escaping | First render |
| `@if`, `@elseif`, `@else`, `@foreach`, `@forelse`, and basic loop metadata | First render |
| Components, literal and bound props, default and named slots, and HTML attribute merging | Components and layouts |
| `@include`, `@extends`, `@section`, and `@yield` | Components and layouts |
| `@csrf`, `@method`, and validation errors | Laravel adapter |
| `@push`, `@stack`, `@once`, and richer loop metadata | Follow-on compatibility |

## Implementation milestones

### 1. Scaffold and verify the Laravel boundary

- Create the package skeleton in the workspace [AGENTS.md](../AGENTS.md),
  register the crate in Cargo, and keep it unpublished during development.
- Check the view extension and engine registration APIs in the workspace's
  pinned `laravel-rust` 0.1.0 release. Verify the required Rust and MiniJinja
  versions from the resolved manifests. Build a fixture through the normal
  Laravel bootstrap.
- Prove that the adapter can register Sword by extension while existing
  Jinja views continue to render. If the pinned release lacks a required
  hook, use an explicit adapter render entry point, document the hook
  needed for `view()` resolution, and check a newer Laravel release for it.

### 2. Render the first page

- Parse nested directives and quoted expressions with source spans.
  Translate to MiniJinja and map failures to the original template name,
  line, and column where available.
- Apply HTML escaping explicitly for Sword files. Define safe formatting
  for text and quoted attributes and use a trusted-markup boundary for
  rendered components and slots.
- Render the orders page with populated and empty lists. Test escaping,
  nested blocks, malformed syntax, and standalone rendering without a
  Laravel dependency.

### 3. Add components and layouts

- Define lookup and scoping for components, props, slots, includes, and
  layouts. Resolve templates through registered roots or embedded sources
  and detect dependency cycles.
- Compare rendered HTML from paired Sword and Blade fixtures for the
  behaviors in scope. Cover nested slots, prop defaults, attribute
  precedence, and inheritance. Use PHP only to run the reference fixtures.

### 4. Complete the Laravel adapter

- Exercise Sword and Jinja views side by side. Document and test precedence
  when both extensions match one view name. Use Laravel's CSRF, method
  spoofing, and validation facilities in a form fixture.
- Define development reload and production cache invalidation for includes
  and components. Keep request data out of cached templates. Document
  installation, feature flags, Rust requirements, and supported Laravel
  versions.
- Run `cargo check`, `cargo clippy -- -D warnings`, and `cargo test` for
  standalone and Laravel builds. Check release builds and verify the crate
  name on crates.io before publication.

## Path to native Laravel adoption

1. Prepare a minimal upstream integration patch, a Laravel fixture, and
   render conformance results for the Laravel team's review.
2. If Laravel adopts Sword, move view registration, request context, and
   framework helpers into the native integration. Keep names, syntax,
   escaping, and rendered output consistent across standalone Sword, the
   external adapter, and native Laravel integration.
3. If Laravel makes Sword the default, provide and test a path for existing
   Jinja `.html` views. Document migration for mixed-template applications.
4. Deprecate the external adapter once an equivalent native integration
   ships in a supported Laravel release. Retire it after users have a
   supported migration path. Evaluate replacement of the private
   MiniJinja backend independently against the same conformance suite.

## References

- [Laravel Blade](https://laravel.com/php/docs/blade)
- [Laravel Rust templates](https://laravel.com/rust/docs/templates)
- [MiniJinja public API](https://docs.rs/minijinja/latest/minijinja/)
