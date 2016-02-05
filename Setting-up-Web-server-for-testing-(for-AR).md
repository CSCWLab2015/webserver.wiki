Since most of you use windows, this tutorial will be covering on how to set up the webserver and also some changes needed to make sure your test is as painless as possible.

1. Make sure you have `node` and `npm` installed.

In order to have it running, you just need to [follow this tutorial](http://blog.teamtreehouse.com/install-node-js-npm-windows), and please try to test from your command line if you can run `node -v` and `npm -v` to avoid issues.

2. Download [ar.zip](https://github.com/CSCWLab2015/webserver/blob/master/backend/ar.zip) file.

Download the file and extract it on any directory.

3. Run the server by running `node endpoint.js`.

In json directory and status.json, you will find the file for each state and you can configure each status from there, and make sure to change the modulo accordingly, since the module is the length of the array.