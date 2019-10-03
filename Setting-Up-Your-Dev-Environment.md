# 1. Overview
### The goal of this page is to get a local copy of the api and database set up on your computer.
The 'remote' api is hosted on Heroku, and is the published version of the Github repo @ eyecuelab/walkertrekker-api and it's corresponsing PostgreSQL database. The 'local' api will be one that you set up and run off your computer, composed of a local copy of the 'walkertrekker-api' repo and a local copy of the PostgreSQL database.

# 2. Get access to EyeCue Lab tools

### Ask EyeCue Lab for:
* access to the Heroku Hosting (you create an account and they add you as a user)
* access to the Postman Group for querrying the API (you create an account and they add you as a user)
* access to the Github repos @ eyecuelab/walkertreker and @ eyecuelab/walkertrekker-api (you create an account and they add you as a user)
* the ENV files: this will be a folder containing the environment files for walkertreker and walkertrekker-api, sent to your email. Walkertreker will have .env, app.json, android keystore, google-service.json files. Walkertrekker-api will only have a .env file.

**Go to the [walkertrekker wiki](https://github.com/eyecuelab/walkertreker/wiki) to learn how to set up your dev environment for the front-end**

# 3. Download Node.Js and Heroku CLI
Follow along the instructions:
* [Node.JS](https://nodejs.org/en/)
* [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

# 4. Setting up PostgreSQL
There are a few ways to install PostgreSQL and a few different admin tools. Below are the methods we used:
* Install PostgreSQL via [Postgres.app](https://postgresapp.com/)
* Install [pgAdmin4](https://www.pgadmin.org/download/)

## Postgres.app
This installs postgreSQL onto your computer, a GUI to view your databases, as well as the `psql` CLI to manage your databases. Follow the installation instructions on [Postgres.app](https://postgresapp.com/) and see the information below.

**Views of the GUI**


**Views of the PSQL CLI**

* 1st Picture: 
* 2nd Picture:
* 3rd Picture:
* 

psql commands
http://www.postgresqltutorial.com/psql-commands/

