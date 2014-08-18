# Basic concept

Every http request been received by running instance of the stem skeleton cell is passed through chain of 'middleware' handlers eventually ending with http response. Such actions of receiving http requests, reacting upon their information and sending http responses can be mapped as http api. 

The 'middleware' handlers are simple functions who's purpose is to read, write and transform request & response objects. Such example 'middleware' handlers are implementations of session store, cookie parsing, http request body parsing & etc.

# Simple example

1. create `/context/routes/index.js` with the following contents:

        module.exports = function(plasma, dna, helpers) {
          return {
            "GET *": function(req, res, next) {
               console.info("got incoming http request", req)
               next()
            }
          }
        }

2. create `/context/routes/users/login.js` with the following contents:


        module.exports = function(plasma, dna, helpers) {
          return {
            "POST": function(req, res, next) {
               console.info("user is about to login", req)
               req.session.userLogged = true
               res.response = "Ok, you're logged in"
               next()
            }
          }
        }

3. create `/context/routes/users/profile.js` with the following contents:


        module.exports = function(plasma, dna, helpers) {
          return {
            "GET /:id": function(req, res, next) {
               console.info("getting user profile", req.params.id)
               if(req.session.userLogged)
                 res.response = {profile: "full"}
               else
                 res.response = {profile: "public"}
               next()
            }
          }
        }

4. start stem cell and execute the following requests by observing their responses

        $ ... GET http://localhost:1337/users/1/profile
        $ ... POST http://localhost:1337/users/login
        $ ... GET http://localhost:1337/users/1/profile

# Implementation notes

* under the hood the implementation is based on expressjs framework
* [organic-express-server](https://github.com/outbounder/organic-express-server) is the expressjs app bootstrap entry point
* follow up organelles created to react on organic-express-server chemicals implement basic http request - response chain of middlewares:
  * [organic-express-mongo-sessions](https://github.com/outbounder/organic-express-mongo-sessions) - used to maintain in between http request - response sessions
  * [organic-express-routes](https://github.com/outbounder/organic-express-routes) - used to automatically load and mount 'middleware' handlers based on the filesystem structure while grouping and maping them upon incoming http requests' urls. 
* current implementation uses [organic-express-response](https://github.com/outbounder/organic-express-response) to format and send responses based on available data in http `response` object.