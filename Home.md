Welcome to the dezoomify wiki!

Here, you will find various pages documenting advanced usage of dezoomify, and explaining some useful details about tiled zoomable images.
This is a wiki, so do not hesitate to modify the pages if you have useful information to add.

## Most useful pages

 - [Frequently Asked Questions](https://github.com/lovasoa/dezoomify/wiki/Dezoomify-FAQ). This should be the first thing you read when you have a question about dezoomify.
 - [Website-specific information](https://github.com/lovasoa/dezoomify/issues?q=); If you are having issues with a webiste, search its name on this github issue page. Users often share site-specific knowledge there.
 - [How to access protected pages](https://github.com/lovasoa/dezoomify/wiki/How-to-access-protected-pages). If you get an `Unauthorized` error when trying to download your image, read this.
 - [Very large images](https://github.com/lovasoa/dezoomify/wiki/Very-large-images). If your browser hangs while trying to download a large image, then read this.

## Dezoomify companion tools

Dezoomify itself has some limitations. These tools implement features that cannot be realised inside the dezoomify web application :  

 - [Dezoomify-extension](https://lovasoa.github.io/dezoomify-extension/) is a browser addon that finds zoomable images in the pages you browse. It is useful when dezoomify itself does not find the image in the URL you give it. The URL of a zoomable image is not the same as the URL displayed in your browser when you visit an image viewing website. Since the extension can audit all the network accesses made by an image viewing website, it can find images that the dezoomify web application would otherwise not detect.
 
 - [Dezoomify-rs](https://lovasoa.github.io/dezoomify-rs/) is a desktop application for Windows, MacOS and Linux that can download images that are too large for dezoomify to handle, and images on servers that try to block access from dezoomify.