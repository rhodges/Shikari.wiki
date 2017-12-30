## User (django.contrib.auth.models.User)
- Name
- Password
- Group (django)

## Person
- Name
- Organization (FK)
- User(FK, optional)
- Job Title
- Job Class
- Email
- Phone
- Notes

## Organization
- Home Organization (boolean)
- Name
- Website
- Notes
- Organization (allows for Collaborations)

## Project
- Name
- Start Date
- End Date
- ~~Budget (Total)~~ (see Funding)
- Probability
- Organization (FK)
- Notes

## Funding Type
- Name (most likely just 'Grant' and 'Contract')
- Notes

## Funding
- Organization (FK)
- Amount
- Start Date
- End Date
- Type (FK)
- Status (% chance, 100 for accepted)
- Billing Code
- Notes

## Task
- Funding (FK)
- Billing Subcode
- Start Date
- End Date
- Notes

## Role
- Name
- Project (FK)
- ~~Users (M2M)~~ (track through reported hours?)
- Billing Rate ($/hr)
- Budgeted Hours ()
- Notes

## Reported Hours (Hours Meta Model)
- Person (FK)
- Role (FK)
- Hours
- Date
- Milestone (FK)
- Notes

## Proposed Hours (Hours Meta Model)
- Person (FK, optional)
- Role (FK)
- Hours
- Date
- Milestone (FK)
- Notes

## Milestone Type
- Type (things like 'Management', 'development', 'design', 'testing'... this may not be helpful)

## Milestone
- Task (FK)
- Start Date
- End Date
- Name
- Description
- Type (FK)
- Color (for Gantt Charts)

## Budget Plan (calculated?)