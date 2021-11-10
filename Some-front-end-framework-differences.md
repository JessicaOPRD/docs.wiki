# Invoking event handler (function) passing child data to parent scope

## AngularJS

You do not have to rely on `$scope` beyond the component definition for this to work.

If the event is custom (not `ng-change` from `ng-model`, etc), the following will work:

Assign event listener to child component as passed parameter of type `=`:

```js
scope: {
  onSpecialChange: '=?opSpecialChange'
}
```

When triggering `onSpecialChange`, confirm it exists:

```js
if (angular.isDefined($attrs.opSpecialChange)) {
  vm.onSpecialChange(emittedValue);
}
```
I recall it's not enough to attempt `angular.isFunction(vm.onSpecialChange)` with this setup. I think it may always exist as a function when defined with `&`, even if a handler hasn't actually been assigned.

In the parent the assignment will look like:

```js
<op-radio-chip-input
  op-special-change="$ctrl.onSeatCapacityChange"
>
```

Notice the method was passed as a value and is not invoked in the event handling assignment, as we might expect. If you are not trying to pass a value, it makes more sense to use `&` assignment and invoke as `op-special-change="$ctrl.onSeatCapacityChange()"`. However, by default neither `ng-change` or custom functions/event handlers seem to support passing arguments representing the change in this manner, even using `$event` like so: `$ctrl.onSeatCapacityChange($event)`. This might be unique to the version of AngularJS at hand. You can sometimes get around this if another model represents the changed value, but I have never liked needing to rely on an outside value to track the change: `$ctrl.onSeatCapacityChange($ctrl.anotherModel)`

The parent's handler would look like:

```js
function onSeatCapacityChange(emittedValue) {
  console.log('The value has changed', emittedValue);
}
```

# Creating template-level reference to component API

My first convention was to explicitly name this property `api`. However, in newer frameworks I often we the `ref` attribute used for this purpose.

## AngularJS

This can be done by assigning an object as a property within the component.

```js
scope: {
  api: '=?opApi'
},
```

```js
angular.extend(vm, {
  api: {}
});
```

The intended "public" functions can be assigned like so:

```js
angular.extend(vm.api, {
  getNumPages: getNumPages
});
```

The reference will be captured like so from the parent:

```js
<op-pagination
  op-api="$ctrl.paginationApi"
>
</op-pagination>
```
