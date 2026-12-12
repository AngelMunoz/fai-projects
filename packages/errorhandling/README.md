# errorhandling

Sync `Option`, `Result` and `Validation` combinators for Fai, in the
style of [FsToolkit.ErrorHandling](https://github.com/demystifyfp/FsToolkit.ErrorHandling).
The async, task and computation-expression parts of that library have
no Fai equivalent, so they are deliberately out of scope here.

```fai
import errorhandling.Results as Results
```

## Modules

- `Results` — `map`, `mapError`, `bind`, `filter`, `orElse`,
  `orElseWith`, `either`, `eitherMap`, `eitherBind`, `apply`, `map2`,
  `map3`, `zip`, `zipError`, `ignore`, `ignoreError`, `setError`,
  `withError`, `defaultError`, `valueOr`, `tee*` and `ofOption`.
  `bind` is the piece the standard `Result` module does not have.
- `Options` — `map`, `bind` and `withDefault` over the standard
  `Option` module, plus `filter`, `orElse`, `orElseWith`, `zip`,
  `either`, `eitherBind`, `ofResult`, `toResult`, `traverseResult`,
  `sequenceResult`, `ignore` and `tee*`.
- `Validation` — a `Validation 'ok 'error` type alias for
  `Result 'ok (List 'error)`. `apply`, `map2`, `map3` and `zip`
  accumulate errors in argument order; `bind` short-circuits.
- `ResultOption` — combinators for the nested
  `Result (Option 'a) 'error` shape, where `None` is not an error.
- `Require` — checks that turn plain values into `Result` values:
  `filter`, `equalTo`, `isTrue`, `isFalse`, `some`, `none`, `empty`,
  `notEmpty` and `head`, each with a `With` twin that computes the
  error only on failure.
- `Traverse` — `traverseResultM` and `sequenceResultM` stop at the
  first error; the `A` forms accumulate all errors in input order.
  `traverseOptionM`, `traverseValidationA` and `partitionResults`
  cover the other shapes, for both `List` and `Array`.

## Reading chains

Every function takes the step first and the value last, so a chain
reads top to bottom with the pipe operator:

```fai
let checked =
  input
  |> Results.bind parseVersion
  |> Results.filter isSupported "unsupported version"
  |> Results.mapError describeError
```

There are no computation expressions in Fai, so a chain like this
replaces the F# `result { let! ... }` block. Nesting only remains
where a later step needs two earlier values at once, and `map2` or
`map3` usually covers that.

## Deliberate differences from FsToolkit

- No `AsyncResult`, `TaskResult` or builder modules: Fai programs
  run their effects directly, so a plain `Result` already carries
  the failure side.
- No operator modules (`<!>`, `<*>`, `>>=`): Fai has no custom
  operators, so named functions and `|>` do the job.
- `filter` on `Results` takes the error up front, matching
  `Require.filter`. FsToolkit keeps that check in `Req` only.
