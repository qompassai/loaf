# Loaph — design notes

Status: design stage, pre-release. This document is a stub: it states
the two contracts Loaph is built from and where the rest comes from.
It is not yet a specification.

## Contract 1 — the MCP server lifecycle

Every estate MCP server lives the same life: resolve configuration
(XDG-conformant paths), initialise logging and state, bind and serve
its tool surface, answer health and version probes honestly, and shut
down cleanly on signal. That lifecycle has been re-derived by hand in
dozens of servers; Loaph states it once, as a contract with a reference
implementation, so a new server is a tool surface plus a main that
declares it — the lifecycle itself is never rewritten.

## Contract 2 — the core + surface app shape

An estate app is two crates. The **core** crate is framework-free: it
holds the domain service and its typed errors, and it can be tested
headlessly with no runtime in the room. The **surface** crate alone
pins the framework — it owns the app definition, routing or component
tree, and the one place where core errors are mapped to surface
responses. Nothing else in the tree names the framework, so a
framework upgrade, or a second surface, touches exactly one crate.

## Where candidate contracts come from

Loaph grows by graduation, not by speculation. Candidate contracts are
harvested by the BuiltWithRust corpus programme: deep dives over
production Rust projects, organised by the framework each project
uses (and by framework-free discipline where none is used). A practice
that recurs across at least three independent projects, with its
contracts named, is a candidate; a candidate that survives the
estate's own gates becomes part of Loaph. Two contracts have already
made that crossing — the pair above. The rest earn their way in.
