# Utils Folder

The utils folder currently contains 3 files. A file containing the logger, one for the database namepaces, and one for setting up the server.

## Log File

As you can see from the code, this file is very simple and is pretty much a reflection of pino's basic setup file. There are some small modifications to formatting with the inclusion of pino-pretty and dayjs to format our logs to make them a little easier to understand:

```
[06:28:35] INFO: Server listening on port 3005    // [Timestamp] LOG LEVEL: Message
[06:28:36] INFO: MongoDB Connected                // [Timestamp] LOG LEVEL: Message
```

## Database File

This file is a little more complex than the log file as it serves to setup all necessary functions for connecting and using a test server as well as connecting to a production server.

### TestDatabase

For the TestDatabase namespace we are replicating the functionality of our mongo database by using `mongodb-memory-store` to create a database in memory to be used by tests. There are 3 functions present in the namespace, though only 2 of them are exposed publically outside the scope of this file.

#### Connect Function

The connect function is an asynchronous function that creates an instance of the MongoMemoryServer and uses mongoose to connect to it.

#### Close Function

The close database function is expected to clear out all the collections created during testing before dropping the table and closing the connection. It calls on the last function in the namespace which is not publically exposed.

#### Clear Function

The clear database function is meant to get all collections that were created during testing and iterate through them as it deletes all the entries created.

***

### ProductionDatabase

For the ProductionDatabase namespace we are simply exposing a single function that will connect to our mongo database using the mongo uri stored in the environment variables before logging out either a success message or an error if it fails.

## Server File

The server file is the most complex of the files in the utils folder. It serves to create our entire express app and sets up all routes, middleware, etc. For our core requirements/imports, we start by requiring `dotenv` to expose environment variables to the project. We then import `express` and any related types necessary to keep the TypeScript compiler from yelling at us. Lastly we import `bodyParser` and `cors` for our app to use. After our core requirements/imports we import all our routes and our logging middleware.

### Make Server Function

The `makeServer` function serves to set everything up for us and return our Express app. It starts by creating our express app. Then, it tells our app to use the logging middleware if we're in a production or dev environment. We then tell it to use cors and bodyParser's json function so that we can control access and read in json data. Next, we setup all our routes by associating certain urls to related functions. Lastly, we setup a few simple test routes to verify the server is working properly and then return the app.