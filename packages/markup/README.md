# markup

Format-neutral markup tree substrate for Fai DSLs: an opaque,
effect-parameterized `Node 'e` plus a pure escaping combinator.

## Layers

- [`Node`](src/Node.fai) — opaque `Node 'e`, `Tag`, and `Attr`; constructors,
  `addChild`/`addAttr` combinators, observers, `map`, `resolvePar` for
  parallel suspension resolution, and the bottom-up `fold` every consumer
  builds on. Children and attributes are stored in `Array`s.
- [`Escape`](src/Escape.fai) — `escapeWith`, a pure rule-table escaper.
  Callers supply the rules; HTML text, HTML attribute, and other formats differ.

What lives elsewhere on purpose: format-specific knowledge belongs in
format packages (for example `html` for HTML void-tag safety, HTML DSLs,
declarative shadow DOM, and HTML rendering; or future `xml`/`jsx` packages).
The test suite carries spikes to prove DSLs build on the public API alone.

## Example

```fai
let tree = Node.element (Node.tag "div") [Node.attr "id" "main"] [Node.text "hi"]

count : Node.Folder Int { }
let count = {
  comment = fun _ -> 1,
  defer = fun thunk -> thunk (),
  element = fun _ _ kids -> 1 + Array.foldl (+) 0 kids,
  fragment = fun kids -> Array.foldl (+) 0 kids,
  raw = fun _ -> 1,
  text = fun _ -> 1
}
example: Node.fold count tree = 2
```

## Effects

Building nodes is always pure. A `Suspend` thunk's effect `'e` runs only
when `fold` forces it, through the `defer` handler: strict consumers force
it during the fold, lazy consumers (streams) re-suspend it.
