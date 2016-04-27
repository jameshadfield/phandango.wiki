## Installing

* [Prerequisite] You must have Node and Node Package Manager (npm) which will then install the required javascript libraries. On OS X [I find nvm](http://stackoverflow.com/a/28025834) to be the best way.
* Clone or fork this github repo: `git clone git@github.com:jameshadfield/phandango.git`
* Run `npm install` inside the phandango directory
* [optional] Run the tests with `npm run test`
* `npm run start` bundles the javascript and serves it to `localhost:8080` with dev-tools enabled and will automagically update the bundle when you edit a file.
* `npm run build` produces a production-ready bundle available at index.html

## Contributions
* Please branch from master and submit a pull request

## Build checklist
* Modify version in `package.json` & `js/version.js`
* Build