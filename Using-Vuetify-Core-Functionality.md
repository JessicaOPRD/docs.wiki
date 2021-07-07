## Mixins

Vuetify offers many compositional mixins that may be helpful to developers who already use the Vuetify library.

### Why to use
* Well-designed and get a lot of use
* Standardized approach for many needed behaviors
* Custom components built on them will be consistent with Vuetify library
* Can import and use with ES5+ or Typescript
* Good training wheels for learning re-usable Vue patterns
* Handle many accessibility/Section 508 needs

### Why not to use
* Officially a private API that could change, so you will need to keep up with changes (or create own repo or copy into your project)
* If unfamiliar with TypeScript, need to learn to read it or refer to compiled ES5 (which is not on GitHub?)
* Vuetify source uses pattern that may be different to many Vue developers (`render` instead of `<template>`), but mixins can be used regardless of pattern

### Remember helpful base components if it makes more sense to use them

Remember also that Vuetify encapsulates helpful re-usable functionality in base components that can be wrapped and re-used to create more advanced components. These components are typically not used on their own, but are good building blocks. Using them circumvents accessing the internal private API directly. Some examples are:

* [VInput](https://vuetifyjs.com/en/components/inputs/)
* [VItem and VItemGroup](https://vuetifyjs.com/en/components/item-groups/)

### Summary of helpful mixins

| Mixin | Factory? | Dependencies | Description 
| - | - | - | -
| [Groupable](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/mixins/groupable/index.ts) | ✔️ | Extends Registrable | ⚪ Use on components that can be grouped such a `VChip` and `VBtn` ⚪ Manages `isActive` property and active classes for component (the child) ⚪ Registers component (the child) to a parent namespace
| [Registrable](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/mixins/registrable/index.ts) | ⛔ | | ⚪ Uses `provide`/`inject` [Vue feature](https://vuejs.org/v2/api/#provide-inject) to register/unregister children to parent namespace ⚪ Simplifies parent-child communication that otherwise needs to happen through `$parent`, scoped slots, or possibly store
| [Selectable](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/mixins/selectable/index.ts) | ⛔ | Extends VInput | ⚪ Uses `model` [Vue feature](https://vuejs.org/v2/api/#model) to describe model property and event (`inputValue` and `change`) ⚪ Use for elements that have a raw HTML `value` property that means something other than selected/unselected in group contexts (`VCheckbox`, `VSwitch`, `VRadio`) ⚪ Manages `true`/`false` value, color, creation of internal HTML checkbox, etc ⚪ Does not seem to work with `Groupable`, use `Toggleable` instead or see `VRadio`.
| [Toggleable](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/mixins/toggleable/index.ts) | ✔️ | | ⚪ Uses `model` [Vue feature](https://vuejs.org/v2/api/#model) to describe model property and event (`value` and `input` by default) ⚪ Manages value Boolean update and emit ⚪ Also uses `isActive` to determine state from prop value ⚪ Used by `VChip`, `VBtn`, `VListItem`

### Examples

You can `extend` these (see `VCheckbox`), however there is a learning curve to the rendering methods if you are accustomed to Vue or Angular templates. Mostly these also make good examples for developing similar components from base mixins.

| Component | Dependencies | Description
| - | - | -
|[VInput](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/components/VInput/VInput.ts) | Validatable | ⚪ Creates and manages its own `internalVaue` based on an internal model event ('input' by default) ⚪ Creates and manages its own `computedId` (which I think is Vue's `_uid` per component instance) ⚪ Renders template
| [VItem](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/components/VItemGroup/VItem.ts) | Groupable mixin | ⚪ Maintains internal `isActive` property managed by own `toggle` method ⚪ Maintains active class for item ⚪ Renders template
| [VItemGroup](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/components/VItemGroup/VItemGroup.ts) | Groupable mixin (for `register`/`unregister` of child items) | ⚪ Tracks and manages child items via registrable registration ⚪ Assesses value of child `value` and `internalValue` ⚪ Manages own group `internalValue` ⚪ Renders template

#### Extending

```js
import VCheckbox from 'vuetify/es5/components/VCheckbox/VCheckbox'

export default VCheckbox.extend({
  name: 'op-jumbo-checkbox'
})
```

### Some naming conventions to use in your own components

Vuetify uses these internally, and it can be helpful to use similar conventions in custom components. I just love seeing how other developers name things.

| Name of property or method | Description |
| - | - |
| `internalValue` | What I had come to call `localValue`. This value is maintained inside the component as local state and emitted externally when appropriate. In `VInput` is an alias for `lazyValue`, which is set from `value` during setup.
| `inputValue` | An alternative model value property name for selectable components where `value` has another meaning (such as "dog", "Silver Falls", etc). Compare to raw HTML `value` for checkboxes. This model indicates whether the component has been selected.
| `isActive` | Whether or not the component is active. Used in `Toggleable` components.
| `computedId` | Refers to unique internal ID for the component. May wrap the Vue `_uid`. This may also be the convention used to describe any computed value. I've often used `translatedId` or similar, but this makes good sense.
| `isFocused` | The same I had come to use to determine if an input is in focus.