Documentation has improved greatly in the past few years especially on MDN. As I review practices I will keep a list of shorthand notes.

## General Tips

* Use implicit roles over explicit ones whenever possible
* Use landmarks and "skipnavs"

## Tags

### Core

| Tag Name | Number | Common Uses | Implicit ARIA Role | Landmark | Skip Navigation | Notes
| - | - | - | - | - | - | -
| `<body>` | 1️⃣ | Root | `generic` | | |
| `<main>` | 1️⃣ | Flow content such as `article`, `aside`, `h1`, `table` | `main` | ✔️ | [`id`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/main#skip_navigation) | ⚪ Do not include child elements that will repeat across pages, such as navigation — page-level content only