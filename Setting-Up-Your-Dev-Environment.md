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

### Using Postgres.app:
* Open Postgres from its desktop/application icon
* Or, open Postgres from Menu Bar 

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/postgres%5Cmenubar.png|alt=postgres-menu-bar]]

* View and Select Databases with the GUI
* Double clicking a database opens **Postgres' terminal interface** with that database loaded 

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/postgres%5Capp.png|alt=postgres-gui]]

* **Postgres' terminal interface can also be accessed from the terminal by typing in `psql`** 
* Check out this resource for [common commands](http://www.postgresqltutorial.com/psql-commands/)
* **Orange Box:** `psql` command
* **Yellow Box:** the psql cli automatically loads a database 
* type `psql <name-of-db>` where <name-of-db> is any database in your system
* **Red Box:** running `\l` loads a list of databases on the computer
* **Pink Box:** run `quit` or `\q` to leave the psql cli

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/psql-cli.png|alt=psql-cli]]

### From within the psql cli, run `\du` to show you a list of roles**

* **Learning the available roles is important to configuring servers in pgAdmin4** 
* **Psql "role" is equal to pgAdmin4 "user"** 
* **Blue Box:** Enter into the psql cli
* **Orange box:** run `\du`
* **Green Box:** A list of roles

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/psql-POSTGRES-ROLES.png|alt=psql-roles]]

### Create a New Local PostgreSQL Database Via Terminal

* **Open terminal, and from any directory, outside of the psql cli, you should be able to run `createdb <your-name-here>`, where <your-name-here> is whatever you want to call your postgreSQL database**
* **Green Box:** List of databases before adding a new one
* **Orange Box:** Command to create a new database
* **Pink Box:** List of databases with the new database added to the list.
* **Blue Box:** Command to show a list of database inside the psql cli `\l`

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/psql-createdb.png|alt=psql-createdb]]

## Create a new database now to hold your local copy of the walkertreker database
### E.G.: `createdb walkertrekker`
### YOU WILL NEED THIS LATER DOWN THE ROAD

# 5. Setting Up pgAdmin4
This is a GUI for PostgreSQL. [Install it](https://www.pgadmin.org/), and then look over the information below. This section will cover creating a new server group and creating a new server. 

**_NOTE:_ pgAdmin4 asks for a password every time you open the window, and when you open up servers. Pick easy-to-remember passwords like "root"**

## Creating a New Server Group
* Doing this is mostly for organization
* In the photo below the Server Group is "Servers"
* Follow the pictures to set up a new server group

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/server-group-create-new.png|alt=create-new-server-group]] 

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/server-group-form-new.png|alt=create-new-server-group-form]]

* **Green Arrow**: Points to the new server group

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/server-group-result.png|alt=create-new-server-group-result]]

## Creating a New Server
**This is crucial.** 

**Why?** 

* You need to do this to set up a local copy of the remote database
* You need to do this to set up a connection to the remote database so that you can query, update or delete its contents.**

In the photo below there are two servers:
* "walkertrekker.herokuapp.com" is connected to the remote database hosted on Heroku
* "walkertrekkerLOCAL" is the server that I created via pgAdmin4 following the directions below
* **Follow the pictures below to create a new server**

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/create-server.png|alt=create-new-server]]

**The create-new-server form** has two sections to fill out: **General** and **Connection**
**In the General tab**, fill out the following field: 
* **name**: add whatever name you would like.

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/create-server-form-general.png]]

**In the Connection tab,** fill out the following fields: 
* **Hostname/address:** "localhost"
* **Port**: this is always "5432" this is the same port that Postgres.app creates the databases on
* **Maintenance Database**: You can only put a database that already exists. **Put the name of the database you created earlier via terminal, the one that is going to hold the local copy of the walkertreker database.** 
* **Username**: Here you need to put one of the roles from the psql list of roles that we got earlier by running `psql`, then `\du`. **YOU WILL NEED THIS LATER**
* **Password**: make it easy
* **HIT SAVE!** 

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/create-server-form-connection.png|alt=create-server-form-connection]]

* **After you save your new server,** you should see your sidebar schema populate with it. 
* **Green Box:** the server we created was called "WalkertrekkerLOCALcopy", and it contains most/all of the databases that are listed in Postgres.app. That is because they share the same port: 5432. 
* **Green Arrow:** we can tell that the maintenance database was set to "Postgres", because it is highlighted in yellow. 

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/create-server-result.png|alt=create-server-result]]

### And there you have it:
### You should now have a newly created server that has a maintenance database that points to the database you created via terminal to hold your local copy of the remote walkertrekker database. 

