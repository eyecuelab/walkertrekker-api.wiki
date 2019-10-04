# Before `npm run start`: 

## 1. First Thing's First 
**Pre-requisites:** 
* You need the ENV files for walkertreker and walkertrekker-api. 
* You'll need your [Dev Environment Set Up](https://github.com/eyecuelab/walkertrekker-api/wiki/Setting-Up-Your-Dev-Environment)
 
**After that, go ahead and:**

1. Clone down Walkertreker and Walkertrekker-api. 
2. Make a new branch off of master, npm install. 
3. Drop in the relevant .env files to the respective projects
4. If you don't already have it, install [Node.js](https://nodejs.org/en/)

## 2. Discussion on the Environment Files
These hold sensitive data regarding the various accounts that walkertreker uses to work. That's why you had to ask someone at EyeCue Lab for them, why they are always in every project's .gitignore list, and not available on the remote Github repos. **The important file for connecting to the api is the .env file.**

## 3. Getting Front-End Api Calls to Point to Your Local Api
For **Walkertreker** the .env should have the following fields:
* CLIENT_APP_KEY
* DATABASE_URL
* TWILIO_ACCOUNT_SID
* TWILIO_AUTH_TOKEN
* TWILIO_NUMBER
* CLOUDINARY_URL
* FRONT_END_ENDPOINT

**To connect to the _remote_ or a _local_ api, you will be changing the value of _FRONT_END_ENDPOINT_**

FRONT_END_ENDPOINT is used in `walkertreker/src/sagas.js` and in `walkertreker/src/socket.js`, but it's value is set in the .env file. It is worth noting that those two files are the only ones that communicate with the database (look for the api routes!), and therefore need the endpoint. See the commented out code `src/socket.js` for a list of example end points. Two things to remember:

**1. The _remote_ endpoint is always `"https://walkertrekker.herokuapp.com"`. When you use the remote endpoint, it is connecting to Heroku and you do not need to run your local copy of the api and database.** 

**2. When you set up a connection to your _local_ api, the endpoint will be `"http://<your-ip-address>:5000"`, and you will need to run your local copy of the api and database.**

**For example:**

Stuart has two local endpoints he uses: when he is at EyeCue Lab, he uses `"http://10.1.10.17:5000"`, and when he works from home he uses `"http://192.168.0.46:5000"`. **The port is always 5000.** This is because the server set up in walkertrekker-api, located at `walkertrekker-api/server.js`, listens on port 5000. 

### Set the FRONT_END_ENDPOINT To Point to the Local API Now 

## 4. Getting Your Api to Point to Your Local Copy of the Database:
For **Walkertrekker-api**, the .env should have the following fields:
* CLIENT_APP_KEY 
* NODE_ENV
* DATABASE_URL
* TWILIO_ACCOUNT_SID 
* TWILIO_AUTH_TOKEN
* TWILIO_NUMBER 
* CLOUDINARY_URL 

**To connect to your _local_ database, you will be changing the value of _DATABASE_URL_**

**Take for example:**

`DATABASE_URL = 'postgres://eyecuelab:pass@localhost:5432/walkertrekker'`
* `postgres://` points to the postgres database 
* `eyecuelab:` points to the computer's user/postgres role
* `pass@localhost:5432/` points to the localhost and port
* `/walkertrekker` points to the name of the copy of the database that you've set up on your computer.

**For example, if your...**
* postgres role/computer user is `brooke`
* The name of the database you created is `WalkerTrekerApiLocal`

**Then your DATABSE_URL should look something like this:**

`DATABASE_URL = 'postgres://brooke:pass@localhost:5432/WalkerTrekerApiLocal'`

# `npm run start`

### With all of the above in place, open run the Walkertrekker-api project terminal, and run `npm run start`

### Good Luck!