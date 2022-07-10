The interview routes are meant for getting an interview's details, creating an interview, creating an interview room, joining an interview room, and deleting an interview room. This one is a little more in depth so let's break down each route so that all functionality is understood.

## GET /:id

```typescript
interviewRoutes.get(
  "/:id",
  async (req: Request, res: Response): Promise<any> => {
    const { id } = req.params;

    try {
      // Get Interview
      const interview = await InterviewModel.findOne({ applicationID: id })
        .populate({ path: "applicationID" })
        .exec();

      if (!interview)
        return res.status(200).send("No interview found with that ID");

      // Get Application
      const application = await ApplicationModel.findById(
        interview.applicationID
      )
        .populate({ path: "job" })
        .exec();

      // Get Company
      const company = await CompanyModel.findById(
        application.job.company
      ).exec();

      // Format Response
      return res.status(200).send({
        Interview: interview.interviewDate,
        Job: {
          title: application.job.title,
          description: application.job.description,
        },
        Company: {
          name: company.name,
          logo: company.logo,
        },
      });
    } catch (err) {
      return res.status(500).send(err);
    }
  }
);
```

This route equates to `/api/v1/interview/:id` and serves to get details about in interview. This one seems pretty self explanatory with the comments included so there's no need to break it down any more. An example response here would look like: 

```json
{
   "Interview":"2022-07-07T06:24:46.418Z",
   "Job":{
      "title":"Junior Software Engineer - Full Stack",
      "description":"Serve in a critical role as Senior Software Engineer with full-stack coverage of the application. Contribute high value user-facing features that help us continuously improve our Percipio learner experience. Hands on development role designing and coding solutions. Strong analytical skills and object-orientated design capabilities. Functionally decompose complex problems into simple, straight-forward solutions. Apply expert full-stack knowledge in SaaS (Software as a Service) application feature creation and enhancement, performance, scalability, security and engineering best practices. Knowledge of system interdependencies, limitations and mitigating risks. Enjoys working with others, eager to help, self-starter, results driven, helps others succeed, customer focused, comfortable with change, takes pride in work, enjoys a challenge, happy to knowledge share, is not territorial, positive attitude, owns mistakes and learns from them."
   },
   "Company":{
      "name":"Skillsoft",
      "logo":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHcAAAB3CAMAAAAO5y+4AAAAmVBMVEX///8AAAD19fXt7e1YWFiioqKVlZUrKyscHBzW1tb6+vrBwcHCAACCgoLHEC4kJCTFACLn5+ePj49qamrIyMj35OYODg7Pz8/MM0Wbm5vIHjJ6enrg4ODEABFgYGBwcHBISEhQUFCysrL67e7xz9PYfYLFABvns7jVaXLbhYvNQEzejpPKJTvTYGn03N7uxsrgmJ0+Pj41NTWdP/rlAAACrklEQVRoge2VDY+iMBBAO8UqVEAExOVEEN1119u9u9X//+NupgWirqdsTEwumZcYsHb6OtMPhWAYhmEYhmEYhmEYhmEYhmGY/4uNto/Ng70fT8/0eNm+Ptb7FPlvmOsu8n8+P9QbhpH/jt4wNBN4oDfcLmfkjfy+tdZBue6+qGwo5KJMhajK8bWoabyqc6fzRsvdhvL13373nax0Iei+AIDjZKCEBIivBHku9oR2Zh/+L9K9+E9/+lrROzryJpAIx7Xe4ZWgGtw4roVMaqrVDms7E+L1U/fXnnqFp/t4CyoJgl2bXpvwbdbXqLU+9upmtqderfVRQOsFSM2cJ5DbltmP7fa9V7rrFYBbpZ1XAXiiOqvzuMZOiVlHGe8BDsGUWgOASuVFGmdQK6WMF7d02GMvx2DxtPUqs5EGMDj25k2nOS5A8wq4oK59U4OmSVtvuPRvah2jmS+CJt/c7t9Tr8xggcYgMf1h6Hkqo6oc5zvo8o22n7fTLbpTYLyoNcU+9TomO8PCJG3iVhfXN1q+9LmpcEg391rvGqAUX704bDb0aLdoTNAG4vpIKrqZtTNp97Pe9byZFS3MSmnyYvFgL796xZo67XNJ01Q2LqXEv3r7My9HOGipNT0OF+uMa5vQr7WUXcXn93oxaoxHaUzeUpd2/c692CnFo6Q0tJcL7gTnTq/ZF4EYwQrv+QwO+pIXOeDaVgDTJmIk7vCmgKsmvAzL9+/z68EQ/3IKGhx38ARV870xtl6s1b6Yr2+4jlk0R34im3sDr3oozrzt3ZKhfdzeG3RwWm8zzHcSHpc04MIRrdeczJK8dOlrI0gTGrYyFS4q2vaJOcVec36FrOj37/wNYYzjmLMjpY2TUgqNH9vQtLadzt5l1+hMpWAYhmEYhmEYhmEYhmEYhmGYR/MX5sclxeA1A3UAAAAASUVORK5CYII="
   }
}
```

## POST /:id

