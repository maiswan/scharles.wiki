*Wallpaper* fetches wallpapers from the server and displays them with a fade transition.

### Example
```
-1 wallpaper enable
-1 wallpaper disable
```

### Module Definition
[General Module Features](https://github.com/maiswan/scharles/wiki/Modules#general-module-features) apply.

The `set` command accepts the following settings:
| Setting | Description |
|---------|-------------|
| source | The image to display |
| periodMs | The duration before the next image is displayed in milliseconds |
| transitionMs | The duration of the fade transition in milliseconds |