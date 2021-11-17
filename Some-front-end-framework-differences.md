# Invoking event handler (function) passing child data to parent scope

## AngularJS

You do not have to rely on `$scope` beyond the component definition for this to work.

If the event is custom (not `ng-change` from `ng-model`, etc), the following will work:

Assign event listener to child component as passed parameter of type `&`, signaling a function:

```js
scope: {
  specialChangeFn: '&?opSpecialChange'
}
```

When triggering the local/internal `onSpecialChange` handler in the child, confirm a parent handler was provided on the parent instance:

```js
if (angular.isDefined($attrs.specialChangeFn) && angular.isFunction(vm.specialChangeFn)) {
  vm.specialChangeFn({
    $modelValue: emittedValue
  });
}
```
It is not enough to attempt `angular.isFunction(vm.specialChangeFn)`. It will always exist as a function when defined with `&`, even if a handler hasn't actually been assigned. (This may depend on version, but check for it.) You may need to wrap the custom event callback above in a `$timeout` depending on where the emitted value comes from. You cannot trust that another `ng-model` or property has been updated yet.

In the parent the assignment will look like:

```js
<op-radio-chip-input
  op-special-change="$ctrl.onSeatCapacityChange($modelValue)"
>
```

Notice the event value is passed as an object with named properties to match emitted property names. This allows you to pair the emitted values with template-level values as well. For instance:

```js
<op-radio-chip-input
  op-special-change="$ctrl.onSeatCapacityChange('equipment', $modelValue)"
>
```

The parent's handler would look like:

```js
function onSeatCapacityChange(type, emittedValue) {
  console.log('The value has changed', type, emittedValue);
}
```

# Creating template-level reference to component API

My first convention was to explicitly name this property `api`. However, in newer frameworks I often see the `ref` attribute used for this purpose.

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
