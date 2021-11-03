# Problem

Many native HTML elements and CSS frameworks expect a direct nesting order such as:

```html
<table>
  <tr>
    <th>Column A</th>
    <th>Column B</th>
  </tr>

  <tr>
    <td></td>
    <td></td>
  </tr>
</table>
```

```html
<div class="row">
  <div class="col-6"></div>
  <div class="col-6"></div>
</div>
```

Wrapped in custom components, the structure becomes less intuitive:

```html
<op-gallery>
  <div class="row">
    <op-gallery-image>
      <div class="col-1">
        ...
      </div>
    </op-gallery-image>
  </div>
</op-gallery>
```

This can interfere with intended nesting styles or even default layout behavior. Not every component-based framework has an "easy" or intuitive fix. Below are some fixes for reference when moving between frameworks.

# Workarounds

## AngularJS

Note that AngularJS did once support a `replace` property on the component definition, to be used in conjunction with `transclude`. This has been deprecated.

### Apply `ng-transclude` directive using attribute form, not tag form

This will likely only prevent some nesting in a grouped scenario, but everything helps. Instead of:

```html
<div class="row">
  <ng-transclude></ng-transclude>
</div>
```

Attempt:

```html
<div class="row" ng-transclude>
```

### Add classes to the root `$element` passed to the constructor (`link`/`controller`)

There may be another way to do this, but the strategy works in applying expected style classes to the outer root element:

```js
function RadioChipInput($scope, $element, $attrs, ctrls) {
  $element.addClass('.col-1');
}
```

**Resulting structure**

```html
<div class="row" ng-transclude>
  <op-gallery-image class="col-1">
    ...
  </op-gallery-image>
</div>
```

### Wrap the root element's children in a new tag via the `compile` function

As [shown on Stack Overflow](https://stackoverflow.com/a/14107024).

```js
function(tElement, attrs) {
  var content = angular.element('<div class="row"></div>')
  content.append(tElement.children());
  tElement.replaceWith(content);
}
```
