## Browser bug
There is a known bug in both firefox and chrome that prevents large images to be saved to disk.

The bug has been reported [to dezoomify itself](https://github.com/lovasoa/dezoomify/issues/24), and [to firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=1200524). If you are affected by the bug, you can comment on the firefox bug.

Dezoomify implements two solutions to work around this bug:
 * Use the [dezoomify node application](#node-application) : this solution requires you to download tools, but works even with very large images (your computer still has to have enough RAM to store all the pixels of the full image, though).
 * Make dezoomify [require tiles through a proxy](#tiles-proxy): it works right from the usual dezoomify website, but makes the image load slower, increases the load on our server, and may still fail on very large images.

You can also choose to use something other than dezoomify. For example, there is a [shell script](#shell-script) that can download tiles and assemble them.
 
## Shell script
There is a basic [shell script](https://en.wikipedia.org/wiki/Shell_script) that may work if your image tiles URL are simple.
Using it on MacOS and Linux is easy, on windows you will have to install cygwin and its dependencies first.

Detailed instruction on how to use it are available on its project page: 
https://github.com/lovasoa/dezoom.sh

## Node application
Since the image can't be downloaded using a browser (because of the aforementioned bug), [I](https://github.com/lovasoa) created a node application that can locally download the image and save it.

### How to use
If you want to use the node application yourself, it's located in the `node-app` directory of this repository.
Install [node](http://nodejs.org/) (v5 or more).

### Install (Ubuntu)

On an ubuntu installation, you should be able to just copy and paste this to a terminal:

```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install nodejs libcairo2-dev libjpeg8-dev libpango1.0-dev libgif-dev build-essential g++
git clone https://github.com/lovasoa/dezoomify.git
cd dezoomify/node-app
npm install
node dezoomify-node.js "http://www.hyper-photo.com/hyperpano/babel17/" "babel17.jpg"
```

This performs all the steps described in the *Installation details* part of this page, and download the zoomable image from `http://www.hyper-photo.com/hyperpano/babel17/`. Of course, you will want to change this URL at the end of the script above.

### Install (Mac OS X)

The following method has been tested on OS X El Captian Version 10.11.5.

1. Install Homebrew if you haven't already. To do so, paste the following into Terminal: 
   
   `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
`

2. Install NodeJS:

   `brew install node`

3. Next you have to install node-canvas, but you can only do this if you have Cairo and Pango installed. You can read about that [here](https://github.com/Automattic/node-canvas) if you want, or just follow the instructions below.

4. To install Cairo and Pango:

   `brew install pkg-config cairo pango libpng jpeg giflib
`

5. Now you can install node-canvas:

   `npm install canvas
`

6. Download the script for Dezoomify from github by pasting the following into Terminal:

   `git clone https://github.com/lovasoa/dezoomify.git
`

7. Now change the Terminal directory to the application repository:

   `cd dezoomify/node-app
`

8. Install dependencies:

   `npm install
`

9. Test to see if it worked by using the following in terminal:

   `node dezoomify-node.js "http://www.hyper-photo.com/hyperpano/babel17/" "babel17.jpg"
`

**NOTE**: Remember that in order to run the line above, you must change the directory to `dezoomify/node-app`. That means that if you close out of Terminal, open it back up again, and run this line without changing the directory, it will not work. You must first change the directory to `dezoomify/node-app` before running the line above.

10. Now that the image has been downloaded, locate the `node-app` folder to find the .jpg (you should be able to find it in `Users/yourUserName/dezoomify/node-app`).

### Installation details

#### Dependencies
 * [NodeJS](https://nodejs.org/en/), version 5 or more. ([Installation instructions](https://nodejs.org/en/download/))
 * [node-canvas](https://github.com/Automattic/node-canvas)

#### Download the script
Clone it using git from `https://github.com/lovasoa/dezoomify.git`

#### go to the application repository
Change your current directory `dezoomify/node-app`

#### install dependencies
```
npm install
```
### Installation video tutorial for Ubuntu
[![asciicast](https://asciinema.org/a/0oeuqxp8d9sfqpkq3v2qswfmh.png)](https://asciinema.org/a/0oeuqxp8d9sfqpkq3v2qswfmh)

#### Usage
The script to use is `dezoomify-node.js`.

It takes two arguments
 * `[URL]` the url of the page containing the image you want to dezoomify
 * `[filename]` where you want to save the generated JPEG file.

##### Example
```sh
node dezoomify-node.js "http://www.hyper-photo.com/hyperpano/babel17/" "babel17.jpg"
```

## Tiles proxy
Just open your browser console before starting the dezoomification, and type: 
```js
ZoomManager.proxy_tiles = "proxy.php";
```

The tiles will load slower, but at the and, you will be offered a *Save image* button, that allows you to save the image to your computer.

### Explanations
Browsers [forbid](https://developer.mozilla.org/en-US/docs/Web/HTML/CORS_enabled_image) scripts from accessing images if the server from which they come doesn't explicitly allows it. This means that by default, dezoomify can't access images, and can't offer a *Save image* button.

The line above makes dezoomify download tiles through a proxy (`proxy.php`) that explicitly allows the script to access the images.

This is slower, because images are not downloaded directly. If you want it to be faster, you can use your own proxy. There is a fast proxy available in this repository, in [`node-app/proxy.js`](https://github.com/lovasoa/dezoomify/blob/master/node-app/proxy.js). You can lauch it with node, and then use `http://127.0.0.1:8181/` instead of `proxy.php`.