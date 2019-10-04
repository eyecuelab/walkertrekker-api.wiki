# Welcome to the walkertrekker-api wiki!

**Last Update: 10/05/2019**

This wiki is intended for EyeCue Lab interns working on the Walkertreker project, an app built in React Native for iOS and Android. **This wiki only covers the broad scope of the project's api and all relevant tools and to-dos to get you developing as fast as possible.** If you do not know a technology used, go find their docs and learn! **Also, please add to this wiki, or udpate it as needed!**

**The hope is that if you follow along with this Wiki, step by step, you'll be pretty well off in terms of understanding this project. Check out the [walkertreker Wiki](https://github.com/eyecuelab/walkertreker/wiki) for everything about the front-end!**

# This Wiki Covers

* [Setting Up Your Dev Environment](https://github.com/eyecuelab/walkertrekker-api/wiki/Setting-Up-Your-Dev-Environment)
* [Setting up A Local PostgreSQL Database](https://github.com/eyecuelab/walkertrekker-api/wiki/Setting-Up-Your-Dev-Environment#4-setting-up-postgresql)
* Making a Local Copy of the Remote Database: [here](https://github.com/eyecuelab/walkertrekker-api/wiki/Setting-Up-Your-Dev-Environment#5-setting-up-pgadmin4) and [here](https://github.com/eyecuelab/walkertrekker-api/wiki/Setting-Up-Your-Dev-Environment#6-copy-the-remote-database-from-heroku-and-upload-it-to-pgadmin4)
* [Setting Up a Local Server Connection to The Remote DB](https://github.com/eyecuelab/walkertrekker-api/wiki/Setting-Up-Your-Dev-Environment#7-create-a-local-server-that-connects-to-the-remote-database)
* [Navigating pgAdmin4: Tips and Tricks](https://github.com/eyecuelab/walkertrekker-api/wiki/Setting-Up-Your-Dev-Environment#8-using-pgadmin4-querrying-updating--deleting)
* [Serving your Local Api](https://github.com/eyecuelab/walkertrekker-api/wiki/Serve-It-Up!)
* [Explaining the Redirect](https://github.com/eyecuelab/walkertrekker-api/wiki/Recover-Account-&-Invite:-Explaining-the-Redirect)
* [Events, Explained: Heroku's CronRunnner](https://github.com/eyecuelab/walkertreker/wiki/Events-Explained:-Heroku's-CronRunner)
* Working with Postman/ApiDoc
* [Publishing to Heroku](https://github.com/eyecuelab/walkertrekker-api/wiki/Deploying-to-Heroku)
* Publishing the Api Doc?

# Overview of the Stack:
The Walkertrekker-api:

* is **hosted on [Heroku](https://www.heroku.com)**, along with the database and CronRunner 
* uses a **[PostgreSQL](https://www.postgresql.org/) database** 
* uses [pgAdmin4](https://www.pgadmin.org/) for managing the database
* uses Heroku's **[CronRunner](https://cronrunner.com)** to manage events
* uses **[socket.io](https://socket.io/)** to provide a bi-directional communication channel between a client and a server.  
* employs [apidoc](https://walkertrekker.herokuapp.com/doc/index.html) (hosted Heroku) and a [Postman Group](https://www.getpostman.com/) (you'll need to ask for access) to test HTML requests to the api
* uses [Node.JS](https://nodejs.org/en/) as the back-end server language
* uses [Sequelize](https://sequelize.org/) for Object Relational Mapping (ORM), the process of mapping between objects and relational database systems
* **And SO MUCH MORE!** Look in the package.json to learn about all the dependencies 


To-Do
- setting up Postgres environment
- connecting Postgres to remote database on Heroku
- using Postgres
- using local api
- getting access to db
- redirect explanation: changing the Expo host address (exp://1000:10), other thoughts
- stack
- publishing to heroku
- publishing to apidoc
- Postman
- CronRunner: events
- forceRandomEvent: why not to use this

to-dos
- migrate inventory from json to fully db?
- publishing to apidoc