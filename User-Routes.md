The user routes are meant for getting and updating users. These one's are fairly simple again, so the it doesn't seem necessary to write too much about them.

## GET /

```typescript
userRoutes.get("/", async (req: Request, res: Response): Promise<any> => {
  try {
    const user = await UserModel.findOne({ userID: req.userID }, { __v: 0 })
      .populate({ path: "skills", select: "Skill _id" })
      .exec();

    if (!user) return res.status(200).send("No user found with that ID");
    return res.status(200).send(user);
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/user/` and serves to get a user based on the id of the user making the current request. Provided no error occurs it should auto populate the user's skills and return a [User Schema](https://github.com/FiTRSkills-com/API/blob/2a8f53ca0f5a6735212f94ea0e5fe78913bceea2/src/Models/User.ts#L25). An example response would be:

```json
{
   "_id":"62a42adc5c7c6bef4e7979a4",
   "userID":"625decf49b367400701f6f67",
   "skills":[
      {
         "_id":"627092699d087d0e7db4f46a",
         "Skill":"Swift"
      },
      {
         "_id":"627092699d087d0e7db4f4bd",
         "Skill":"Node.js"
      },
      {
         "_id":"627092699d087d0e7db4f436",
         "Skill":"JavaScript"
      }
   ],
   "accessToken":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7Il9pZCI6IjYyYTQyYWRjNWM3YzZiZWY0ZTc5NzlhNCIsInVzZXJJRCI6IjYyNWRlY2Y0OWIzNjc0MDA3MDFmNmY2NyIsInNraWxscyI6WyI2MjcwOTI2OTlkMDg3ZDBlN2RiNGY0NmEiLCI2MjcwOTI2OTlkMDg3ZDBlN2RiNGY0YmQiLCI2MjcwOTI2OTlkMDg3ZDBlN2RiNGY0MzYiXSwiX192IjowLCJhY2Nlc3NUb2tlbiI6IiJ9LCJpYXQiOjE2NTcxNjU5MDB9.PhLyFacAla2Yqic8hPdWR_Brq2ENsA_ATNQIiLBornA"
}
```

## PATCH /

```typescript
userRoutes.patch("/", (req: Request, res: Response): any => {
  const { skills, bio } = req.body;

  if (!skills && bio === undefined) {
    return res.status(400).send("No skills provided");
  }

  return UserModel.updateOne(
    { userID: req.userID },
    { $set: { skills, bio } },
    (err: CallbackError): any => {
      if (err) {
        return res.status(500).send(err);
      }

      return res.status(200).send("User updated successfully");
    }
  );
});
```

This route equates to `/api/v1/user/` and serves to update details about a user based on the id of the user making the current request. It takes two optional parameters of skills (an array of skills) and a bio. As long as one of the parameters are present it will update the user and return a success message.
