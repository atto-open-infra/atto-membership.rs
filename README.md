# atto-membership.rs

Distributed cluster membership, gossip protocols, node discovery and failure detection.

Part of [Atto Open Infra](https://github.com/atto-open-infra): public, independently adoptable infrastructure building blocks. This repository is in initial design and implementation; the capabilities below are targets, not verified features.

## Scope

Node identities, gossip, suspicion and membership views. Provide a reusable implementation with explicit configuration, typed errors and documented failure semantics. Product-specific control planes, billing and hosted operations are outside this component's scope.

## Architecture and interfaces

Define versioned contracts before implementation. Keep transport, persistence and clock dependencies injectable where relevant. Expose Rust APIs first, then Atto-native interfaces and stable C ABI or wire protocols where justified. Bound queues, memory and retries; propagate cancellation and deadlines across asynchronous boundaries.

### Candidate dependencies

- [atto-transport.rs](https://github.com/atto-open-infra/atto-transport.rs)

These are proposed integration boundaries, not existing build dependencies. Public code must build without private Atto Infra repositories. Avoid duplicate canonical implementations.

## Implementation language policy

Rust is the initial implementation language for infrastructure code. Adopt Atto incrementally as compiler, runtime and conformance support mature; retain interoperability and reproducible builds. Atto guest execution must be fully AOT-compiled and zero-GC capable, with deterministic resource reclamation. Support single-threaded and multithreaded execution where applicable.

**Python is blacklisted.** Do not add Python source, scripts, tests, benchmarks, generators, notebooks, build tooling or CI automation. Do not introduce a Python runtime or Python package dependency. Use Rust, Atto, shell or appropriate declarative tooling instead.

## Correctness and qualification

- Failure suspicion is not proof of death; test churn and delayed packets.
- Specify safety and liveness assumptions, resource bounds and error behavior.
- Add positive, negative, concurrency and fault-injection tests as applicable; use formal models for critical protocols.
- Publish evidence through [conformance](https://github.com/atto-open-infra/atto-open-infra-conformance) and distinguish unexecuted tests from passing tests.

## Roadmap

1. Specify contracts, invariants and non-goals.
2. Implement a minimal Rust reference component and deterministic tests.
3. Qualify failure recovery, interoperability and resource bounds.
4. Add Atto implementations or bindings when supported; compare behavior against the reference.
5. Publish versioned releases, examples and reproducible benchmarks.

## Getting started and contributing

Clone this repository to review the design. Build and test commands will be documented when implementation exists. Do not claim production readiness without qualification. Follow organization governance, submit changes through pull requests and identify AI model/flavor in AI-assisted commits and PR metadata. Licensing must be established explicitly before distribution.

## Mandatory implementation gates

- Define versioned contracts, explicit failure assumptions and compatibility before implementation.
- Atto execution is fully AOT; no interpreter fallback. JIT is limited to optimization and instrumentation. Static and dynamic linking and dispatch are permitted.
- Enforce deterministic reclamation, bounded memory and cancellation cleanup; qualify single-threaded and multithreaded execution where applicable.
- Pin and review dependencies, use least-privilege CI, prohibit secret leakage and require reproducible negative tests.
- Enforce the Python blacklist in CI, including tracked source and build dependencies; documentation alone is not enforcement.
- Record AI model/flavor in commits and PR metadata. Require reviewed changes and explicit evidence before release.
