# What is FROG?

FROG stands for **Free Open Graphical Language**.

It is an open graphical dataflow programming language designed to represent computation as explicit executable graphs.

## Core idea

In FROG, a program is not primarily described as a sequence of textual instructions.

Instead, a program is described through:
- typed nodes,
- typed ports,
- directed graph connections,
- explicit control regions,
- structured interface boundaries,
- optional front-panel and widget layers.

Execution follows data availability, dependency structure, explicit control semantics, intrinsic primitive behavior, optional profile-owned capabilities, and explicit local-memory rules.

## Why FROG exists

Graphical programming has historically shown strong advantages in:
- accessibility,
- system visibility,
- orchestration clarity,
- natural parallelism,
- instrumentation and control workflows,
- engineering productivity.

However, many historical graphical environments have been tightly coupled to proprietary tooling, runtime models, and vendor ecosystems.

FROG exists to separate:
- the language,
- the IDE,
- the runtime,
- the compiler,
- the execution backend,
- the vendor.

That separation is necessary if graphical dataflow programming is to become a real open ecosystem rather than a closed product island.

## Main ambitions

FROG is intended to support both:
- fast prototyping and expressive system design,
- demanding execution contexts such as industrial automation, embedded systems, deterministic workloads, and heterogeneous compute targets.

Its ambition is not to make engineering trivial.
Its ambition is to move complexity toward the real system being built rather than toward syntax-heavy representation.

## Architectural principles

FROG is built around several durable principles:

### 1. Graph-first representation
Programs are represented as executable graph structures.

### 2. Open source format
The source representation is intended to remain explicit, inspectable, and toolable.

### 3. Layer separation
Expression, Language, IR, Libraries, Profiles, and IDE are distinct architectural layers.

### 4. Hardware agnosticism
The language should not be owned by one hardware vendor, one runtime, or one execution target.

### 5. Long-term implementability
The specification must support future validators, runtimes, compilers, IDEs, and backend ecosystems.

## What FROG is not trying to be

FROG is not a thin clone of any historical graphical environment.

It is not intended to replicate a closed ecosystem under another name.

It is intended to provide a modern, open, inspectable, industrially serious foundation for graphical dataflow programming.