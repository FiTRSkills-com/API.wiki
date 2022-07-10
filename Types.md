Most of the types present in the `src/types` folder are just there to help the TypeScript compiler understand the data it handles if we need to reference pieces of it. However, the `@types` folder in the project root is a little different. In this folder, at the time of writing this there is currently an `index.d.ts` file that is being used to extend Express's Request type:

```typescript
interface User {
  _id: string;
  userID: string;
  accessToken: string;
  skills: string[];
  __v: number;
}

declare namespace Express {
  export interface Request {
    user: User;
    userID: string;
  }
}
```

First, we declare a user interface which should represent the User we get back from mongo anytime we make a query for one. We then declare the Express namespace so taht we can tap into the Request type and add two new fields: `user` and `userID`. The user field is a representation of the user interface above and the userID simply the userID in case we want easy access to it.