```typescript
interviewRoutes.post(
  "/:id",
  async (req: Request, res: Response): Promise<any> => {
    const { id } = req.params;
    const { interviewDate } = req.body;

    if (!interviewDate || !isValidDate(interviewDate)) {
      return res.status(400).send("Missing required fields");
    }

    try {
      const interview = await InterviewModel.findOne({
        applicationID: id,
      }).exec();

      if (interview)
        return res.status(200).send("Interview already exists with that ID");

      const application = await ApplicationModel.findOne(
        { _id: id },
        { __v: 0 }
      )
        .populate({ path: "job" })
        .exec();

      if (!application)
        return res.status(200).send("No job applicaiton exists for ID");
      if (application.status !== "Accepted")
        return res
          .status(200)
          .send("Cannot create interview for this job posting");

      const newInterview = new InterviewModel({
        applicationID: id,
        interviewDate,
      });

      await newInterview.save();

      // Update Application
      application.interviewTimeSlots = [];
      application.status = "Interview Scheduled";
      await application.save();

      return res.status(201).send("Interview Created");
    } catch (err) {
      return res.status(500).send(err);
    }
  }
);
```

This route equates to `/api/v1/interview/:id` and serves to create an interview in the database. This one requires the applicationID be passed into the url and then one parameter to be passed in with the request body and its just the interviewDate which should be represented as a `Date`. Again, this one seems pretty self explanatory but there are a few points to break down. After verifying the required parameter exists and it is a valid date (using [isValidDate](https://github.com/FiTRSkills-com/API/wiki/Interview-Routes#isValidDate)) we first check that the interview doesn't already exist for this application. If it doesn't we verify that the user has been accepted for this interview by double checking the status of the application (and verifying the application exists) before creating the interview and updating the appliation status to be "Interview Scheduled" and setting the timeslot to be the selected datetime. If all succeeds it should return a success message to the user.

## GET /join/:id

```typescript
interviewRoutes.get(
  "/join/:id",
  async (req: Request, res: Response): Promise<any> => {
    const { id } = req.params;

    try {
      // Verify Interview ID exists
      const interview = await InterviewModel.findOne({
        applicationID: id,
      }).exec();
      if (!interview) return res.status(200).send("Interview not found for ID");

      // Verify user is allowed to access interview
      const application = await ApplicationModel.findById(
        interview.applicationID
      )
        .populate({ path: "user" })
        .exec();
      if (!application || application.user.userID !== req.userID)
        return res
          .status(403)
          .send("User not authorized to access this interview");

      // Create Interview Room
      return client.video.rooms
        .create({
          type: "go",
          uniqueName: interview._id,
        })
        .then((room: any) => res.status(200).send({ id: room.sid }))
        .catch((err: any) => res.status(500).send(err));
    } catch (err) {
      return res.status(500).send(err);
    }
  }
);
```

This route equates to `/api/v1/interview/join/:id` and serves to create an interview room via Twilio. This one starts to get a little more complex as we start to introduce the integration of Twilio into these routes. Once again we have some similar code verifying the interview exists and the user is allowed to join this interview. Provided those all pass it then calls the Twilio client to create a new room and associates the room to the interview's unique id so that it can be easily accessible via both the iOS app and the web app. If no problems occur here then it should return this new rooms "sid" generated by Twilio. An example response feels unnecessary here as it would just be a json response with id set to the sid.

## GET /join/:sid/:username

```typescript
interviewRoutes.get(
  "join/:sid/:username",
  async (req: Request, res: Response): Promise<any> => {
    const { sid, username } = req.params;

    let uniqueName;

    await axios
      .get<VideoInterview>(`https://video.twilio.com/v1/Rooms/${sid}`, {
        auth: {
          username: ACCOUNT_SID!,
          password: AUTH_TOKEN!,
        },
      })
      .then((response) => (uniqueName = response.data.unique_name))
      .catch((err) => {
        return res.status(500).send(err);
      });

    if (!uniqueName) {
      return res.status(500).send("Interview does not exist");
    }

    const videoGrant = new VideoGrant({
      room: uniqueName,
    });

    const token = new AccessToken(ACCOUNT_SID!, API_KEY!, API_SECRET!, {
      identity: username,
    });

    token.addGrant(videoGrant);

    return res.status(200).send({
      token: token.toJwt(),
    });
  }
);
```

This route equates to `/api/v1/interview/join/:sid/:username` and serves to join an interview room via Twilio. This one is probably the most complex route of the whole API as we need to get some details from Twilio's API and grant some permissions to the user so they have no issues during the interview. It takes in the `sid` that is returned from the create room route and a username (should be the user's name). First, we make a call to Twilio's API to get the unique name of the room (which should be the interview id but this is just another layer of verification) and then confirms the room exists. Next, we use Twilio to grant permissions to the room and the user before returning a jsonwebtoken of this serialized data to the user. This token will allow the user to actually join the room with video and speak provided all succeeds.

## DELETE /:id

```typescript
interviewRoutes.delete("/:id", (req: Request, res: Response): any => {
  const { id } = req.params;

  return InterviewModel.findOneAndDelete(
    { _id: id },
    (err: CallbackError): any => {
      if (err) {
        return res.status(500).send(err);
      }

      return res.status(200).send("Interview room deleted successfully");
    }
  );
});
```

This route equates to `/api/v1/interview/:id` and serves to delete an interview from the database. This route is fairly simple so it doesn't seem necessary to break down.

## Helper Functions

### isValidDate

```typescript
const isValidDate = (dateString: string): boolean => {
  const date = Date.parse(dateString);

  return isNaN(date) ? false : true;
};
```

This helper function takes in the date as a string (how its returned from mongo) and simply checks if its valid or not by parsing it as a date and checking if its NaN or not. Parsing a date string that returns NaN signifies an invalid date which makes our lives a whole lot easier.