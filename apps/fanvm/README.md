# fanvm

A Node.js version manager written in Fai, structured around declared capability DI and a single composition root.

## Commands

```sh
fanvm install [VERSION] [--lts|-l] [--current|-c] [--default|-d]
fanvm use [VERSION] [--lts|-l] [--current|-c]
fanvm uninstall [VERSION] [--lts|-l] [--current|-c]
fanvm list [--remote|-r] [--update|-u] [--limit|-n <N>]
```

Examples:

```sh
fai run -p fanvm -- --help
fai run -p fanvm -- list
fai run -p fanvm -- list --remote --update --limit 10
fai run -p fanvm -- install 22 --default
fai run -p fanvm -- use 22
fai run -p fanvm -- uninstall 22
```

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `FANVM_HOME` | `<localDataDir>/fanvm` | Directory for `versions/`, `current`, and `index.json`. |
| `FANVM_MIRROR` | `https://nodejs.org/dist` | Base URL for Node.js release downloads (also honors `NVM_SOURCE_BASE_URL`). |
| `FANVM_NODE` | `<FANVM_HOME>/current` | Set on activation so `PATH` can point at the active Node.js link. |

## Architecture

- [`Domain.fai`](src/Domain.fai) — pure types, version spec parser, release matching, archive URL computation, `index.json` decoder, and table formatter. Zero effects.
- [`Capabilities.fai`](src/Capabilities.fai) — validated `Config` plus effect-polymorphic capability records (`Registry 'e`, `Store 'e`, `Ui 'e`).
- [`Commands.fai`](src/Commands.fai) — command workflows taking narrow open-record capability subsets (`runUse`, `runUninstall`, and `runListLocal` accept only `{ store, ui | _ }` and are statically unable to touch the network).
- [`Cli.fai`](src/Cli.fai) — pure `cli.Args` program definition and validation.
- [`Adapters.fai`](src/Adapters.fai) — production adapters backed by `http-client` (streaming downloads), `process` (`tar`), `Platform`, `FileSystem`, and `Console`.
- [`Main.fai`](src/Main.fai) — single composition root extending `defaultRuntime` with `ProcessHost.native`, validating `Config` once, and opening `HttpClient.withClient` only for commands that require `Registry`.
