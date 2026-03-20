# Repository Architecture

The FROG repository is organized by architectural responsibility.

This matters because FROG is not defined as one monolithic document. It is defined as a structured specification stack.

## Top-level architecture

### `Expression/`
Defines the canonical source representation of `.frog` programs.

This layer describes what is saved, how source-visible program objects are represented, and how the source form is serialized.

Typical concerns:
- metadata,
- types,
- interface,
- diagram structure,
- front panel,
- widgets,
- control structures,
- state and cycles,
- icon and IDE-facing source metadata.

### `Language/`
Defines normative execution semantics for validated program meaning.

This layer owns language meaning that should not be tied to only one source section or only one primitive document.

Typical concerns:
- evaluation meaning,
- control semantics,
- type and execution rules,
- observable execution behavior,
- structural meaning after validation.

### `IR/`
Defines the open execution-facing representation derived from validated program meaning.

This is the handoff layer between validated language meaning and downstream execution preparation.

Typical concerns:
- execution IR,
- derivation rules,
- construction rules,
- identity and mapping,
- lowering boundaries,
- backend consumption contracts.

### `Libraries/`
Defines the intrinsic standardized primitive vocabularies of the language.

This is where built-in executable primitive families are specified.

Typical concerns:
- arithmetic,
- logic,
- comparison,
- arrays,
- timing,
- core dataflow primitives,
- intrinsic execution-local behavior.

### `Profiles/`
Defines optional standardized capability families that should remain outside the intrinsic language core.

This separation prevents the intrinsic core from being polluted by platform- or ecosystem-dependent capabilities.

Typical concerns:
- interop,
- connectivity,
- foreign runtime integration,
- optional capability surfaces.

### `IDE/`
Defines IDE architecture and user-facing development responsibilities.

This layer is not the language itself. It explains how authoring, inspection, observability, debugging, snippets, and guided workflows relate to the language foundation.

Typical concerns:
- program model,
- palette architecture,
- express authoring,
- execution observability,
- debugging,
- probes,
- watch views,
- snippets.

## Why this split exists

The split is intentional.

It allows FROG to remain:
- open,
- modular,
- implementable by multiple actors,
- understandable by role,
- evolvable without collapsing everything into one document.

It also avoids a common failure mode where source syntax, language semantics, runtime assumptions, IDE behavior, and optional capabilities become inseparable.

## Practical reading rule

A useful mental model is:

- `Expression/` = what is authored and saved
- `Language/` = what the validated program means
- `IR/` = what is handed to execution-oriented downstream layers
- `Libraries/` = what intrinsic primitives exist and how they behave
- `Profiles/` = what optional capability families exist beyond the intrinsic core
- `IDE/` = how tools expose, edit, observe, and debug the system

## Cross-layer discipline

A healthy FROG repository requires constant boundary discipline.

Questions should always be asked in the right place:
- Is this source representation?
- Is this language meaning?
- Is this IR derivation?
- Is this primitive specification?
- Is this optional profile-owned capability?
- Is this IDE behavior?

That discipline is essential for long-term stability.