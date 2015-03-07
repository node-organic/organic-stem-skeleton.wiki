# organic-stem-skeleton introduction



## what

Organic-stem-skeleton is just a source code repo hosted @github.
It contains predefined set of dependent packages, configurations &
sample implementation suitable for fullstack web development.

Combined all together its a ready for deployment web based system.

### based on node-organic concept

[node-organic](http://node-organic.com) concept used to wire all the different 
dependencies into suitable for development, extending and maintenance framework
and application.

### framework at your disposal

organic-stem-skeleton based on node-organic represents a foundation for building
web systems along with their own domain specific framework. 

The framework's heart is node-organic's dna which comes as opinionated,
convention over configuration predefined set. Furthermore the dna can be 
modified thus altering the whole web system's behavior & abilities such as 
replacing Express Http Server, adding websockets, transforming the web system to 
a desktop one via node-webkit & etc.

## why

organic-stem-skeleton is build following the proof-of-concept of node-organic's 
idea for rapid agile and organic development of software. Its own purpose is to
validate the idea and its results within the field of web based systems.

### fullstack web development

With organic-stem-skeleton's predefined implementation one can bootstrap a 
fullstack web development covering both backend and frontend within a single 
code base.

Furthermore based on node-organic those two distinct parts (the backend and 
frontend) can be colocated in the same code base and live separately once 
deployed. 
Splitting and distributing the web based system as it grows happens organically 
using as main knowledge the concept of organic-dna.

## how

Without knowing and understanding node-organic's concept it would be hard for 
one to completely follow the fundamentals of organic-stem-skeleton. However 
it takes usually 1 hour to grasp the idea once it has been verbosely explained.

### checkout

Follow the instructions at [organic-stem-skeleton's usage section](https://github.com/outbounder/organic-stem-skeleton#usage)

### modify

Modify the source code at your own preferences:

* add stack upgrades following [these instructions](https://github.com/outbounder/organic-stem-skeleton#optional-perks)
* edit `/dna/**/*.json` files 
* edit `/context/**/*.*` files

### develop

The organic-stem-skeleton system is designed so that once started it switches
by default into `development` mode. 

So developing starts always with starting the main entry point:

    $ node index.js

#### main entry point

The main entry point represents a Class with the following api:

* `Cell: function(){}` - constructor
* `cell.start(function(err){})` - loads local dna and starts the system
* `cell.build(dna, function(err){})` - constructs the system 
  using provided dna
* `cell.stop(function(err){})` - stops the system
  
In case the main entry points is **not required** it starts the system otherwise
it returns the `Cell` class.

#### cell lifecycle

The lifecycle of a Cell consists of the following phases:

* [load dna if not provided](https://github.com/outbounder/organic-stem-skeleton/blob/master/index.js#L69-L76)
* [transform dna accordingly to current environment variable CELL_MODE](https://github.com/outbounder/organic-stem-skeleton/blob/master/index.js#L27-L33)
* [construct Nucleus responsible for building system's organelles](https://github.com/outbounder/organic-stem-skeleton/blob/master/index.js#L35-L41)
* [build all system's organelles starting from those within `dna.processes.index.plasma` and then in `*.membrane`](https://github.com/outbounder/organic-stem-skeleton/blob/master/index.js#L44-L49)

#### dna

The DNA of organic-stem-skeleton is organized as structure as follows:

* all folders starging with `_`(underscore) represent DNA portions needed to 
  override root DNA and thus to switch the Cell in different mode.
* `dna/processes/index.json` file contains `plasma` and `membrane` branches holding
  respective organelles to be build.
* `dna/angel` folder contains dna used for [organic-angel command line tool](https://github.com/outbounder/organic-angel) and provides configuration 
  support for frontend asset build pipeline

#### context

The `context` folder contains all code related to the 'meat' or the business 
logic and its implementation per system. organic-stem-skeleton provides sample 
implementation but it is highly adviced to tweak it accordingly to the specific
requirements of the system to be build.

##### client

The `client` folder contains all source code needed for building frontend assets.
In this folder usually one can store frontend/client-side javascript, html, css.

##### pages

The `pages` folder contains templates to be used for rendering different 
sections/pages. Serving transformed html via templates from server side to web 
browsers is optional and can be used in parallel with single page apps as 
bootstrap point(rendering part of the single page app server side).

Pages are [jade](http://jade-lang.com/) templates and are mounted at the 
underlaying [organic-express-server](https://github.com/outbounder/organic-express-server) 
via [organic-static-pages](https://github.com/outbounder/organic-express-staticpages)

##### routes
Essential part of any backend are http routes. They are all loaded and mounted at
underlaying [organic-express-server](https://github.com/outbounder/organic-express-server) 
via [organic-express-routes](https://github.com/outbounder/organic-express-routes)

Routes' implementation can be tweaked via Cell's `dna` where by default are 
included:

* [body Parser](https://github.com/outbounder/organic-stem-skeleton/blob/master/context/initializers/express-app.js#L33-L34)
* [cookie Parser](https://github.com/outbounder/organic-stem-skeleton/blob/master/context/initializers/express-app.js#L36-L37)
* [uploads handling](https://github.com/outbounder/organic-stem-skeleton/blob/master/context/initializers/express-app.js#L23-L29)
* [organic-express-mongo-sessions](https://github.com/outbounder/organic-express-mongo-sessions)
* [organic-express-response](https://github.com/outbounder/organic-express-response)
* [organic-static-pages](https://github.com/outbounder/organic-express-staticpages)

The exact configuration can be completely changed at [dna.processes.index.plasma](https://github.com/outbounder/organic-stem-skeleton/blob/master/dna/processes/index.json#L2-L39)

###### api

`context/routes/api` folder is auto loaded and mounted at `/api`.
`context/routes/api-helpers` folder respectively is auto loaded and provide 
implementation helpers for api routes.

###### site

`context/routes/site` folder is auto laoded and mounted at `/`. Respectively 
there is optional `context/routes/site-helpers` folder which can be used to provide
implementation helpers for site routes.

#### frontend asset build pipeline

Organic-stem-skeleton has a simple implementation using a mixture of 
`organic-angel`, `node-organic` based organelles and `browserify` + `less` to 
provide support for building frontend assets in development and in production 
modes. 

##### in development

Uses organelles [organic-globdir](https://github.com/outbounder/organic-globdir)
and [organic-spawnfilecmd](https://github.com/outbounder/organic-spawnfilecmd) 
defined at [angels' root DNA](https://github.com/outbounder/organic-stem-skeleton/tree/master/dna/angel/build)

and [angel's _development DNA](https://github.com/outbounder/organic-stem-skeleton/tree/master/dna/_development/angel/build)

As end result once build per every `/context/client/**/*.bundle.js` a generated 
file will be placed at `/build/js/**/*.bundle.js` using spawned [browserify watcher](https://github.com/substack/watchify)

Respectively `*.bundle.css` files are all generated via spawned [watchy](https://github.com/caseywebdev/watchy) using [lessc](https://github.com/less/less.js) 
at `/build/css/**/*.bundle.css`

All `watchers` spawned from [DNA](https://github.com/outbounder/organic-stem-skeleton/blob/master/dna/_development/processes/index.json#L18-L19) will continue to generate assets in development mode until the Cell 
gets terminated, thus resulting in ease with the development of frontend single 
page apps.

##### in production

The same organelles `organic-globdir` and `organic-spawnfilecmd` used via 
`organic-angel`'s [angelabilities-reactions](https://github.com/outbounder/angelscripts-reactions)
result in support of command line building of frontend assets without the need
to start the whole system.

Thus running

```
$ node ./node_modules/.bin/angel build
```

Will result in building the assets with their default DNA which is set to:

* uglify javascript bundles
* compress css bundles

Optionally by providing additional DNA one can tweak the asset pipeline to support
different bundle strategies or even to use [Grunt](http://gruntjs.com/), 
[Gulp](http://gulpjs.com/) or any other tools chain.

#### modes

An important feature for web base systems is to be able to run them in different
modes - end-to-end. All this is supported via [organic-dna-fold](https://github.com/outbounder/organic-dna-fold) or [organic-dna-cellmodes](https://github.com/outbounder/organic-dna-cellmodes)

In general switching a Cell into a different mode than the default one 
`development` is supported via `CELL_MODE` env variable:

```
$ CELL_MODE=_staging node index.js
$ CELL_MODE=_staging node ./node_modules/.bin/angel build
```

### deploy

Deployment of organic-stem-skeleton based system is supported via 
`organic-angel`'s [angelscripts-cellcmds](https://github.com/outbounder/angelscripts-cellcmds)
and sample DNA structure is provided for [/dna/_staging/cell.json](https://github.com/outbounder/organic-stem-skeleton/blob/master/dna/_staging/cell.json) mode.

Using those two it is possible to deploy a simplified web based system on remote
location via ssh by executing the following commands:

```
$ node ./node_modules/.bin/angel install ./dna/_staging/cell.json
$ node ./node_modules/.bin/angel start ./dna/_staging/cell.json
```

**Note** that the sample `cell.json` DNA is for _staging use cases. In case 
production deploy is required it is highly recommended that better utilities are 
used to keep the master nodejs process alive like [forever](https://github.com/foreverjs/forever) 
or [pm2](https://github.com/Unitech/pm2). 

Staging mode uses [angelscripts-nodeapps](https://github.com/outbounder/angelscripts-nodeapps) to 
deamonize nodejs processes but it doesn't keeps it alive on crashes nor it guarantees 
that the process has started successfully.

## final thoughts

All on all organic-stem-skeleton is version 0.0.0 and still has a long way to go
forward, but its has been used as a intial seed of many web based systems sucessfully
and with common efforts, collaboration and good ideas can be moved even beyond
our current understanding of how software is developed, build and deployed.