A bug in both Firefox and Chrome prevents large images from being saved to disk. The bug has been reported [to dezoomify itself](https://github.com/lovasoa/dezoomify/issues/24), and [to Firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=1200524). Disabling hardware acceleration (Options | general | uncheck "Use hardware acceleration when available") in Firefox does seem to mitigate this bug somewhat, although there is still a delay between choosing to save the image and the download dialog. Hardware acceleration should also be enabled again for everyday use of the browser.

Dezoomify also implements two solutions to work around this bug:

 * Use the [dezoomify node application](https://github.com/lovasoa/dezoomify/wiki/Node-app-for-shell-and-batch-usage): this solution requires you to download tools, but works even with very large images (your computer still has to have enough RAM to store all the pixels of the full image, though).
 * Make dezoomify [require tiles through a proxy](#tiles-proxy): it works right from the usual dezoomify website, but makes the image load slower, increases the load on our server, and may still fail on very large images.

You can also choose to use something other than dezoomify. For example, there is a [shell script](#shell-script) that can download tiles and assemble them.

# Limiting the size of the image
You can have dezoomify generate a smaller image, in order to work around your browser's memory limitations.
Before creating the canvas, dezoomify checks whether its area (width x height in pixels) is larger than `UI.MAX_CANVAS_AREA`. If so, it scales the image down. The default value for the maximum area is 268,435,456 which should work in most browsers. If your browsers requires scaling down images even further, you can set the value in [your browser console](https://kb.mailster.co/how-can-i-open-the-browsers-console/) with, for instance:

```js
UI.MAX_CANVAS_AREA = 16777216
```

# Using Dezoomify in the shell

There are two options for using Dezoomify through a terminal:

- A [Node.js app](https://github.com/lovasoa/dezoomify/wiki/Node-app-for-shell-and-batch-usage).
- A [Shell script](https://github.com/lovasoa/dezoom.sh).
- A [native application](https://github.com/lovasoa/dezoomify-rs)

# Tiles proxy

Just [open your browser console](https://kb.mailster.co/how-can-i-open-the-browsers-console/) before starting the dezoomification, and type:

```js
ZoomManager.proxy_tiles = "proxy.php";
```

The tiles will load slower, but at the and, you will be offered a *Save image* button, that allows you to save the image to your computer.

Browsers [forbid](https://developer.mozilla.org/en-US/docs/Web/HTML/CORS_enabled_image) scripts from accessing images if the server from which they come doesn't explicitly allows it. This means that by default, dezoomify can't access images, and can't offer a *Save image* button.

The line above makes dezoomify download tiles through a proxy (`proxy.php`) that explicitly allows the script to access the images.

This is slower, because images are not downloaded directly. If you want it to be faster, you can use your own proxy. There is a fast proxy available in this repository, in [`node-app/proxy.js`](https://github.com/lovasoa/dezoomify/blob/master/node-app/proxy.js). You can lauch it with node, and then use `http://127.0.0.1:8181/` instead of `proxy.php`.
