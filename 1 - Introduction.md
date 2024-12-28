**di-tory** is a lightweight dependency injection library for TypeScript.

## Motivation

The library is designed to enable writing clean and testable code without
cluttering the codebase with dependency injection boilerplate or relying
on a heavy dependency injection framework.

So the `di-tory` is:

- **Lightweight**: The library is designed to be as small as possible.
- **Type Safe**: The library is written in TypeScript and provides type-safe DI.
- **Framework Agnostic**: The library is designed to be used with any framework or without any framework.
- **Platform Agnostic**: The library is designed to be used in Node.js, the browser, or any other platform.

## Installation

```ts
npm install di-tory
```

## Examples

- [Getting Started Example](https://github.com/DScheglov/di-tory/tree/main/examples/getting-started)
- [Express Example](https://github.com/DScheglov/di-tory/tree/main/examples/express)

## [Concepts](./2---Concepts.md)

The library is based on the following concepts:

- [Module](./2---Concepts.md#module): A container for instances and methods.
- [Module Builder](./2---Concepts.md#module-builder): A builder for a module.
- [Visibility](./2---Concepts.md#visibility): A way to define the visibility of instances and methods.
- [Resolver](./2---Concepts.md#resolver): A function that creates an instance, resolving its dependencies.
- [Lifecycle (Scope)](./2---Concepts.md#lifecycle-scope): A way to manage the lifecycle of instances.
- [Implementation](./2---Concepts.md#implementation): A way to define a module methods.
- [Initializers](./2---Concepts.md#initializers): A way to resolve circular dependencies, by initializing instances after their creation.

## [Module Builder API](./3---ModuleBuilder-API.md)

The library core is a `ModuleBuilder` object, which is used to define a module structure.

The `ModuleBuilder` is exposed as a factory function `Module`, so you cna import it like this:

```ts
import { Module } from 'di-tory';
```

The `ModuleBuilder` has the following methods:

- [`.private(resolvers, scope?)`](./3---ModuleBuilder-API.md#privateresolvers-scope-method): Defines resolution rules for private instances.
- [`.public(resolvers, scope?)`](./3---ModuleBuilder-API.md#publicresolvers-scope-method): Defines resolution rules for public instances.
- [`.privateImpl(implementation)`](./3---ModuleBuilder-API.md#privateimplimplementation-method): Defines private methods.
- [`.publicImpl(implementation)`](./3---ModuleBuilder-API.md#publicimplimplementation-method): Defines public methods.
- [`.init(initializers)`](./3---ModuleBuilder-API.md#initinitializers-method): Defines initializers for instances.
- [`.create(params)`](./3---ModuleBuilder-API.md#createparams-method): Creates an instance of the module.

## [Lifecycle (Scope)](./4---Life-Cycles.md)

*... coming soon ...*
