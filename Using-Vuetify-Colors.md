I have lost many hours to this topic, in part because I am a color nerd. There are numerous ways to invoke your chosen theme colors through code, which of course, is the ideal way. However there are limitations to be aware of.

## Use Vuetify's core `v-color` directive

See [source code for this directive](https://github.com/vuetifyjs/vuetify/blob/master/packages/vuetify/src/directives/color/index.ts).

🟢 Minimal setup on part of developer

🟢 Invokes Vuetify's core color utility functions such as `classToHex` to assign color

🔴 Future uncertain/likely deprecated — was removed from [directives index in 2020](https://github.com/vuetifyjs/vuetify/commit/bc1c557b92740a77c17b63496efb9173fcd5eb93), but still exists for now

🔴 A bit difficult to figure out how to use without an example — [see mine here](https://codesandbox.io/s/vuetify-color-directive-to-set-color-5r0cgk?file=/src/components/MyComponent.vue)

🔴 No support for generated tonal ranges — relies on default `colors` (from core) and `$vuetify.theme.currentTheme` — a way around this may be to provide a robust theme definition by hand instead of letting Vuetify generate the ranges automagically — without this any attempt to invoke a variation such as "lighten-3" will fall back on the base color

🔴 Does not support SVG properties such as `fill`