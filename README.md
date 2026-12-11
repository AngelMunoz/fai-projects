# fai-projects

Personal monorepo for custom Fai libraries (`packages/`) and applications (`apps/`).

## Layout

```text
fai-projects/
├── fai.toml            # Workspace manifest (members: apps/*, packages/*)
├── fai.lock            # Shared dependency lockfile (committed)
├── AGENTS.md           # Agent guide for porting and developing projects in Fai
├── packages/
│   └── core/           # Starter shared library (with inline contracts & named tests)
└── apps/
    └── sandbox/        # Starter executable importing `core.Core`
```

## Common commands

Run from the workspace root (`E:\fai-projects`):

```sh
fai check                   # Type-check all workspace members + closed `example:` contracts
fai test                    # Run all inline contracts and named `tests/` suites
fai fmt                     # Canonically format all `.fai` files
fai run -p sandbox          # JIT-run the `sandbox` app
fai build -p sandbox        # AOT-build the `sandbox` app
fai deps                    # Inspect the resolved workspace dependency graph
```

## Adding a new project

```sh
# New application (auto-discovered by `apps/*`)
fai init apps/my-app

# New shared library (auto-discovered by `packages/*`)
fai init packages/my-lib --lib

# Depend on a workspace library from an app
fai add -C apps/my-app --path ../../packages/my-lib --as my_lib

# Depend on an upstream Fai package (e.g. json, cli, http-client, web, sqlite)
fai add -C apps/my-app --git https://github.com/Krzysztof-Cieslak/fai.git --subdir packages/json --as json
```

After adding a new member, run `fai resolve` or `fai check` at the workspace root to update `fai.lock`.

## Opening in Zed

Open `E:\fai-projects` directly as the Zed project folder — `zed-fai` will launch `fai lsp --project E:\fai-projects`, which loads the whole `[workspace]` cleanly.
