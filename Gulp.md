For development [Gulp](http://gulpjs.com) is used extensively to run tasks and processes. Currently the following Gulp and [NodeJS](https://nodejs.org) plugins are used:
* [Browser Sync](http://www.browsersync.io)
* [gulp-compass](https://www.npmjs.com/package/gulp-compass)
* [gulp-autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer)
* [gulp-uglify](https://www.npmjs.com/package/gulp-uglify)
* [gulp-notify](https://www.npmjs.com/package/gulp-notify)
* [gulp-rename](https://www.npmjs.com/package/gulp-rename)
* [gulp-concat](https://www.npmjs.com/package/gulp-concat)
* [gulp-svgmin](https://www.npmjs.com/package/gulp-svgmin)
* [gulp-svgstore](https://www.npmjs.com/package/gulp-svgstore)
* [gulp-htmlmin](https://www.npmjs.com/package/gulp-htmlmin)
* [gulp-imagemin](https://www.npmjs.com/package/gulp-imagemin)
 * [imagemin-advpng](https://www.npmjs.com/package/imagemin-advpng)
 * [imagemin-pngcrush](https://www.npmjs.com/package/imagemin-pngcrush)
 * [imagemin-mozjpeg](https://www.npmjs.com/package/imagemin-mozjpeg)
* [gulp-image-resize](https://www.npmjs.com/package/gulp-image-resize)
* [gulp-run-seq](https://www.npmjs.com/package/gulp-run-seq)
* [RequireJS](http://requirejs.org/)

### Development:
For general development run:
`gulp`

This will automatically watch for changed files and compile SASS, rebuild Jekyll, concatenate and minify JS, and minify `_site` Jekyll generated HTML. It will also launch Browser Sync to reload changes.

### SVG Sprites:
To generate SVG sprites and minify them, run:
`gulp svg-sprite`

### Image Sizes:
To generate different portfolio image sizes, run:
`gulp image-sizes`
This will automatically generate different images sizes from the source files.

_**Note:** This task can take a while to complete._

### Minifying Images:
To minify site Portfolio images, run:
`gulp imagemin`
This will run different image minifying techniques on the generated `_site` portfolio images to get them as small as possible.

_**Note:** This task can take a while to complete._