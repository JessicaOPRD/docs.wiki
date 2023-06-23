Documentation has improved greatly in the past few years especially on MDN. As I review practices I will keep a list of shorthand notes.

## General Tips

* Use implicit roles over explicit ones whenever possible
* Use landmarks and "[skipnavs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/main#skip_navigation)"

## Tags

### Sectional

| Tag Name | Number | Common Uses | ARIA Role (implicit) | Role Type | Notes
| - | - | - | - | - | -
| `<body>` | 1️⃣ | | `generic` | |
| `<article>` | ♾️ | Independent unit — Forum post, blog entry, item card, widget  | `article` | Document structure | ⚪ If it is self-contained and could be used similarly in more than one place, it is an article ⚪ Should have a heading tag ⚪ Should have `time` tag ⚪ Can be nested where relationships exist: 1️⃣ Blog Post ♾️ Blog Post Comments
| `<aside>` | ♾️ | Sidebars, callouts | `complementary` | Landmark | ⚪ Nothing in documentation specifies this is a good use for sidebar navigation? ⚪  Also flow content

### Flow Content

| Tag Name | Number | Common Uses | ARIA Role (implicit) | Role Type | Notes
| - | - | - | - | - | -
| `<main>` | 1️⃣ | Flow content such as `article`, `aside`, `h1`, `table` | `main` | Landmark | ⚪ Do not include child elements that will repeat across pages, such as navigation — page-level content only