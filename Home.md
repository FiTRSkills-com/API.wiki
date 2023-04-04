openapi: 3.0.3
info:
  title: FITR Skills API
  description: API for FITR Skills
  version: 1.0.1
servers:
  - url: http://localhost:3000
paths:
  /login:
    post:
      tags:
        - Authentication
      summary: Login or create a candidate
      description: Logs in a candidate, creates a new candidate if they don't exist, and returns the candidate object if they do.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                authID:
                  type: string
      responses:
        '200':
          description: Successful login or candidate creation
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Candidate'
        '400':
          description: Request not formatted correctly
        '500':
          description: Internal server error
  /logout:
    delete:
      tags:
        - Authentication
      summary: Log out a candidate
      description: Logs out a candidate by their AuthID
      parameters:
        - name: authID
          in: query
          description: The AuthID of the candidate
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successfully logged out
        '400':
          description: Request not formatted correctly
        '500':
          description: Internal server error
  /candidates:
    get:
      tags:
        - Candidates
      summary: Get a user
      description: Retrieves a user by their ID
      security:
        - BearerAuth: []
      responses:
        '200':
          description: Successfully retrieved user
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Candidate'
        '500':
          description: Internal server error
  /candidates/patchProfile:
    patch:
      tags:
        - Candidates
      summary: Update a user's profile
      description: Updates the user's profile with the provided data
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                candidate:
                  $ref: '#/components/schemas/Candidate'
      responses:
        '200':
          description: Successfully updated user profile
        '400':
          description: No candidate provided
        '500':
          description: Internal server error
  /candidates/patchSkills:
    patch:
      tags:
        - Candidates
      summary: Update a user's skills
      description: Updates the user's skills with the provided data
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                skills:
                  type: array
                  items:
                    type: string
                    format: ObjectId
      responses:
        '200':
          description: Successfully updated user skills
        '400':
          description: No skills provided
        '500':
          description: Internal server error
  /chats:
    post:
      tags:
        - Chats
      summary: Create a new chat for a match
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                match:
                  type: string
                  example: "60b4f4df19e4d742606d2b4a"
      responses:
        201:
          description: New chat created
        400:
          description: Missing required fields
        409:
          description: Chat already exists
        500:
          description: Internal server error
  /chats/{chatId}:
    delete:
      tags:
        - Chats
      summary: Delete a chat
      parameters:
        - in: path
          name: chatId
          schema:
            type: string
          required: true
      responses:
        200:
          description: Chat deleted successfully
        404:
          description: Chat not found
        500:
          description: Internal server error
  /chats/{chatId}/messages:
    get:
      tags:
        - Chats
      summary: Get messages in a chat with pagination
      parameters:
        - in: path
          name: chatId
          schema:
            type: string
          required: true
        - in: query
          name: page
          schema:
            type: integer
            default: 1
        - in: query
          name: limit
          schema:
            type: integer
            default: 10
      responses:
        200:
          description: Messages retrieved successfully
        404:
          description: Chat not found
        500:
          description: Internal server error
    post:
      tags:
        - Chats
      summary: Send a message to a chat
      parameters:
        - in: path
          name: chatId
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                content:
                  type: string
                  example: "Hello, how are you?"
                whoSent:
                  type: string
                  example: "employer"
      responses:
        200:
          description: Message sent successfully
        400:
          description: Message content or sender information is required
        404:
          description: Chat not found
        500:
          description: Internal server error
  /chats/{chatId}/silence:
    put:
      tags:
        - Chats
      summary: Update employerSilence and candidateSilence in a chat
      parameters:
        - in: path
          name: chatId
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                employerSilence:
                  type: boolean
                candidateSilence:
                  type: boolean
      responses:
        200:
          description: Chat updated successfully
        400:
          description: At least one silence parameter is required
        404:
          description: Chat not found
        500:
          description: Internal server error
  /companies:
    get:
      tags:
        - Companies
      summary: Get all companies
      responses:
        200:
          description: Companies retrieved successfully
        500:
          description: Internal server error
    post:
      tags:
        - Companies
      summary: Create a company
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                headquarters:
                  type: string
                website:
                  type: string
                logo:
                  type: string
      responses:
        201:
          description: Company created
        400:
          description: Missing required fields
        409:
          description: Company already exists
        500:
          description: Internal server error
  /companies/{id}:
    get:
      tags:
        - Companies
      summary: Get a company by ID
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        200:
          description: Company retrieved successfully
        500:
          description: Internal server error
    patch:
      tags:
        - Companies
      summary: Update a company by ID
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                headquarters:
                  type: string
                website:
                  type: string
                logo:
                  type: string
      responses:
        200:
          description: Company updated
        400:
          description: Missing required fields
        500:
          description: Internal server error
    delete:
      tags:
        - Companies
      summary: Delete a company by ID
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        200:
          description: Company deleted
        500:
          description: Internal server error
  /employers:
    get:
      tags:
        - Employers
      summary: Get all employers
      responses:
        200:
          description: Employers retrieved successfully
        500:
          description: Internal server error
    post:
      tags:
        - Employers
      summary: Create an employer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                profile:
                  type: string
                company:
                  type: string
                authID:
                  type: string
      responses:
        201:
          description: Employer created
        400:
          description: Missing required fields
        409:
          description: Employer already exists
        500:
          description: Internal server error
  /employers/{id}:
    get:
      tags:
        - Employers
      summary: Get an employer by ID
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        200:
          description: Employer retrieved successfully
        500:
          description: Internal server error
    patch:
      tags:
        - Employers
      summary: Update an employer by ID
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                company:
                  type: string
                profile:
                  type: string
      responses:
        200:
          description: Employer updated
        400:
          description: Missing required fields
        500:
          description: Internal server error
    delete:
      tags:
        - Employers
      summary: Delete an employer by ID
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        200:
          description: Employer deleted
        500:
          description: Internal server error
  /interviews/{id}:
    get:
      tags:
        - Interviews
      summary: Get interview details by ID
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        200:
          description: Interview retrieved successfully
        500:
          description: Internal server error
    post:
      tags:
        - Interviews
      summary: Create an interview
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                interviewDate:
                  type: string
      responses:
        201:
          description: Interview created
        400:
          description: Missing required fields
        500:
          description: Internal server error
    delete:
      tags:
        - Interviews
      summary: Delete an interview
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        200:
          description: Interview deleted successfully
        500:
          description: Internal server error
  /interviews/join/{id}:
    get:
      tags:
        - Interviews
      summary: Join an interview room
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        200:
          description: Successfully joined the interview room
        500:
          description: Internal server error
  /interviews/join/{sid}/{username}:
    get:
      tags:
        - Interviews
      summary: Join an interview room with a specific user
      parameters:
        - in: path
          name: sid
          schema:
            type: string
          required: true
        - in: path
          name: username
          schema:
            type: string
          required: true
      responses:
        200:
          description: Successfully joined the interview room with user
        500:
          description: Internal server error
  /jobs/{page}:
    get:
      summary: Get all jobs
      tags:
        - Jobs
      parameters:
        - name: page
          in: path
          description: Page number
          required: true
          schema:
            type: integer
      responses:
        200:
          description: List of jobs
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Job'
        500:
          description: Error retrieving jobs
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  /jobs/{id}:
    get:
      summary: Get a job by ID
      tags:
        - Jobs
      parameters:
        - name: id
          in: path
          description: Job ID
          required: true
          schema:
            type: string
      responses:
        200:
          description: Job details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Job'
        500:
          description: Error retrieving job
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    patch:
      summary: Update a job by ID
      tags:
        - Jobs
      parameters:
        - name: id
          in: path
          description: Job ID
          required: true
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Job'
      responses:
        200:
          description: Job updated
          content:
            application/json:
              schema:
                type: string
        400:
          description: Missing required fields
          content:
            application/json:
              schema:
                type: string
        500:
          description: Error updating job
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    delete:
      summary: Delete a job by ID
      tags:
        - Jobs
      parameters:
        - name: id
          in: path
          description: Job ID
          required: true
          schema:
            type: string
      responses:
        200:
          description: Job deleted
          content:
            application/json:
              schema:
                type: string
        500:
          description: Error deleting job
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  /jobs:
    post:
      summary: Create a job
      tags:
        - Jobs
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Job'
      responses:
        201:
          description: Job created
          content:
            application/json:
              schema:
                type: string
        400:
          description: Missing required fields
          content:
            application/json:
              schema:
                type: string
        409:
          description: Job already exists
          content:
            application/json:
              schema:
                type: string
        500:
          description: Error creating job
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  /location:
    get:
      tags:
        - Locations
      summary: Geocode an address and return its latitude and longitude
      description: >
        This route takes an address as a query parameter and returns
        the corresponding latitude and longitude using Mapbox API.
      operationId: getLocation
      parameters:
        - in: query
          name: address
          required: true
          description: The address to geocode
          schema:
            type: string
      responses:
        '200':
          description: Successful operation
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GeoCoordinates'
        '400':
          description: Bad request - Address is required or Invalid address
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Internal server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
  /match/id/{id}:
    get:
      summary: Get match by ID
      tags:
        - Match
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
          description: Match ID
      responses:
        '200':
          description: Match found
        '500':
          description: Internal server error

  /match/candidate:
    get:
      summary: Get candidate's matches
      tags:
        - Match
      responses:
        '200':
          description: Matches found
        '500':
          description: Internal server error

  /match/createMatch:
    post:
      summary: Create a new match for candidate
      tags:
        - Match
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                jobID:
                  type: string
      responses:
        '200':
          description: Match successfully created
        '400':
          description: Error with input data
        '500':
          description: Internal server error

  /match/{id}:
    patch:
      summary: Update match by id
      tags:
        - Match
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
          description: Match ID
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  type: string
                timeslots:
                  type: array
                  items:
                    type: string
      responses:
        '200':
          description: Interview updated
        '400':
          description: Missing required fields
        '500':
          description: Internal server error
  /skills/{searchBy}/{searchTerm}/{page}:
    get:
      summary: Get all skills with pagination
      tags:
        - Skills
      parameters:
        - in: path
          name: searchBy
          schema:
            type: string
          required: true
          description: Search by skill or category
        - in: path
          name: searchTerm
          schema:
            type: string
          required: true
          description: Search term
        - in: path
          name: page
          schema:
            type: integer
          required: true
          description: Page number
      responses:
        '200':
          description: Skills found
        '500':
          description: Internal server error

  /skills/{name}:
    get:
      summary: Get a single skill by name
      tags:
        - Skills
      parameters:
        - in: path
          name: name
          schema:
            type: string
          required: true
          description: Skill name
      responses:
        '200':
          description: Skill found
        '500':
          description: Internal server error

  /skills/:
    post:
      summary: Create new skill
      tags:
        - Skills
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                skill:
                  type: string
                similarSkills:
                  type: array
                  items:
                    type: string
      responses:
        '201':
          description: Skill created
        '400':
          description: Missing required fields
        '409':
          description: Skill already exists
        '500':
          description: Internal server error
