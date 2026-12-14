# Selector Answers

## Selectors used in `style.css`

| Target | Selector | Why it works |
|--------|----------|--------------|
| All products | `#products article` | Descendant selector: every `<article>` inside the products section. |
| Direct wrapper of the products | `#products > div` | Child selector: only the `<div>` directly inside the section. |
| Product titles | `#products h3` | Element selector scoped to the section, so other `h3` headings are untouched. |
| Prices | `#products data` | Prices use the semantic `<data>` element, so no class is needed. |
| Featured product | `#products .featured` | Class selector for the one product that is different. |
| Featured product's button | `#products .featured button` | Descendant selector: a button inside the featured product only. |
| Disabled button | `button:disabled` | Pseudo-class that matches the `disabled` attribute, with no extra class. |
| First / last list items | `section ul li:first-child`, `section ul li:last-child` | Structural pseudo-classes round the top and bottom of the list. |
| Hovered buttons | `button:hover` | Pseudo-class that applies only while the pointer is over a button. |
| First letter of each title | `#products h3::first-letter` | Pseudo-element that styles only the first letter. |

## Difference between the selector types

- **Element selector** (`h3`, `button`): targets every element of that tag. Broad and simple.
- **Class selector** (`.featured`): targets any element with that `class`. Reusable across many elements.
- **ID selector** (`#products`): targets the one element with that `id`. An ID must be unique on the page and has higher specificity than a class.
- **Descendant selector** (`#products article`): a space means "anywhere inside", at any depth.
- **Child selector** (`#products > div`): `>` means "direct child only", one level down.
- **Pseudo-class** (`:hover`, `:disabled`, `:first-child`): selects an element by its state or position, not by its name or attributes. A pseudo-element such as `::first-letter` styles a part of an element.
