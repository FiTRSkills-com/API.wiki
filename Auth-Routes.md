The auth routes are meant for logging a user in and out. Since we're using Auth0 to handle authentication, this is mostly to bridge the user's Auth0 profile to our database so that we can make associations to jobs, skills, etc. We'll break down each route so that all functionality is understood.

## POST /login

```typescript
authRoutes.post("/login", async (req: Request, res: Response): Promise<any> => {
  const { id } = req.body;

  try {
    if (!id) {
      return res.status(400).send("Request not formatted correctly");
    }

    const user = await UserModel.findOne({ userID: id }).exec();

    if (user) {
      if (user.accessToken) {
        return res.status(200).send(user);
      } else {
        updateAccessToken(user, generateAccessToken(user), res);
      }
    } else {
      const newUser = await new UserModel({
        userID: id,
      });

      await newUser.save();
      updateAccessToken(newUser, generateAccessToken(newUser), res);
    }
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/auth/login` and serves to log a user in and update their access token or create their profile in our database before returning the data associated to their access token. It utilizes 2 helper functions to achieve this functionality: [generateAccessToken](https://github.com/FiTRSkills-com/API/wiki/Auth-Routes#generateaccesstoken) and [updateAccessToken](https://github.com/FiTRSkills-com/API/wiki/Auth-Routes#updateaccesstoken). An example response for this route would be:

```json
{
   "_id":"62a42adc5c7c6bef4e7979a4",
   "userID":"625decf49b367400701f6f67",
   "skills":[
      "627092699d087d0e7db4f46a",
      "627092699d087d0e7db4f4bd",
      "627092699d087d0e7db4f436"
   ],
   "__v":0,
   "accessToken":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7Il9pZCI6IjYyYTQyYWRjNWM3YzZiZWY0ZTc5NzlhNCIsInVzZXJJRCI6IjYyNWRlY2Y0OWIzNjc0MDA3MDFmNmY2NyIsInNraWxscyI6WyI2MjcwOTI2OTlkMDg3ZDBlN2RiNGY0NmEiLCI2MjcwOTI2OTlkMDg3ZDBlN2RiNGY0YmQiLCI2MjcwOTI2OTlkMDg3ZDBlN2RiNGY0MzYiXSwiX192IjowLCJhY2Nlc3NUb2tlbiI6IiJ9LCJpYXQiOjE2NTc0NTI2OTN9.9rlKEsOQOdRGnujF9fDed87OY2D_cWjGZUFZhaBASqU"
}
```

## DELETE /logout

```typescript
authRoutes.delete("/logout", (req: Request, res: Response): any => {
  const { id } = req.body;

  if (!id) {
    return res.status(400).send("Request not formatted correctly");
  }

  return UserModel.updateOne(
    { userID: id },
    { $set: { accessToken: "" } },
    (err: CallbackError): any => {
      if (err) {
        return res.status(500).send(err);
      }

      return res.status(200).send("Logged out");
    }
  );
});
```

This route equates to `/api/v1/auth/logout` and serves to log a user out and remove invalidate their access token.

## Helper Functions:

### GenerateAccessToken

```typescript
const generateAccessToken = (user: UserDocument): string => {
  return jwt.sign({ user }, process.env.JWT_SECRET!);
};
```

Simply takes in the UserDocument (see [UserDocument](https://github.com/FiTRSkills-com/API/blob/master/src/Types/UserDocument.ts)) as a parameter and signs it using jsonwebtoken or jwt.

### UpdateAccessToken

```typescript
const updateAccessToken = (
  user: UserDocument,
  token: string,
  res: Response
): any => {
  return UserModel.findByIdAndUpdate(
    user._id,
    { $set: { accessToken: token } },
    (err: CallbackError, userObject: UserDocument): any => {
      if (err) {
        return res.status(500).send(err);
      } else {
        userObject.accessToken = token;
        return res.status(200).send(userObject);
      }
    }
  );
};
```

This function takes in the user, the updated access token, and the express response that it will be returning to the user. It finds the user in the database and sets their access token to the new valid token. It then attaches this token to the userObject that is being returned to the user so that the returned token will be valid.
