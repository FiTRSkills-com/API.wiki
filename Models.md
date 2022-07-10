We currently have several models that correlate to collections (or tables) within our database. The models are documented within their respective files so there isn't much to say about them. However, for people unfamiliar with Mongoose or TypeScript we waned to break down some of the terminology that may be encounterd in these files. Let's take the Application Model as our example and break it down. Starting at the top, we have our Timeslot interface:

```typescript
interface Timeslot {
  date: Date;
  times: Date[];
}
```

The Timeslot interface is used to represent the date and an array of times for that date. Next, we have the application interface:

```typescript
export interface Application {
  job: string;
  user: string;
  status: string;
  interviewTimeSlots: Timeslot[];
}
```

The application interface represents the job as a string equating to the jobID it is created for; the user as a string representing the user based on the userID it is associated to; the status as a string such as "Applied, Reviewed, Declined, Accepted and Interview Scheduled"; and then the interviewTimeSlots which is an array of the Timeslot shown above. Lastly, we create the ApplicationSchema based on the Application interface and define its values in mongo terms:

```typescript
const ApplicationSchema: Schema = new Schema<Application>({
  job: {
    type: Schema.Types.ObjectId,
    ref: "Job",
    required: true,
  },
  user: {
    type: Schema.Types.ObjectId,
    ref: "User",
    required: true,
  },
  status: {
    type: String,
    required: true,
  },
  interviewTimeSlots: [
    {
      date: {
        type: Date,
      },
      times: [
        {
          type: Date,
        },
      ],
    },
  ],
});

// Create and export the model
const ApplicationModel = model("Application", ApplicationSchema);
export default ApplicationModel;
```

For any type that is `Schema.Types.ObjectId`, this means mongo will use the string passed in and treat it as an ObjectId (the id) from another collection (kind of like a foreign key). In doing this we use the `ref` field to reference the name of the model so that we can easily populate the corresponding data during queries. For example, a reference to this model would have the ref as "Application" since this is the name we give it when creating the model on the second last line of the code block. This is consistent across all models that have any relations to other collections.