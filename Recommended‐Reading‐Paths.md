# Recommended Reading Paths

Different readers need different entry points.

This page helps you choose a reading path based on your role.

## Default reading path

For most readers, the recommended order is:

1. `Readme.md`
2. `Expression/Readme.md`
3. `Language/Readme.md`
4. `IR/Readme.md`
5. `Libraries/Readme.md`
6. `Profiles/Readme.md`
7. `IDE/Readme.md`

This path mirrors the architectural stack of the repository.

## If you are a language designer

Recommended path:

1. `Readme.md`
2. `Expression/Readme.md`
3. `Language/Readme.md`
4. selected documents under `Expression/`
5. selected documents under `Language/`

Focus on:
- source authority,
- semantic ownership,
- control structures,
- state and cycles,
- type model,
- execution meaning.

## If you are working on IR or compiler architecture

Recommended path:

1. `Readme.md`
2. `Expression/Readme.md`
3. `Language/Readme.md`
4. `IR/Readme.md`
5. `IR/Execution IR.md`
6. `IR/Derivation rules.md`
7. `IR/Construction rules.md`
8. `IR/Identity and Mapping.md`
9. `IR/Lowering.md`
10. `IR/Backend contract.md`

Focus on:
- validated meaning,
- derivation boundaries,
- attribution continuity,
- lowering discipline,
- backend-facing contracts.

## If you are working on libraries or primitive definitions

Recommended path:

1. `Readme.md`
2. `Libraries/Readme.md`
3. relevant intrinsic library documents
4. `Language/Readme.md` when semantic interaction matters

Focus on:
- primitive ownership,
- intrinsic behavior,
- execution-local semantics,
- boundaries between intrinsic libraries and profiles.

## If you are working on optional capabilities or ecosystem integration

Recommended path:

1. `Readme.md`
2. `Profiles/Readme.md`
3. profile-specific documents
4. `IR/Readme.md`
5. `Language/Readme.md`

Focus on:
- profile ownership,
- capability isolation,
- ecosystem assumptions,
- external dependency boundaries.

## If you are working on the IDE

Recommended path:

1. `Readme.md`
2. `Expression/Readme.md`
3. `Language/Readme.md`
4. `IR/Readme.md`
5. `IDE/Readme.md`
6. IDE-specific documents

Focus on:
- program model,
- source authority,
- normalization,
- observability,
- debugging,
- authoring ergonomics without semantic drift.

## Rule of thumb

Do not start with the part you want to build.

Start with the layer that gives that part its authority.