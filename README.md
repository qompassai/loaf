# Loaph

![The Loaph mascot — a tiger in a perfect cat loaf](assets/loaph-mascot.png)

**Efficient laziness, held to the highest standard.**

Loaph is a Rust framework built from the two contracts in the Qompass AI
estate that have already passed the rule of three:

1. **The MCP server lifecycle** — how an estate MCP server starts,
   configures itself, serves, and shuts down.
2. **The core + surface app shape** — a framework-free core crate that
   holds the domain logic, and a single surface crate that alone pins
   the framework and owns the presentation layer.

The doctrine is lazy on purpose. A tiger in a perfect cat loaf —
paws tucked, tail invisible, maximum predator at minimum motion — is
not doing nothing; it has arranged itself so that nothing needs doing.
Loaph does the boring, footgun-shaped work once, correctly, so nobody
re-derives it per project: the wrong thing should be inexpressible,
and the right thing should be the path of least resistance.

## The name

Most people are lazy, and most frameworks pretend otherwise. Loaph
acknowledges it and designs for it: hold the standard so high, and
make the safe path so easy, that laziness and correctness stop being
opposites. The mascot is the smug anime tiger-loaph above — he has
seen your footgun, and he is not moving; the framework handles it.

## Status

Pre-release, design stage. No code has landed yet. The contracts are
being harvested from the estate's production servers and apps, and
candidate contracts graduate from the BuiltWithRust corpus programme —
a deep-dive census of production Rust projects whose recurring
practices, proven across at least three projects, are the framework's
payload. See [DESIGN.md](DESIGN.md).

## A note on crates.io

The framework is **Loaph**. The `loaf` crate on crates.io is an
unrelated, dormant project and has nothing to do with this framework.
Loaph's facade crate is planned to publish as
[`tigerloaph`](https://crates.io/crates/tigerloaph) (the names `loaph`
and `tigerloaph` were verified available on crates.io 2026-12-18; not
yet published).

## Licence

Licensed under the Apache License, Version 2.0. See
[LICENSE](LICENSE). Copyright 2026 Qompass AI.
