# Kickoff

Define the initial requirements and parameters of the Time Logger System.

## Dictionary

- **User**: The person that will use the project's product and services.
- **Admin**: Special User who organises the projects by creating new ones and assigning Users to them.
- **Project**: Planned work which is done by a specific group of people.
- **Work Unit**: A unit of work recorded on a Project by a User.
- **Work hours**: Synonym for Work Unit.
- **Logged hours**: Synonym for Work Unit.
- **Authentication**: The process or action of verifying the identity of a user or a process.
- **Backend**: Part of the system that is not directly accessed by the User, responsible for authentication and data manipulation.
- **Frontend**: Part of the system that is directly accessed by the User. On the Frontend, Users can log their working ours and Admins can query the worked hours for each project.
- **Report**: An account given of a particular matter, in the scope of this system it refers to the list of hours worked by Users on a given Project.
- **Department**: A division of a larger organisation, dealing with a specific area of activity.

## Requirements

- Projects can only be created by Admin users.
- Users can only see their assigned Projects.
- Users can be assigned multiple Projects.
- Export table details as `.csv` (that can be imported to Excel ?).
- New users can only be added by Admin users.
- Unknown users cannot registrate.

## Endpoints

- `/api/me`
- `/api/users`
- `/api/users/:id`
- `/api/projects`
- `/api/projects/:id`
- `/api/work-hours`
  - queries: userId, projectId
  - body: `WorkUnit`
- `/api/report`

## Entities

User

| userId | username | firstName | lastName | email  | department |
| ------ | -------- | --------- | -------- | ------ | ---------- |
| UUID   | String   | String    | String   | String | UUID       |

Department

| departmentId | departmentName | departmentDirector |
| ------------ | -------------- | ------------------ |
| UUDI         | String         | UUID               |

Project

| projectId | projectName |
| --------- | ----------- |
| UUID      | String      |

ProjectToUser

| projectId | userId |
| --------- | ------ |
| UUID      | UUID   |

WorkUnit

| projectId | userId | startTime | endTime  | duration          | comment | workDate |
| --------- | ------ | --------- | -------- | ----------------- | ------- | -------- |
| UUID      | String | DateTime  | DateTime | Integer (minutes) | String  | DateTime |

```json
{
  "userName": "",
  "firstName": "",
  "lastName": "",
  "email": "",
  "isAdmin": true
}
```

## Meeting notes

Separate repositories for each project

Authentication:

- https://docs.duendesoftware.com/identityserver/v5/quickstarts/5_aspnetid/
- https://auth0.com/

Deployment

- BE:
  - Azure Function
- FE:
  - React

No registration
Login-logout
Admin can create new users

Servers sends `token`
