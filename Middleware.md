# Middleware

We currently have 2 of our own middleware functions. One for handling authorization and one for logging requests so its easy to navigate our server logs.

## Authorization Middleware

The authorization middleware function serves as a way for us to verify if a user should be allowed to access protected routes (most of the routes are protected right now). It utlizes jsonwebtoken or jwt to allow us to verify that a user's access token is valid. It will first check to confirm that the user has the correct headers that include their access token in the format of `Bearer <accessToken>`. If this passes, the next step is confirming that the token is assigned to a user in the database. For simplicity lets assume our user has passed in a valid token that matches up with their access token assigned currently in the database. We then use jwt to verify that the token deserializes to match the user associated to the token in the database. If all is good here we can conclude that our user is authorized and we modify a few pieces of the request to add the user and the userID to the request before continuing to whatever route they were trying to access. To understand this last part see the [Types](https://github.com/FiTRSkills-com/API/wiki/Types#express) page.

## Logging Middleware

The logging middleware is a very simple function that will just output the request method and the request url so that we can easily navigate server logs if there is an issue and see where it occured. The log is formatted as such (using our custom logger [Utils](https://github.com/FiTRSkills-com/API/wiki/Utils#log-file)):

```
[07:05:28] INFO: [GET] /api/v1    // [Timestamp] LOG LEVEL: [METHOD] Route
```