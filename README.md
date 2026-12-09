# Cascade Court

Which CSS rule wins, and why? Paste HTML and CSS, click an element, and every rule that competed for each of its properties is put on trial: the winner, the losers, and the exact step of the cascade that decided each case.

**Live:** https://thiraphat-ps-dev.github.io/cascade-court/

One HTML file. No build step, no dependencies, no network requests.

## What you get

For the selected element, properties are grouped into:

- **Contested**: more than one declaration applies. The winner is listed first, and every loser gets the reason it lost, for example *"Layer. Unlayered styles beat every layer, and this one is in layer components."*
- **Uncontested**: a single declaration applies.
- **Only in dismissed rules**: rules that would set the property but do not apply right now.
- **Inherited**: values that come from an ancestor, with a link to jump to it.
- **Browser defaults**: inherited properties that the browser's own style sheet changes on the way down, such as `font-weight` on an `h2`.

Dismissed rules say why they are out: a `@media` query that is false at the preview's width, a `@supports` condition that is false, a selector that needs `:hover` or `:focus`, or a rule that styles `::before` rather than the element.

Longhands are folded back into the shorthand you wrote (`margin`, `border`, `font`) when the whole family had the same trial. Declarations the browser drops, such as `colr: red`, are flagged under the CSS editor with their line number.

## How the court decides

1. **Relevance.** The selector must match the element, and every `@media` and `@supports` condition around the rule must be true.
2. **Importance.** `!important` beats a normal declaration.
3. **Style attribute.** `style=""` beats every style sheet at the same importance.
4. **Layers.** For normal declarations a later layer beats an earlier one, and unlayered styles beat every layer. For `!important` the order flips. Nested layers such as `base.reset` are ordered too.
5. **Specificity.** Compared as (ids, classes, types). `:is()`, `:not()` and `:has()` take their most specific argument, `:where()` counts as zero, and `:nth-child(… of S)` adds the specificity of `S`.
6. **Source order.** When everything else ties, the later declaration wins.
7. **Inheritance.** An inherited property with no declaration takes the nearest ancestor's value.

CSS nesting is resolved the way the spec defines it: a nested rule behaves like `:is(parent)` plus its own selector.

## Checked against the browser

The preview is a real document, so every verdict is checked. The winning value is forced onto the element with an inline `!important`, and the computed style must stay the same. Each case shows **Browser agrees**, or a **Browser disagrees** note with the value the browser actually computed.

## Limits

- The browser's own style sheet is not part of the trial. It only appears where it changes an inherited value.
- `@container` conditions are not evaluated: their rules are treated as applying and marked "not checked". `@scope` and `@starting-style` rules are skipped, and `@import` is never loaded.
- Animations and transitions are ignored.
- Values are shown the way the browser serializes them, so `#2563eb` appears as `rgb(37, 99, 235)`.

## Privacy

The page has a Content-Security-Policy of `default-src 'none'`, which blocks every network request. The preview is a sandboxed frame without scripts, and the HTML you paste is stripped of `<script>`, event handler attributes and `javascript:` links before it is shown. Nothing is stored.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4186
```

## License

MIT
