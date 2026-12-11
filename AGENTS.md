# AGENTS.md — `fai-projects`

Guide for AI agents porting or building Fai libraries and applications in this workspace.

## Workspace layout

- Root manifest: `fai.toml` (`members = ["apps/*", "packages/*"]`, pinned to Fai `0.1.0`).
- Shared libraries live in `packages/<name>/` (`src/` for library modules, `tests/` for named `Test.Suite` specs).
- Runnable applications live in `apps/<name>/` (`src/Main.fai` is the default entry point).
- Commit `fai.toml` and `fai.lock`. Never commit `fai.local.toml`, `fai.local.lock`, or `.fai/`.

## Fast agent inner loop

Use Fai's machine-readable CLI and introspection queries instead of guessing types or APIs:

```sh
fai check --message-format=json            # Fast incremental typecheck + closed `example:` checks
fai check -p <pkg> --message-format=json   # Check one workspace member
fai test -p <pkg>                          # Run `example:`/`forall` contracts + `tests/` suites
fai run -p <app> -- <args>                 # JIT-run an application
fai fmt                                    # Enforce canonical 2-space layout
fai query api <Module>                     # Inspect exported signatures of a module
fai query type <Module.symbol>             # Inspect an inferred/declared type
fai query caps <Module.symbol>             # Inspect capability / effect footprint
fai query refs <Module.symbol>             # Find references across the workspace
```

## Fai language essentials (when porting code)

1. **Strict, pure, indentation-significant functional ML.** Two-space canonical layout (`fai fmt`); no classes, inheritance, exceptions, or ambient side effects.
2. **Explicit signatures on every exported binding:** `public` and `internal` bindings require a signature on the line above (`public name : Type / { Effects }`). Private helpers are inferred.
3. **Explicit effect rows & capabilities:** Pure arrows have no `/` suffix. Host effects (`Console`, `Clock`, `Random`, `FileSystem`, `Env`, `Concurrency`, `Net`, `Tls`) are passed explicitly via `Runtime` (or row-polymorphic `{ console : Console | _ }` for least authority) and declared after `/`:
   ```fai
   public main : Runtime -> Unit / { Console }
   let main runtime = runtime.console.writeLine "Hello!"
   ```
4. **Explicit external imports:** Same-package modules and stdlib (`Prelude`, `List`, `Array`, `Option`, `Result`, `Dict`, `Set`, `HashDict`, `HashSet`, `String`, `Bytes`, `Int`, `Float`, `Char`, `Stream`, `Instant`, ...) are automatically in scope. Dependencies from other packages require file-level imports:
   ```fai
   import core.Core
   import json.JsonDecode as JD
   ```
5. **Opaque types for encapsulation:** Use `public opaque type Name = ...` so callers cannot depend on internal constructors or record representation.
6. **Checked intent:** Keep concise `example:` and `forall ...:` contracts beside pure library functions (closed `example:` checks run automatically during `fai check`), and put larger test suites in `tests/*.fai` with a private typed `tests : Test.Suite Test.Context {}` root using `Test.describe` / `Test.test` / `Test.property` and `Expect.*`.
7. **Reuse upstream Fai packages** when porting (available from `https://github.com/Krzysztof-Cieslak/fai.git` under `packages/`): `cli`, `json`, `toml`, `yaml`, `csv`, `dotenv`, `config`, `encoding`, `uuid`, `regex`, `glob`, `diff`, `decimal`, `semver`, `unicode`, `compression`, `http-client`, `web`, `sse`, `sql`, `sqlite`, `postgres`, `process`, `logging`, `tui`, `llm`.

## Verification before finishing a task

1. `fai fmt --check` (or run `fai fmt`).
2. `fai check` (or `fai check -p <pkg>` for scoped edits).
3. `fai test` (or `fai test -p <pkg>`).
4. `fai run -p <app>` for affected executables.
