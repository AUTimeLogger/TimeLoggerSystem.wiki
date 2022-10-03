# Kickoff

Separate repositories for each project

## Dictionary

- User:
- Admin:
- Project:
- Work unit:
- Work hours:
- Authentication:
- Backend:
- Frontend:
- Report:
- Department:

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
