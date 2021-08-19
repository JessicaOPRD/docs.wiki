Front-end importing and exporting has been historically unkind to developers. Below are some gotchas:

## Sass

Coming from a background with LESS, I was confused about why two popular Sass flavors and file extensions existed. [Here is a good Stack Overflow breakdown](https://stackoverflow.com/a/43321755). Essentially `.sass` is older and space-sensitive, and `.scss` is newer and more like traditional CSS. However `.sass` is not deprecated and it is a matter of choice.  I personally think Sass has made itself very confusing by supporting two flavors.

### Know which library is building your Sass

There have been many command line libraries in this space. You might not know what's building it if you use Webpack with `sass-loader`. As I'm writing this [you can use either `dart-sass` or `node-sass`](https://github.com/webpack-contrib/sass-loader#getting-started) to power `sass-loader`. `node-sass` has support for [things like importers](https://github.com/sass/dart-sass/issues/801#issuecomment-818478796) but appears to have fallen out of favor/behind. If you install `dart-sass` manually, you will get: "dart-sass@1.25.0: This package has been renamed to 'sass'." So maybe I have just come into this space at a very confusing time. But you will want to know which is building your files before you get too committed to the way you do imports/exports.

### `~` alias for `node_modules`

If your Sass files will be loaded through Webpack's `sass-loader`, you can import like so:

```scss
@import '~vuetify/src/styles/styles.sass';
```

Which points to 'node_modules/vuetify/src/styles/styles.sass'.

However, if you need to build a stand-alone CSS file that is not present in your JavaScript, but still uses the same source files, it makes more sense to build directly with your Sass compiler. Unfortunately this is where the magic of Webpack might haunt you, as the `~` is not recognized by `dart-sass`/`sass`.

The solution I have found is to remove the tilde from the Sass files:

```scss
@import 'vuetify/src/styles/styles.sass';
```

Next compile by declaring a load path:

```
sass --load-path=node_modules path/to/src.sass dist/path/to/dist.css"
```

The seems to work with both `sass` (^1.25.0) and `sass-loader` (^8.0.2). I'm not sure when the `~` became optional. Or was it always? 😦