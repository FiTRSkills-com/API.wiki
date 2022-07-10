The skill routes are meant for getting and creating skills. These one's are fairly simple so the it doesn't seem necessary to write too much about them.

## GET /

```typescript
skillRoutes.get("/", async (_: Request, res: Response): Promise<any> => {
  try {
    const skills = await SkillModel.find({}, { __v: 0 }).exec();

    if (!skills) return res.status(200).send("No skills exist");
    return res.status(200).send(skills);
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/skills/` and serves to get all skills present in the database. The 200 response with the text of "No skills exist" should never be hit as any failure of the query should throw an error or it should return an empty array if none exist, however it is here as a fail safe in case something abnormal occurs and no error is thrown. Provided there are skills in the database, this function should return a modified array of our [Skill Schema](https://github.com/FiTRSkills-com/API/blob/2a8f53ca0f5a6735212f94ea0e5fe78913bceea2/src/Models/Skill.ts#L19). An example response would look like this:

```json
[
   {
      "_id":"627092699d087d0e7db4f359",
      "Skill":"AdSense Tracker",
      "Date":"2022-05-03T02:23:01.611Z"
   },
   {
      "_id":"627092699d087d0e7db4f35c",
      "Skill":"ComputerEase construction accounting software",
      "Date":"2022-05-03T02:23:01.611Z"
   },
   {
      "_id":"627092699d087d0e7db4f35d",
      "Skill":"Database reporting software",
      "Date":"2022-05-03T02:23:01.611Z"
   }
]
```

## GET /:name

```typescript
skillRoutes.get("/:name", async (req: Request, res: Response): Promise<any> => {
  const { name } = req.params;

  try {
    const skill = await SkillModel.findOne(
      { Skill: new RegExp("^" + name + "$", "i") },
      { __v: 0 }
    ).exec();

    if (!skill)
      return res.status(200).send("No skill found matching that name");

    return res.status(200).send(skill);
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/skills/:name` and serves to a skill by name from the database. This one seems fairly self explanatory as it makes a query to the database and uses a regex expression that simply checks for the name to be the full name passed in but case insensitive. Provided the skill exists it would return a single skill similar to the array of skills above.

## POST /

```typescript
skillRoutes.post("/", async (req: Request, res: Response): Promise<any> => {
  const { Skill } = req.body;

  if (!Skill) return res.status(400).send("Missing required fields");

  try {
    const skill = await SkillModel.findOne({ Skill }).exec();

    if (skill) return res.status(409).send("Skill already exists");

    const newSkill = new SkillModel({
      Skill,
      Date: new Date(),
    });

    await newSkill.save();
    return res.status(201).send("Skill created");
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/skills/` and serves to create a new skill in the database. Again, this one seems fairly straigh forward based on all the previous examples. It checks to make sure the required parameter of the skill (example "JavaScript") is passed, then verifies it doesn't already exist, and then creating it provided both tests passed. It will then return a success message.