components:
  schemas:
    Candidate:
      type: object
      properties:
        _id:
          type: string
          format: ObjectId
        authID:
          type: string
        dateCreated:
          type: string
          format: date-time
        accessToken:
          type: string
        skills:
          type: array
          items:
            type: string
            format: ObjectId
    Job:
      type: object
      properties:
        _id:
          type: string
        title:
          type: string
        description:
          type: string
        isCompanyListing:
          type: boolean
        employer:
          $ref: '#/components/schemas/Employer'
        type:
          type: string
        length:
          type: string
        location:
          type: string
        isRemote:
          type: boolean
        willSponsor:
          type: boolean
        salary:
          type: number
        matchThreshold:
          type: number
        jobSkills:
          type: array
          items:
            $ref: '#/components/schemas/JobSkill'
        benefits:
          type: array
          items:
            type: string
        matches:
          type: array
          items:
            type: string
    JobSkill:
      type: object
      properties:
        skill:
          $ref: '#/components/schemas/Skill'
    Skill:
      type: object
      properties:
        _id:
          type: string
        name:
          type: string
    Employer:
      type: object
      properties:
        _id:
          type: string
        name:
          type: string
    Error:
      type: object
      properties:
        message:
          type: string
    GeoCoordinates:
      type: object
      properties:
        latitude:
          type: number
          format: double
        longitude:
          type: number
          format: double
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer

# API Overview

This documentation will hopefully help you understand all this code and testing that is in place so that continuing work on the project will be easy and painless. We have broken this wiki up into multiple sections to split up each route and their related functions

## API Breakdown

- [Index](https://github.com/FiTRSkills-com/API/wiki/Index)
- [Middleware](https://github.com/FiTRSkills-com/API/wiki/Middleware)
- [Routes](https://github.com/FiTRSkills-com/API/wiki/Routes)
- [Models](https://github.com/FiTRSkills-com/API/wiki/Models)
- [Tests](https://github.com/FiTRSkills-com/API/wiki/Tests)
- [Types](https://github.com/FiTRSkills-com/API/wiki/Types)
