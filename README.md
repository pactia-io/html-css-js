# @pactia/html-css-js

Surface stack package for Pactia: static or progressively enhanced HTML, CSS and JavaScript.

```pactia
import @pactia/kernel;
import @pactia/html-css-js;

product Site {
  #html_css_js

  > Every page works without JavaScript.
}
```

Install with `pactia add @pactia/html-css-js`. Requires `@pactia/kernel` 1.2 or later, which defines `@stack`.

## Exports

| Symbol | Scope | What it says |
| --- | --- | --- |
| `#html_css_js` | product | Markup and styles first; JavaScript enhances after first paint; no server API unless a backend stack is imported. Fills `@stack` with `surface: html-css-js`, `delivery: static`, `responsive: true`. |

## Versions

Semver tags on this repository (`v1.0.0`, …). Published tags are never moved.
