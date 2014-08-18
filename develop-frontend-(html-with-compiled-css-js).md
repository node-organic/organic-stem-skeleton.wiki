# Implementation notes

* `/public` folder is automatically mounted at `/` root location, eg http://localhost:1337/ points to `/public` folder and any file placed there will be send as static asset.
* `/build` folder is also mounted at `/` root location. 
* All files found in `/context/client/` ending with `.bundle.js` will be [browserified](https://github.com/substack/node-browserify) and saved as static assets in `/build/js` folder with the same filename
* All files found in `/context/styles/` ending with `.bundle.css` will be preprocessed by [less](https://github.com/less/less.js) and saved as static assets in `/build/css` folder with the same filename
* running `node ./node_modules/.bin/angel build` will build all javascript and css bundles in production mode (minified and obfuscated)

# Simple example

1. create `/public/index.html`

        <!doctype html>
        <html>
            <head>
                <link rel="stylesheet", href="/public/css/index.bundle.css">
            </head>
            <body>
                <p>a paragraph</p>
                <script src="/public/js/index.bundle.js"></script>
            </body>
        </html>

2. create `/context/client/index.bundle.js`

        console.log("I'm a browserified bundle")

3. create `/context/styles/index.bundle.css`

        p {
            color: red;
        }

4. start stem cell in development and open `http://localhost:1337/index.html`, notice the javascript console and loaded styles