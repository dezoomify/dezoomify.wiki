## Browser bug
There is a known bug in both firefox and chrome that prevents large images to be saved to disk.

The bug has been reported [to dezoomify itself](https://github.com/lovasoa/dezoomify/issues/24), and [to firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=1200524). If you are affected by the bug, you can comment on the firefox bug.

## Node application
Since the image can't be downloaded using a browser (it's too big), I created a node application that can locally download the image and save it. Here is [your image](https://www.dropbox.com/s/0277bt6uy33v495/babel17.jpg?dl=0)

### How to use
If you want to use the node application yourself, it's located in the `node-app` directory of this repository.
Install [node](http://nodejs.org/) (v5 or more).
#### Install
```sh
# download dezoomify:
$ git clone https://github.com/lovasoa/dezoomify.git
# go to the application repository :
$ cd dezoomify/node-app
# install dependencies :
npm install
```
#### Usage
The script to use is `dezoomify-node.js`.

It takes two arguments
 * `[URL]` the url of the page containing the image you want to dezoomify
 * `[filename]` where you want to save the generated JPEG file.

##### Example
```sh
node dezoomify-node.js "http://www.hyper-photo.com/hyperpano/babel17/" "babel17.jpg"
```