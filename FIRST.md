# FIRST Programming Language

<p align="center">
  <strong>A new language. A different way to build software.</strong>
</p>

<p align="center">
  <code>.fst</code> · Revision 3 · Early Development
</p>

---

## Overview

**FIRST** is an independent programming language project designed to bring together a distinctive syntax and a structured standard library.

Its syntax takes inspiration from multiple programming language ecosystems, including Rust, C#, C++, and Python, while maintaining its own identity.

FIRST is being developed as a complete language ecosystem, including its frontend, backend, runtime, and standard library.

## Features & Design

- **Custom Syntax** — A unique syntax designed specifically for FIRST.
- **Typed Functions** — Explicit function declarations and return types.
- **Control Flow** — Structured conditional statements.
- **Standard Library** — Built-in `std` namespace.
- **Development Environment** — Designed with future tooling and IDE integration in mind.
- **`.fst` Files** — FIRST's native source file extension.

## Syntax Preview

### Functions

```rust
func A():
    // Function body
end
```

### Conditional Statements

```rust
if condition then:
    // Execute when true
elseif another_condition then:
    // Alternative condition
else:
    // Default branch
end
```

### Standard Library

FIRST defines its own standard library namespace:

```rust
std.profity
std.env
std.func
std.fn
std.studio
std.h
```

These namespaces are part of the Revision 3 language design.

> Note: Syntax snippets are specification previews, not guarantees of executable behavior in the current development build.

## Project Structure

The FIRST ecosystem is planned around several major components:

| Component | Responsibility |
|---|---|
| Frontend | Source processing and language analysis |
| Backend | Code generation and execution integration |
| Runtime | Language execution environment |
| Standard Library | Built-in functionality |
| Tooling | Developer utilities and integrations |

The actual repository structure is maintained alongside implementation.

## File Extension

FIRST source files use:

```text
.fst
```

Example:

```text
hello.fst
```

## Development Status

<code>Early Development</code>

FIRST is actively being developed.

Current development focuses on:

- Language frontend implementation
- Backend implementation
- Runtime architecture
- Standard library development
- Tooling and developer experience

Features are subject to implementation progress.

## Language Specification

FIRST follows **Revision 3** of its language specification.

The Revision 3 syntax is the source of truth for language development. Implementations should follow the specification rather than independently changing language syntax.

## Contributing

Contributions, technical discussions, and suggestions are welcome.

When contributing:

1. Respect the Revision 3 specification.
2. Preserve established syntax and language conventions.
3. Avoid introducing undocumented syntax changes.
4. Keep frontend, backend, and runtime responsibilities clearly separated.
5. Include tests for implementation changes.

## License

License information will be added when the project license is established.

---

<p align="center">
  <strong>FIRST Programming Language</strong><br>
  <sub>Built from the first line.</sub>
</p>
