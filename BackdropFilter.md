*BackdropFilter* applies filters to the slideshow.

> [!NOTE]
> This module should be placed after the [[Wallpaper]] module. Otherwise, the filter will be filtering nothing.

### Example
```js
-1 backdropFilter set blur 32px     // -1 means apply to all clients
0 backdropFilter set contrast 1.25
0 backdropFilter get contrast       // 1.25
```

### Module Definition
[General Module Features](https://github.com/maiswan/scharles/wiki/Modules#general-module-features) apply.

The `set` command accepts the following filters
* blur
* brightness
* contrast
* grayscale
* invert
* opacity
* sepia
* saturate
* hue-rotate
* url

For more information on the filters, check [MDN docs](https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter).