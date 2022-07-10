The job routes are meant for getting, creating, modifying, and deleting jobs. These one's aren't crazy complex but let's going to break down each route just so that all functionality is understood.

## GET /

```typescript
jobRoutes.get("/", async (_: Request, res: Response): Promise<any> => {
  try {
    const jobs = await JobModel.find({}, { __v: 0 })
      .populate({ path: "skills", select: "Skill -_id" })
      .populate({ path: "company", select: "-jobs -__v -_id" })
      .exec();

    if (!jobs) return res.status(200).send("No jobs exists");
    return res.status(200).send(jobs);
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/job/` and serves to get all jobs present in the database. It will auto populate details about the skills needed (name of skill) and the company (all but jobs) that posted it. The 200 response with the text of "No jobs exist" should never be hit as any failure of the query should throw an error or it should return an empty array if none exist, however it is here as a fail safe in case something abnormal occurs and no error is thrown. Provided there are jobs in the database, this function should return a modified array of our [Job Schema](https://github.com/FiTRSkills-com/API/blob/2a8f53ca0f5a6735212f94ea0e5fe78913bceea2/src/Models/Job.ts#L59). An example response would look like this:

```json
[
   {
      "_id":"62a4f2f6bb3ff13b2e33bf37",
      "title":"Junior Software Engineer - Full Stack",
      "description":"Serve in a critical role as Senior Software Engineer with full-stack coverage of the application. Contribute high value user-facing features that help us continuously improve our Percipio learner experience. Hands on development role designing and coding solutions. Strong analytical skills and object-orientated design capabilities. Functionally decompose complex problems into simple, straight-forward solutions. Apply expert full-stack knowledge in SaaS (Software as a Service) application feature creation and enhancement, performance, scalability, security and engineering best practices. Knowledge of system interdependencies, limitations and mitigating risks. Enjoys working with others, eager to help, self-starter, results driven, helps others succeed, customer focused, comfortable with change, takes pride in work, enjoys a challenge, happy to knowledge share, is not territorial, positive attitude, owns mistakes and learns from them.",
      "company":{
         "headquarters":{
            "city":"Nashua",
            "state":"NH"
         },
         "name":"Skillsoft",
         "website":"https://www.skillsoft.com",
         "logo":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHcAAAB3CAMAAAAO5y+4AAAAmVBMVEX///8AAAD19fXt7e1YWFiioqKVlZUrKyscHBzW1tb6+vrBwcHCAACCgoLHEC4kJCTFACLn5+ePj49qamrIyMj35OYODg7Pz8/MM0Wbm5vIHjJ6enrg4ODEABFgYGBwcHBISEhQUFCysrL67e7xz9PYfYLFABvns7jVaXLbhYvNQEzejpPKJTvTYGn03N7uxsrgmJ0+Pj41NTWdP/rlAAACrklEQVRoge2VDY+iMBBAO8UqVEAExOVEEN1119u9u9X//+NupgWirqdsTEwumZcYsHb6OtMPhWAYhmEYhmEYhmEYhmEYhmGY/4uNto/Ng70fT8/0eNm+Ptb7FPlvmOsu8n8+P9QbhpH/jt4wNBN4oDfcLmfkjfy+tdZBue6+qGwo5KJMhajK8bWoabyqc6fzRsvdhvL13373nax0Iei+AIDjZKCEBIivBHku9oR2Zh/+L9K9+E9/+lrROzryJpAIx7Xe4ZWgGtw4roVMaqrVDms7E+L1U/fXnnqFp/t4CyoJgl2bXpvwbdbXqLU+9upmtqderfVRQOsFSM2cJ5DbltmP7fa9V7rrFYBbpZ1XAXiiOqvzuMZOiVlHGe8BDsGUWgOASuVFGmdQK6WMF7d02GMvx2DxtPUqs5EGMDj25k2nOS5A8wq4oK59U4OmSVtvuPRvah2jmS+CJt/c7t9Tr8xggcYgMf1h6Hkqo6oc5zvo8o22n7fTLbpTYLyoNcU+9TomO8PCJG3iVhfXN1q+9LmpcEg391rvGqAUX704bDb0aLdoTNAG4vpIKrqZtTNp97Pe9byZFS3MSmnyYvFgL796xZo67XNJ01Q2LqXEv3r7My9HOGipNT0OF+uMa5vQr7WUXcXn93oxaoxHaUzeUpd2/c692CnFo6Q0tJcL7gTnTq/ZF4EYwQrv+QwO+pIXOeDaVgDTJmIk7vCmgKsmvAzL9+/z68EQ/3IKGhx38ARV870xtl6s1b6Yr2+4jlk0R34im3sDr3oozrzt3ZKhfdzeG3RwWm8zzHcSHpc04MIRrdeczJK8dOlrI0gTGrYyFS4q2vaJOcVec36FrOj37/wNYYzjmLMjpY2TUgqNH9vQtLadzt5l1+hMpWAYhmEYhmEYhmEYhmEYhmGYR/MX5sclxeA1A3UAAAAASUVORK5CYII="
      },
      "type":"Full Time",
      "location":"Henrietta, NY",
      "isRemote":false,
      "willSponsor":false,
      "salary":70000,
      "skills":[
         {
            "Skill":"Docker"
         },
         {
            "Skill":"React"
         }
      ],
      "benefits":[
         "Health and Dental Insurance",
         "Paid Vacation",
         "Paid Holidays",
         "Paid Sick Days",
         "Paid Time Off"
      ],
      "createdAt":"2022-06-11T19:54:30.581Z",
      "updatedAt":"2022-06-11T19:54:30.581Z"
   }
]
```

## GET /forme

```typescript
jobRoutes.get("/forme", async (req: Request, res: Response): Promise<any> => {
  try {
    const user = await UserModel.findById(req.user._id).exec();
    const jobs: JobDocument[] = (await JobModel.find({})
      .populate({ path: "skills", select: "Skill Date" })
      .populate({ path: "company", select: "-jobs -__v -_id" })
      .exec()) as JobDocument[];

    if (!user || !jobs) {
      throw Error("An error occured");
    }

    // Filter jobs based on user's skills
    const filteredJobs = jobs.filter((job: JobDocument) => {
      const skills = job.skills;
      const userSkills = user.skills;
      const filteredSkills = skills.filter((skill: SkillDocument) => {
        return userSkills.includes(skill._id);
      });
      return filteredSkills.length > 0;
    });

    // Sort jobs based on number of matching skills
    const sortedJobs = filteredJobs.sort((a: JobDocument, b: JobDocument) => {
      const aSkills = a.skills;
      const bSkills = b.skills;
      const aSkillsLength = aSkills.length;
      const bSkillsLength = bSkills.length;
      if (aSkillsLength > bSkillsLength) {
        return -1;
      } else if (aSkillsLength < bSkillsLength) {
        return 1;
      } else {
        return 0;
      }
    });

    return res.status(200).send(sortedJobs);
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/job/forme` and serves to get all jobs related to the user based on their skillset. This one is a little more complex so lets break down the potentially confusing parts. Again it will get do some checks and get the necessary data for this route (user that made request and all jobs). From there we start by filtering jobs that only include skills present in the user skillset (as long as the user shares one common skill with the job posting it will be returned). Next, we want to sort the jobs based on the number of matching skills. For example, if a user shared 3/4 skills with one job posting and then 2/4 with another, the one that has 3/4 matching would be shown to the user first. Once sorted it should return a modified array of the Job Schema again. The response would be similar to the reques above so it doesn't feel necessary to show.

## GET /:id

```typescript
jobRoutes.get("/:id", async (req: Request, res: Response): Promise<any> => {
  const { id } = req.params;

  try {
    const job = await JobModel.findOne({ _id: id }, { __v: 0 })
      .populate({ path: "skills", select: "Skill -_id" })
      .populate({ path: "company", select: "-jobs -__v -_id" })
      .exec();

    if (!job) return res.status(200).send("No job found with that ID");

    return res.status(200).send(job);
  } catch (err) {
    return res.status(500).send(err);
  }
});
```
This route equates to `/api/v1/job/:id` and serves to get a job based on its unique id from the database. Again it will auto populate details about the skills needed and the company that posted it (similar to the first route) before returning either the job or a message saying "No job found with that ID". Once again, the response would be similar to the first two.

## POST /

```typescript
jobRoutes.post("/", async (req: Request, res: Response): Promise<any> => {
  const {
    title,
    description,
    company,
    type,
    length,
    location,
    isRemote,
    willSponsor,
    salary,
    skills,
    benefits,
  } = req.body;

  if (
    !title ||
    !description ||
    !company ||
    !type ||
    !location ||
    isRemote === undefined ||
    willSponsor === undefined ||
    !salary ||
    !skills ||
    !benefits
  ) {
    return res.status(400).send("Missing required fields");
  }

  try {
    const job = await JobModel.findOne({
      title,
      company,
      type,
      location,
      isRemote,
      willSponsor,
      salary,
      skills,
      benefits,
    }).exec();

    if (job) return res.status(409).send("Job posting already exists");

    const newJob = new JobModel({
      title,
      description,
      company,
      type,
      length,
      location,
      isRemote,
      willSponsor,
      salary,
      skills,
      benefits,
    });

    await newJob.save();
    return res.status(201).send("Job posting created");
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/job/` and serves to create a new job in the database. It requires quite a few parameters to be passed in via the request body: title, description, company, type, location, isRemote, willSponsor, salary, skills, benefits. There is also an optional parameter of length that would be passed in of the job type is an internship on contract. To understand the parameters more you can see [Types]() and the [Job Schema](https://github.com/FiTRSkills-com/API/blob/2a8f53ca0f5a6735212f94ea0e5fe78913bceea2/src/Models/Job.ts#L59). This route will verify that the job posting doesn't exist before attempting to create the new job posting and will return a success message provided no errors occured.

## PATCH /:id

```typescript
jobRoutes.patch("/:id", (req: Request, res: Response): any => {
  const { id } = req.params;

  const {
    title,
    description,
    company,
    type,
    length,
    location,
    isRemote,
    willSponsor,
    salary,
    skills,
    benefits,
  } = req.body;

  if (
    !title &&
    !description &&
    !company &&
    !type &&
    !location &&
    isRemote === undefined &&
    willSponsor === undefined &&
    !salary &&
    !skills &&
    !benefits
  ) {
    return res.status(400).send("Missing required fields");
  }

  return JobModel.findOneAndUpdate(
    { _id: id },
    {
      $set: {
        title,
        description,
        company,
        type,
        length,
        location,
        isRemote,
        willSponsor,
        salary,
        skills,
        benefits,
        updatedAt: new Date(),
      },
    },
    (err: CallbackError): any => {
      if (err) {
        return res.status(500).send(err);
      }

      return res.status(200).send("Job posting updated");
    }
  );
});
```

This route equates to `/api/v1/job/:id` and serves to edit the details of a job posting the database. Similar to the create route you can pass in all the same requirements, however they are all optional (at least one must be present to update though). Provided at least one parameter exists it will find and update the job posting and return a success message.

## DELETE /:id

```typescript
jobRoutes.delete("/:id", (req: Request, res: Response): any => {
  const { id } = req.params;

  return JobModel.findOneAndDelete(
    { _id: id },
    (err: CallbackError, job: Job): any => {
      if (err) {
        return res.status(500).send(err);
      }

      return CompanyModel.findOneAndUpdate(
        { _id: job.company },
        { $pull: { jobs: id } },
        (err: CallbackError): any => {
          if (err) {
            return res.status(500).send(err);
          }

          return res.status(200).send("Job deleted");
        }
      );
    }
  );
});
```

This route equates to `/api/v1/job/:id` and serves to delete a job posting from the database. Provided the jobID is valid it will remove the document and return a success message.