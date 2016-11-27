# Add a new zoomable image format to dezoomify

This page aims to explain how to add support for a new website to dezoomify.
This is a wiki, don't hesitate to improve it or to report problems as github issues.

Adding support for a new website may be very easy, depending on how complex the site is.
You will need to use the developers tools of your browser. In firefox, you can find them under *Tools > Web development*

## Understand how the image format works

In order to work, dezoomify needs to know at least the width and height of the full image, the size of the individual tiles, and the URL pattern of the tiles.

The first step is to collect this information, which is not difficult with the help of a network inspector.

First open your browser's network inspector (in firefox: *Tools > Web development > Network inspector*), and load the page containing the image in your browser.

Then zoom and pan the image inside the page. While you do so, you should see network requests being made. Try to understand how a tile position inside the image maps to its URL.

You should also find a small `json` or `xml` file containing the meta-information. If there is no such file, then the information might be inside the page source (in firefox: `Ctrl-U` to see the source).