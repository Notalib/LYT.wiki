# What You Need
Besides git, you'll need:

1. [The node.js JavaScript runtime](http://nodejs.org).
2. [The CoffeeScript compiler](http://coffeescript.org) which also includes the `cake` utility.
3. [The Compass CSS framework](http://compass-style.org) (optional).
4. [The Docco documentation generator](http://jashkenas.github.com/docco/) (optional).
5. [The Vows BDD framework](http://vowsjs.org/) (optional).

Note that without Compass, you won't be able to compile SASS files to CSS, so some build tasks (i.e. `cake app` and `cake sass`) will fail. Without Docco, you won't be able to generate HTML docs, so `cake docs` will fail. Without vows you won't be able to run the specs.

## CoffeeScript & Docco
### Mac OS X
If you use the pre-made Node.js installer, it should also install [npm](http://npmjs.org) - the node.js package manager. You can then use npm to install CoffeeScript, Docco and vows. Check their sites for installation instructions.

### Windows
Well, not I don't know exactly, but [this StackOverflow answer](http://stackoverflow.com/questions/2879401/how-can-i-compile-coffeescript-from-net/3036538#3036538) seems a good place to start. Don't know about Docco, though.
Check also [Building CoffeeScript with Sublime on Windows](http://kevinpelgrims.wordpress.com/)

## Compass (optional)
For Compass, you'll need [Ruby](http://www.ruby-lang.org/en/) and [RubyGems](http://rubygems.org/) installed.

### Mac OS X
On Mac OS X, both Ruby and RubyGems is preinstalled, so just follow [the installation instructions on Compass' site](http://compass-style.org/install/)

### Windows
No idea. Have fun!

------------

# Installing Everything on Mac OS X
**NOTE** I'm writing this in the past, so check the sites for updates. This is just here for reference.

`$ ...` means that it's a Terminal command, i.e. type everything after the `$` into the Terminal and hit the return key.

1. Install Node.js using the installer from [nodejs.org](http://nodejs.org) which should also install npm
2. Install [CoffeeScript](http://coffeescript.org): `$ npm install --global coffee-script`
3. Install [Compass](http://compass-style.org): `$ gem update --system && gem install compass`
4. Install [Docco](http://jashkenas.github.com/docco/): `$ sudo npm install docco` (requires your password)
5. Install [vows](http://vowsjs.org/): `$ npm install -g vows`

# Installing Everything on debian

1. Get `nvm` and use it to [download, compile and install Node.js](https://github.com/creationix/nvm).

2. Install `npm`:

  `$ curl http://npmjs.org/install.sh | sh`

3. Install coffeescript using npm:

  `$ npm install -g coffee-script`

4. Install `docco`:

  `$ apt-get install python-pygments`

  `$ npm install -g docco`

5. Install `vows`:

  `$ npm install -g vows`

6. Install `compass` using rubygems (`gem install compass`).
