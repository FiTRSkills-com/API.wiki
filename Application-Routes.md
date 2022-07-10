The application routes are meant for getting, creating, and modifying job applications. We're going to break down each route so that all functionality is understood.

## GET /

```typescript
applicationRoutes.get("/", async (_: Request, res: Response): Promise<any> => {
  try {
    const applications = await ApplicationModel.find({}, { __v: 0 })
      .populate({ path: "job", select: "_id title type location" })
      .populate({ path: "user", select: "-_id userID" })
      .exec();

    if (!applications) return res.status(400).send("Failed to fetch data");

    return res.status(200).send(applications);
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/application/` and serves to get all applications present in the database. It will auto populate details about the job (id, title, type, location) and the user (userID) in the response and will return them as an modified array of our [Application Schema](https://github.com/FiTRSkills-com/API/blob/2a8f53ca0f5a6735212f94ea0e5fe78913bceea2/src/Models/Application.ts#L34). Our 400 message _should_ never get hit as any failure with the `ApplicationModel.find()` function should throw an error that will return a 500 status code and the error, however we decided to put it there as a fail safe in case something odd occurs and an error isn't thrown. An example response would look like this (in this response the user has been accepted by the employer and has been given a list of potential interview times to select from):

```json
[
   {
      "_id":"62c5ce0b0494ca9f456357c2",
      "job":{
         "_id":"62a4f2f6bb3ff13b2e33bf37",
         "title":"Junior Software Engineer - Full Stack",
         "type":"Full Time",
         "location":"Henrietta, NY"
      },
      "user":{
         "userID":"62c8a6066d2f7bdf113a4eec"
      },
      "status":"Accepted",
      "interviewTimeSlots":[
         {
            "date":"2022-07-06T06:03:05.369Z",
            "times":[
               "2022-07-06T06:03:05.369Z",
               "2022-07-06T06:03:05.369Z",
               "2022-07-06T06:03:05.369Z"
            ],
            "_id":"62c715414232129d4de5e2a7"
         },
         {
            "date":"2022-07-06T06:03:05.369Z",
            "times":[
               "2022-07-06T06:03:05.369Z",
               "2022-07-06T06:03:05.369Z",
               "2022-07-06T06:03:05.369Z"
            ],
            "_id":"62c715414232129d4de5e2a8"
         }
      ]
   }
]
```

## GET /id/:id

```typescript
applicationRoutes.get(
  "/id/:id",
  async (req: Request, res: Response): Promise<any> => {
    const { id } = req.params;

    try {
      const application = await ApplicationModel.findById(id, { __v: 0 })
        .populate({ path: "job", select: "_id title type location" })
        .populate({ path: "user", select: "-_id userID" })
        .exec();

      if (!application)
        return res.status(200).send("Application not found for ID");

      return res.status(200).send(application);
    } catch (err) {
      return res.status(500).send(err);
    }
  }
);
```

This route equates to /api/v1/application/id/:id and serves to get and application by it's unique id from the database. Once again, it will auto populate details about the job (id, title, type, location) and the user (userID) in the response and will return a modified version of our Application Schema. Once again, our 200 response with the "Application not found for ID" message _should_ never be hit but it's present as a fail safe. An example response would look like this (in this response again the user has been accepted by the employer and has been given a list of potential interview times to select from):

```json
{
   "_id":"62c5ce0b0494ca9f456357c2",
   "job":{
      "_id":"62a4f2f6bb3ff13b2e33bf37",
      "title":"Junior Software Engineer - Full Stack",
      "type":"Full Time",
      "location":"Henrietta, NY"
   },
   "user":{
      "userID":"62c8a6066d2f7bdf113a4eec"
   },
   "status":"Accepted",
   "interviewTimeSlots":[
      {
         "date":"2022-07-06T06:03:05.369Z",
         "times":[
            "2022-07-06T06:03:05.369Z",
            "2022-07-06T06:03:05.369Z",
            "2022-07-06T06:03:05.369Z"
         ],
         "_id":"62c715414232129d4de5e2a7"
      },
      {
         "date":"2022-07-06T06:03:05.369Z",
         "times":[
            "2022-07-06T06:03:05.369Z",
            "2022-07-06T06:03:05.369Z",
            "2022-07-06T06:03:05.369Z"
         ],
         "_id":"62c715414232129d4de5e2a8"
      }
   ]
}
```

## GET /user

```typescript
applicationRoutes.get(
  "/user",
  async (req: Request, res: Response): Promise<any> => {
    const { _id: userID } = req.user;

    try {
      const applications = await ApplicationModel.find(
        { user: userID },
        { __v: 0 }
      )
        .populate({ path: "job", select: "_id title type location" })
        .populate({ path: "user", select: "-_id userID" })
        .exec();

      if (!applications)
        return res.status(200).send("You have no applications");

      return res.status(200).send(applications);
    } catch (err) {
      return res.status(500).send(err);
    }
  }
);
```

This route equates to /api/v1/application/user and serves to get all applications associated to a user from the database. It should grab the user's id from the request (see [Authorization Middleware](https://github.com/FiTRSkills-com/API/wiki/Middleware#authorization-middleware)). Again, it will auto populate details about the job (id, title, type, location) and the user (userID) in the response and will return a modified array of our Application Schema. For the last time, our 200 response with the message "You have no applications" _should_ never be hit but it's present as a fail safe. Instead if the user has no applications it should return an empty array. An example response would look like this (in this response again the user has been accepted by the employer and has been given a list of potential interview times to select from):

```json
[
   {
      "_id":"62c5ce0b0494ca9f456357c2",
      "job":{
         "_id":"62a4f2f6bb3ff13b2e33bf37",
         "title":"Junior Software Engineer - Full Stack",
         "type":"Full Time",
         "location":"Henrietta, NY"
      },
      "user":null,
      "status":"Accepted",
      "interviewTimeSlots":[
         {
            "date":"2022-07-06T06:03:05.369Z",
            "times":[
               "2022-07-06T06:03:05.369Z",
               "2022-07-06T06:03:05.369Z",
               "2022-07-06T06:03:05.369Z"
            ],
            "_id":"62c715414232129d4de5e2a7"
         },
         {
            "date":"2022-07-06T06:03:05.369Z",
            "times":[
               "2022-07-06T06:03:05.369Z",
               "2022-07-06T06:03:05.369Z",
               "2022-07-06T06:03:05.369Z"
            ],
            "_id":"62c715414232129d4de5e2a8"
         }
      ]
   }
]
```

## POST /

```typescript
applicationRoutes.post(
  "/",
  async (req: Request, res: Response): Promise<any> => {
    const { jobID } = req.body;
    const { _id: userID } = req.user;

    try {
      const application = await ApplicationModel.findOne({
        job: jobID,
        user: userID,
      });

      if (application)
        return res
          .status(400)
          .send("You've already applied to this job posting");

      // Check if job posting exists
      const job = await JobModel.findById(jobID).exec();
      if (!job) return res.status(400).send("Job posting does not exist");

      // Create application
      const newApplication = new ApplicationModel({
        job: jobID,
        user: userID,
        status: "Applied",
      });

      await newApplication.save();
      return res.status(200).send("Application created");
    } catch (err) {
      return res.status(500).send(err);
    }
  }
);
```

This route equates to /api/v1/application/ and serves to create a new application (user applies for a job). It requires a jobID to be passed in via the request body and it will grab the user's id from the request again. From there, it will first check that the user has not previously applied to this job. Then, it will verify that the job posting is valid as well. If all succeeds, it will create a new application using the [ApplicationModel](https://github.com/FiTRSkills-com/API/blob/master/src/Models/Application.ts) then save it to the database and return a success message to the user.

## PATCH /:id

```typescript
applicationRoutes.patch("/:id", (req: Request, res: Response): any => {
  const { id } = req.params;
  const { status, timeslots } = req.body;

  if (!status || !timeslots) {
    return res.status(400).send("Missing required fields");
  }

  return ApplicationModel.findOneAndUpdate(
    { _id: id },
    { $set: { status, interviewTimeSlots: timeslots } },
    (err: Error): any => {
      if (err) {
        return res.status(500).send(err);
      }

      return res.status(200).send("Interview Updated");
    }
  );
});
```

This route equates to /api/v1/application/:id and serves to allow employers and job seekers to update an application. For employers this would mean accepting or declining the application and the potential interview time slots for an acceptance. For job seekers this would be updating the status to the interview state and modifying the time slots to only include their chosen time slot.