# 6. Copy the Remote Database from Heroku And Upload It to pgAdmin4
### Pre-requisites:
* Download Heroku CLI
* Have a Heroku account
* You are added as a user to the Heroku walkertrekker project

### Copy the database using Heroku cli
* In terminal, navigate to your desktop
* Run `heroku pg:backups:capture -a walkertrekker`
* Run `heroku pg:backups:download -a walkertrekker`
* **This will created a latest.dump file on your desktop**
* Then run `pg_restore --verbose --clean --no-acl --no-owner -h localhost -U myuser -d mydb latest.dump`
* **WHERE:**
* **myuser:** is the postgres role corresponding to the username when you set up your local walkertreker server
* **mydb:** is the name of the database you created in terminal to hold the copy of the walkertreker remote database. This should also correspond to the "maintenance database" you selected when set up your local walkertreker server.
* **Navigate to pgAdmin4, open your local walkertreker server, and select the walkertreker database to see if the migration worked**

* **If the migration worked, your schema should look something like the following picture:**
* **Green Arrow:** Your local server on Port 5432
* **Orange Arrow:** Your local database you created via terminal
* **Purple Arrow:** "Schemas" is what hold the databse tables
* **Yellow Arrow:** "Tables" holds all the tables
* **Blue Arrow:** If you select any of the tables (in this case campaigns is selected), and then select the **small red box**, pgAdmin4 will display the contents of your selected table.

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/pgAdmin-display.png|alt=pgAdminDisplay]]

# 7. Create a Local Server that Connects to the Remote Database
**This is important because it allows you to query, update and delete contents of the remote database hosted on Heroku.**

**We are going to create a new server in pgAdmin4 with information from Heroku** 

## Get Information from Heroku
* Login to your Heroku account and navigation to the walkertreker project
* Your homepage should have the following options:
* **Pink Box:** Navigate to CronRunner
* **Orange Box:** Navigate to Postgres database

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/heroku-homepage.png|alt=heroku-homepage]]

* From the Heroku-Postgres homepage select "settings" highlighted by the **Orange Box**

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/heroku-postgres-homepage.png|alt=heroku-postgres-homepage]]

* **Within the Settings tab**, select the view credentials in the **Red Box**

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/heroku-postgres-credentials.png|alt=heroku-postgres-credentials]]

The credentials will detail the following information
* Host
* Database
* User
* Port
* Passowrd
* URI
* Heroku CLI

## Create new server on pgAdmin4
Keeping the window up with the credentials, navigate back to pgAdmin4 and create a new Server.

Following the pictures below, replace the colored-box/word with the corresponding key from the credentials list. 

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/remote-create-server-general.png|alt=remote-heroku-server-general]]

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/remote-create-server-connection.png|alt=remote-heroku-server-connection]]

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/remote-create-server-advanced.png|alt=remote-heroku-server-advanced]]

### You should now have a pgAdmin4 portal to the remote postgres database on Heroku, as well as a local copy of the remote database. You pgAdmin4 schema should look like this:

* **Red Box:** Your server group
* **Orange Arrow:** Remote server pointing to Heroku
* **Green Arrow:** The remote Postgres database 
* **Blue Arrow:** The server holding your local Postgres databases
* **Pink Arrow:** The database you created to hold the copy of the remote database
[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/pgAdminn-schema.png|alt=pgAdmin4-schema]]

# 8. Using pgAdmin4: Querrying, Updating + Deleting
A few how-tos regarding searching, updating and deleting table entries.

### Search:
* **Green Box:** The lightening symbol bring up the query command page.
* **Big Pink Box:** shows an example of how to query. After you type in your query, you must hit the lightening symbol to execute.

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/pgAdmin-search.png|pgAdmin4-search]]

### Edit & Save
* Double clicking on a field will bring up the edit box.
[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/pgAdmin-edit-doubleclick.png|pgAdmin4-edit]]

* When You are done editing, the field will appear in bold. You need to hit the **Small Blue Box** shown in the picture below to save your changes.
[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/pgAdmin-save.png|pgAdmin4-save]]

### Delete
* The example below show how to delete a player from the database via the **query command page**. 
* **Pink Box:** After you type in your command, you need to hit the lightening button to execute.
* **Orange Box:** Highlights the success output

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/pgAdmin-delete-player.png|alt=delete-player]]

# 9. Next Steps

### Head Over To [Serve It Up](https://github.com/eyecuelab/walkertrekker-api/wiki/Serve-It-Up!) for the final steps to running the api locally