# What You Need
Besides git, you'll need:

1. [The node.js JavaScript runtime](http://nodejs.org).
2. [The CoffeeScript compiler](http://coffeescript.org) which also includes the `cake` utility.
3. [The Compass CSS framework](http://compass-style.org) (optional).
4. [The Docco documentation generator](http://jashkenas.github.com/docco/) (optional).

Note that without Compass, you won't be able to compile SASS files to CSS, so some build tasks (i.e. `cake app` and `cake sass`) will fail. Without Docco, you won't be able to generate HTML docs, so `cake docs` will fail.

## CoffeeScript
### Mac OS X/Linux
The easiest way to get CoffeeScript is via [npm - the Node Package Manager](http://npmjs.org). Follow the installation instructions to install npm, and then go to [CoffeeScript's site](http://coffeescript.org), and follow their installation instructions.

### Windows
Well, not I don't know exactly, but [this StackOverflow answer](http://stackoverflow.com/questions/2879401/how-can-i-compile-coffeescript-from-net/3036538#3036538) seems a good place to start.

## Compass (optional)
For Compass, you'll need [Ruby](http://www.ruby-lang.org/en/) and [RubyGems](http://rubygems.org/) installed.

### Mac OS X/Linux
On Mac OS X, both Ruby and RubyGems is preinstalled, so just follow [the installation instructions on Compass' site](http://compass-style.org/install/)

### Windows
No idea. Have fun!

------------

# Installing Everything on Mac OS X
**NOTE** I'm writing this in the past, so check the sites for updates. This is just here for reference. `$ ...` means that it's a Terminal command, i.e. type everything after the `$` into the Terminal and hit the return key.

1. Install Node.js using the installer from [nodejs.org](http://nodejs.org)
2. Install [npm](http://npmjs.org): `$ curl http://npmjs.org/install.sh | sh` and hitting the return key
3. Install [CoffeeScript](http://coffeescript.org): `$ npm install --global coffee-script`
4. Install [Compass](http://compass-style.org): `$ gem update --system && gem install compass`
5. Install [Docco](http://jashkenas.github.com/docco/): `$ sudo npm install docco` (requires your password)