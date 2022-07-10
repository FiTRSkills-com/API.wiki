The company routes are meant for getting, creating, modifying, and deleting companies. Let's going to break down each route so that all functionality is understood.

## GET /

```typescript
companyRoutes.get("/", async (_: Request, res: Response): Promise<any> => {
  try {
    const companies = await CompanyModel.find({}, { __v: 0 })
      .populate({ path: "jobs", select: "title type location" })
      .exec();

    if (!companies) return res.status(200).send("No companies exist");

    return res.status(200).send(companies);
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/company/` and serves to get all companies present in the database. It will auto populate details about the jobs (id, title, type, location) associated to each company. The 200 response with the text of "No companies exist" should never be hit as any failure of the query should throw an error or it should return an empty array if none exist, however it is here as a fail safe in case something abnormal occurs and no error is thrown. Provided there are companies in the database, this function should return a modified array of our [Company Schema](https://github.com/FiTRSkills-com/API/blob/2a8f53ca0f5a6735212f94ea0e5fe78913bceea2/src/Models/Company.ts#L37). An example response would look like this (in this example the company has job postings associated to it):

```json
[
   {
      "headquarters":{
         "city":"Nashua",
         "state":"NH"
      },
      "_id":"62a4d53ab965701e1635c26c",
      "name":"Skillsoft",
      "website":"https://www.skillsoft.com",
      "logo":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHcAAAB3CAMAAAAO5y+4AAAAmVBMVEX///8AAAD19fXt7e1YWFiioqKVlZUrKyscHBzW1tb6+vrBwcHCAACCgoLHEC4kJCTFACLn5+ePj49qamrIyMj35OYODg7Pz8/MM0Wbm5vIHjJ6enrg4ODEABFgYGBwcHBISEhQUFCysrL67e7xz9PYfYLFABvns7jVaXLbhYvNQEzejpPKJTvTYGn03N7uxsrgmJ0+Pj41NTWdP/rlAAACrklEQVRoge2VDY+iMBBAO8UqVEAExOVEEN1119u9u9X//+NupgWirqdsTEwumZcYsHb6OtMPhWAYhmEYhmEYhmEYhmEYhmGY/4uNto/Ng70fT8/0eNm+Ptb7FPlvmOsu8n8+P9QbhpH/jt4wNBN4oDfcLmfkjfy+tdZBue6+qGwo5KJMhajK8bWoabyqc6fzRsvdhvL13373nax0Iei+AIDjZKCEBIivBHku9oR2Zh/+L9K9+E9/+lrROzryJpAIx7Xe4ZWgGtw4roVMaqrVDms7E+L1U/fXnnqFp/t4CyoJgl2bXpvwbdbXqLU+9upmtqderfVRQOsFSM2cJ5DbltmP7fa9V7rrFYBbpZ1XAXiiOqvzuMZOiVlHGe8BDsGUWgOASuVFGmdQK6WMF7d02GMvx2DxtPUqs5EGMDj25k2nOS5A8wq4oK59U4OmSVtvuPRvah2jmS+CJt/c7t9Tr8xggcYgMf1h6Hkqo6oc5zvo8o22n7fTLbpTYLyoNcU+9TomO8PCJG3iVhfXN1q+9LmpcEg391rvGqAUX704bDb0aLdoTNAG4vpIKrqZtTNp97Pe9byZFS3MSmnyYvFgL796xZo67XNJ01Q2LqXEv3r7My9HOGipNT0OF+uMa5vQr7WUXcXn93oxaoxHaUzeUpd2/c692CnFo6Q0tJcL7gTnTq/ZF4EYwQrv+QwO+pIXOeDaVgDTJmIk7vCmgKsmvAzL9+/z68EQ/3IKGhx38ARV870xtl6s1b6Yr2+4jlk0R34im3sDr3oozrzt3ZKhfdzeG3RwWm8zzHcSHpc04MIRrdeczJK8dOlrI0gTGrYyFS4q2vaJOcVec36FrOj37/wNYYzjmLMjpY2TUgqNH9vQtLadzt5l1+hMpWAYhmEYhmEYhmEYhmEYhmGYR/MX5sclxeA1A3UAAAAASUVORK5CYII=",
      "jobs":[
         {
            "_id":"62a4f2f6bb3ff13b2e33bf37",
            "title":"Junior Software Engineer - Full Stack",
            "type":"Full Time",
            "location":"Henrietta, NY"
         },
         {
            "_id":"62a4f311bb3ff13b2e33bf3d",
            "title":"Software Engineer Intern - Full Stack",
            "type":"Internship",
            "location":"Henrietta, NY"
         }
      ]
   }
]
```

## GET /:id

```typescript
companyRoutes.get("/:id", async (req: Request, res: Response): Promise<any> => {
  const { id } = req.params;

  try {
    const company = await CompanyModel.findOne({ _id: id }, { __v: 0 })
      .populate({ path: "jobs", select: "title type location" })
      .exec();

    if (!company) return res.status(200).send("No company exists with that ID");

    return res.status(200).send(company);
  } catch (err) {
    return res.status(500).send(err);
  }
});
```

This route equates to `/api/v1/company/:id` and serves to get a companies details based on their unique id. Again, it will auto populate details about the jobs (id, title, type, location) associated to the company. If the company ID doesn't exist it will return a message letting the user know, otherwise provided it doesn't occur any errors it will return a modified verion of the Company Schema again. An example response would look like this (again, in this example the company has job postings associated to it):

```json
{
   "headquarters":{
      "city":"Nashua",
      "state":"NH"
   },
   "_id":"62a4d53ab965701e1635c26c",
   "name":"Skillsoft",
   "website":"https://www.skillsoft.com",
   "logo":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHcAAAB3CAMAAAAO5y+4AAAAmVBMVEX///8AAAD19fXt7e1YWFiioqKVlZUrKyscHBzW1tb6+vrBwcHCAACCgoLHEC4kJCTFACLn5+ePj49qamrIyMj35OYODg7Pz8/MM0Wbm5vIHjJ6enrg4ODEABFgYGBwcHBISEhQUFCysrL67e7xz9PYfYLFABvns7jVaXLbhYvNQEzejpPKJTvTYGn03N7uxsrgmJ0+Pj41NTWdP/rlAAACrklEQVRoge2VDY+iMBBAO8UqVEAExOVEEN1119u9u9X//+NupgWirqdsTEwumZcYsHb6OtMPhWAYhmEYhmEYhmEYhmEYhmGY/4uNto/Ng70fT8/0eNm+Ptb7FPlvmOsu8n8+P9QbhpH/jt4wNBN4oDfcLmfkjfy+tdZBue6+qGwo5KJMhajK8bWoabyqc6fzRsvdhvL13373nax0Iei+AIDjZKCEBIivBHku9oR2Zh/+L9K9+E9/+lrROzryJpAIx7Xe4ZWgGtw4roVMaqrVDms7E+L1U/fXnnqFp/t4CyoJgl2bXpvwbdbXqLU+9upmtqderfVRQOsFSM2cJ5DbltmP7fa9V7rrFYBbpZ1XAXiiOqvzuMZOiVlHGe8BDsGUWgOASuVFGmdQK6WMF7d02GMvx2DxtPUqs5EGMDj25k2nOS5A8wq4oK59U4OmSVtvuPRvah2jmS+CJt/c7t9Tr8xggcYgMf1h6Hkqo6oc5zvo8o22n7fTLbpTYLyoNcU+9TomO8PCJG3iVhfXN1q+9LmpcEg391rvGqAUX704bDb0aLdoTNAG4vpIKrqZtTNp97Pe9byZFS3MSmnyYvFgL796xZo67XNJ01Q2LqXEv3r7My9HOGipNT0OF+uMa5vQr7WUXcXn93oxaoxHaUzeUpd2/c692CnFo6Q0tJcL7gTnTq/ZF4EYwQrv+QwO+pIXOeDaVgDTJmIk7vCmgKsmvAzL9+/z68EQ/3IKGhx38ARV870xtl6s1b6Yr2+4jlk0R34im3sDr3oozrzt3ZKhfdzeG3RwWm8zzHcSHpc04MIRrdeczJK8dOlrI0gTGrYyFS4q2vaJOcVec36FrOj37/wNYYzjmLMjpY2TUgqNH9vQtLadzt5l1+hMpWAYhmEYhmEYhmEYhmEYhmGYR/MX5sclxeA1A3UAAAAASUVORK5CYII=",
   "jobs":[
      {
         "_id":"62a4f2f6bb3ff13b2e33bf37",
         "title":"Junior Software Engineer - Full Stack",
         "type":"Full Time",
         "location":"Henrietta, NY"
      },
      {
         "_id":"62a4f311bb3ff13b2e33bf3d",
         "title":"Software Engineer Intern - Full Stack",
         "type":"Internship",
         "location":"Henrietta, NY"
      }
   ]
}
```

## POST /

```typescript
companyRoutes.post("/", async (req: Request, res: Response): Promise<any> => {
    const { name, headquarters, website, logo } = req.body;

    if (!name || !headquarters || !website || !logo) {
      return res.status(400).send("Missing required fields");
    }

    try {
      const company = await CompanyModel.findOne({
        name,
        headquarters,
        website,
        logo,
      }).exec();

      if (company) return res.status(409).send("Company already exists");

      const newCompany = new CompanyModel({
        name,
        headquarters,
        website,
        logo,
      });

      await newCompany.save();
      return res.status(201).send("Company created");
    } catch (err) {
      return res.status(500).send(err);
    }
  }
);
```

This route equates to `/api/v1/company/` and serves to create a company in the database. It requires a few parameters: name, headquarters, website, and logo for successfully creating a new model. It will check for all requirements, then checks that the company doesn't currently exist in the database before attempting to make the new company. Provided all succeeds it will return a success message to the user.

## PATCH /:id

```typescript
companyRoutes.patch("/:id", (req: Request, res: Response): any => {
  const { id } = req.params;

  const { name, headquarters, website, logo } = req.body;

  if (!name && !headquarters && !website && !logo) {
    return res.status(400).send("Missing required fields");
  }

  return CompanyModel.findOneAndUpdate(
    { _id: id },
    { $set: { name, headquarters, website, logo } },
    (err: CallbackError): any => {
      if (err) {
        return res.status(500).send(err);
      }

      return res.status(200).send("Company updated");
    }
  );
});
```

This route equates to `/api/v1/company/:id` and serves to update details about a company in the database. It requires at least on of the original parmaters: name, headquarters, website, or logo for successfully updating the company. Provided one of the parameters exists, it will update the company in the database and return a success message to the user.

## DELETE /:id

```typescript
companyRoutes.delete("/:id", (req: Request, res: Response): any => {
  const { id } = req.params;

  return CompanyModel.findOneAndDelete(
    { _id: id },
    (err: CallbackError): any => {
      if (err) {
        return res.status(500).send(err);
      }

      return res.status(200).send("Company deleted");
    }
  );
});
```

This route equates to `/api/v1/company/:id` and serves to remove a company from the database. Provided the id exists it will find and delete the document before returning a success message.