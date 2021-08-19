It takes time to figure out where styles are coming from in any framework. Here are some notes related to Vuetify.

## Mixins

### Theme

When styling components you should ideally use the [`theme` mixin](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/styles/tools/_theme.sass) like so:

```sass
+theme(op-component-name) using ($material)
```

This will apply light and dark classes to your components, which is why the Vuetify source uses it a lot. `$material` is the `$material-light` and `$material-dark` palettes from `variables` and both will be applied with use of this mixin. Doing so will make it easier to implement a light/dark theme overall.

## Application styles

| File | Notes
| - | -
| components/VApp/VApp | `v-application` background color and text colors
| styles/utilities/_text | `v-application` `font-weight` class
| styles/elements/_global | `v-application` font-family and line-height
| [styles/elements/_typography](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/styles/elements/_typography.sass) | `v-application` typography styles (not H1-H6 tags, only old display class names)
| [styles/generic/_colors]() | `v-application` text and background color-based classes