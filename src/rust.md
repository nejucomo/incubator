# Rust Toolchain

## Signature-Verification Keys as Dependency Specifiers

This project modifies Cargo to avoid relying on human-meaningful crate names strictly _except_ where the local crate / workspace author has exlicitly selected them. Then, in order to depend on and retrieve any crates not created by the local author, the only way to specify those crates is by a per-crate signature verification key.

Remote crate fetching/resolution proceeds by examining metadata and downloading contents of crates only after verifying proper signatures.

Crate publication requires generating a signing key pair, signing releases, and distributing those signed releases. The distribution mechanism if only used for discovery/matching but not defining crate topology (as currently happens with crates.io via it's intermediation of names).

Note, this project idea is distinct from a common notion of having centrally managed human meaningful names which _also_ use some kind of signature scheme.

## Per-crate Security Sandboxing via WASM

**Synopsis:** A highly invasive alternative build system which outputs each crate's code / static state to WASM individual WASM modules.

**Motivation:** Mitigate supply chain attacks: compromise of the capability to publish a crate currently enables complete control of the process of rust which transitively depends on that compromised crate. The goal of this project is to mitigate that so that compromise of the capability to publish a crate can only impact downstream projects in-so-far as restrictions imposed by a WASM module boundary (e.g. memory safety, call-boundary access constraints).

### The Spectrum of Possibility

I assume this would introduce considerable constraints visible at the language layer.

At one end of the spectrum we can already target `wasm32-unknown-unknown` or WASI with a rust monolith (where many crates are combined to produce a single WASM module) and explicit WASM-cross-module bindings. This doesn't provide any protection between crates, but does allow building around WASM boundaries explicitly.

The other end of the spectrum is magical and would be "you just cargo build with a special flag, and some/most crates will build into a WASM-compartmentalized megalith with WASM-layer interdependencies reflecting the crate boundaries." This seems hard / thorny.

So it there a "pretty good" middle ground? It's easy to imagine moving from the current-day end of the spectrum towards better composition in an opt-in manner. For example, maybe there's a new build tool or cargo mode, and some framework/helper crates that make cross-WASM calls more streamlined/ergonomic based on the assumption that this tool/system defines both sides of the boundary. 
