# html

HTML layer over [`markup`](../markup): type-level void safety, strict and
streaming renderers, declarative shadow DOM, and two interoperable HTML DSLs.

## Modules

- [`HtmlTag`](src/HtmlTag.fai) — opaque `HtmlTag 'kind` with `Void`/`Normal`
  markers, the 16 void tag constants, the `tag`/`voidTag` validators, and
  the `element`/`voidElement` constructors. A void tag with children is a
  compile error: `voidElement` takes no children.
- [`Html`](src/Html.fai) — HTML entity tables over `Escape.escapeWith`,
  `render : Node 'e -> String / 'e`, `renderStream : Node 'e -> Stream String 'e / 'e`,
  public `renderFolder`/`streamFolder` for custom `Node.fold` composition,
  and declarative shadow DOM primitives (`Mode`, `shadowTemplate`). Void tags
  render without a close tag and drop children even for foreign-built trees.
- [`Tags`](src/Tags.fai) — classic list-based HTML tag constructors (`div attrs kids`
  for normal elements, `img attrs` for the 13 living-standard voids).
- [`Attrs`](src/Attrs.fai) — named attribute helpers (`id`, `className`, `href`, ...),
  `classes`, `intAttr`, and boolean `flag`s that vanish when false.
- [`Shadow`](src/Shadow.fai) — declarative shadow DOM helpers (`template`, `host`,
  `define`) for the classic DSL, in `Open` and `Closed` modes.
- [`Prop`](src/Prop.fai) — opaque `Prop 'e` (`children`, `text`, `custom`, named
  attribute props, `intProp`, boolean `flag`s) and `split`.
- [`Feliz`](src/Feliz.fai) — Feliz-style single-prop-list tag constructors
  (`div [Prop.id "x", Prop.text "hi"]`), void tags that drop child/text props,
  and Feliz `host`/`define` shadow helpers.

The public API is functions only; there are no operators. Both DSLs build
[`markup`](../markup) `Node 'e` values, so `Tags` and `Feliz` nodes mix freely
in the same tree and render through `Html.render` or `Html.renderStream`.

## Examples

Classic DSL:

```fai
import html.Attrs as Attrs
import html.Html as Html
import html.Tags as Tags
import markup.Node as Node

let card = Tags.div [Attrs.id "card"] [Tags.p [] [Node.text "Hi"]]
example: Html.render card = "<div id=\"card\"><p>Hi</p></div>"
```

Feliz DSL:

```fai
import html.Feliz as Feliz
import html.Html as Html
import html.Prop as Prop

let card = Feliz.div [Prop.id "card", Prop.children [Feliz.p [Prop.text "Hi"]]]
example: Html.render card = "<div id=\"card\"><p>Hi</p></div>"
```
