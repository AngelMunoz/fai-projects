# platform

Operating system, architecture, home directory and environment helpers for
Fai CLI tools in this workspace. It has no dependencies beyond the standard
library: external commands go through a caller-supplied `Platform.Runner`,
usually a thin adapter over the `process` package.

```fai
import platform.Platform as Platform
```

## What it covers

- `parseSystemName` / `parseArchName` map `uname` and Windows
  `PROCESSOR_ARCHITECTURE` values to the `Os` and `Arch` types.
- `detect` / `detectOs` / `detectArch` read the current machine. Windows
  needs no command, because the OS is known from the native path encoding
  and the architecture is an environment variable.
- `homeDirectory` / `localDataDirectory` find per-user folders from
  `USERPROFILE`, `HOME`, `LOCALAPPDATA` and `XDG_DATA_HOME`.
- `pathEntries` / `hasPathEntry` / `addPathEntry` edit `PATH` style
  values, with case-insensitive matching on Windows.
- `setUserVariable` sets a Windows user variable with `setx`. Other
  systems use `ensureShellExports`, which keeps `export` lines inside a
  marked block in `.bashrc` or `.zshrc`, so re-running replaces them.
- `createDirectoryLink` / `replaceDirectoryLink` create a directory
  symlink, with a `mklink /J` junction fallback on Windows.
- `makeExecutable` runs `chmod +x` off Windows, because the filesystem
  capability can copy permissions but cannot set a mode itself.

## Supplying a runner

Adapt the `process` package once, in the application:

```fai
let runner : Platform.Runner { Concurrency, ProcessHost.Process } = {
  run = fun executable arguments ->
    match Process.run runtime Process.defaults (Process.command executable arguments) with
    | Err error -> Err (Process.errorToString error)
    | Ok output ->
      match Process.expectSuccess output with
      | Err error -> Err (Process.errorToString error)
      | Ok output ->
        match Process.stdoutText output with
        | Ok text -> Ok (String.trim text)
        | Err error -> Err (Process.errorToString error)
}
```

## Deliberate limits

- Setting a user environment variable off Windows is an error, not a
  silent no-op.
- `replaceDirectoryLink` refuses to delete a real file or directory.
- Unknown system or machine names are kept as text in `UnknownOs` and
  `UnknownArch`, so callers can report them instead of guessing.
