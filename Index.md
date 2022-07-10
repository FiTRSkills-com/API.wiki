# Index Page

The current `index.ts` page is setup for running on a secure sever with HTTPS functionality. Let's break down the code so every piece is understood and so we can make modifications to run the project locally if we'd like:

```typescript
import { createServer } from "https";
import { readFileSync } from "fs";
import log from "./utils/log";
import makeServer from "./utils/server";
import { ProductionDatabase } from "./utils/database";

const port = process.env.PORT || 3005;
const app = makeServer();

const server = createServer(
  {
    key: readFileSync("/etc/letsencrypt/live/fitrskills.wolfyy.me/privkey.pem"),
    cert: readFileSync(
      "/etc/letsencrypt/live/fitrskills.wolfyy.me/fullchain.pem"
    ),
  },
  app
);

server.listen(port, async () => {
  log.info(`Server listening on port ${port}`);

  await ProductionDatabase.connect();
});
```

## Modifying to run locally

At the time of writing this, we are importing `createServer` and `readFileSync` from the https and fs packages built into node so that we can create a secure server using HTTPS. For setting up a local server we could simply modify our code to look like this:

```typescript
import { createServer } from "http";
import log from "./utils/log";
import makeServer from "./utils/server";
import { ProductionDatabase } from "./utils/database";

const port = process.env.PORT || 3005;
const app = makeServer();

const server = createServer(app);

server.listen(port, async () => {
  log.info(`Server listening on port ${port}`);

  await ProductionDatabase.connect();
});
```

## Understanding the code

Going through the list of the rest of the imports we have `log`, `makeServer`, and `ProductionDatabase` from our [utils folder](https://github.com/FiTRSkills-com/API/wiki/Utils).

1. `log`: The log import is a very simple logger created using pino to make our logging a little fancier by allowing us to use different log types (such as info, warning, error, etc.) if we want.
2. `makeServer`: The makeServer import is a function that creates our express server and sets up all our routes, middleware, etc. and was separated to make it easier for isolating it during testing.
3. `ProductionDatabase`: The ProductionDatabase import is a namespace from our database util that gives us access to the exposed `connect` function specifically for connecting to a production database. Again, this was separated for testing purposes as there is also another namespace specifically for testing that exposes testing related database functions.

Looking past the imports, the next few lines of code are related to our `port` and our `app`. The port constant can be set within our environment variables, otherwise it defaults to port 3005. The app constant is going to be the instance of our app created using the `makeServer` function mentioned above.

Next, in our production version code the next block is related to creating the HTTPS server by passing in our key and cert as our ServerOptions and then passing in our app as our RequestListener.

Below that is just a simple function for telling our server that we want it to start listening on our given port (our port constant) and we've added an asynchronous function that logs a message and then calls the connect function from our ProductionDatabase namespace.