# API DOCS


### Accounts

ENDPOINT                                         | Description
-------------------------------------------------|---------------------------
[/v1/accounts/signup](apidocs/accounts/signup.md)| Create a new account
[/v1/accounts/login](apidocs/accounts/login.md)  | Create a new token
[/v1/accounts/profile](apidocs/accounts/profile.md)  | Create a new token
[/v1/accounts/delete](apidocs/accounts/delete.md)  | Remove an account
[/v1/accounts/members](apidocs/accounts/members.md)| Create and List members
[/v1/accounts/members/:memberId](apidocs/accounts/members_crud.md)| Member Operations
[/v1/accounts/members/:memberId/code](apidocs/accounts/members_code.md)| Create a ephemeral access code for a member
[/v1/accounts/timesheet](apidocs/accounts/timesheet.md)| List members Timesheet



### Members

ENDPOINT                                         | Description
-------------------------------------------------|---------------------------
[/v1/members/login/password](apidocs/members/login.md)| Create a new token with password
[/v1/members/login/code](apidocs/members/loginCode.md)| Create a new token with code
[/v1/members/profile](apidocs/members/profile.md)  | Get member profile
[/v1/members/timesheet](apidocs/members/timesheet_CR.md)  | Create and List Timesheet
[/v1/members/timesheet/:timesheetId](apidocs/members/timesheet_RUD.md)  | Timesheet operations
[/v1/members/afterwards](apidocs/members/afterwards.md)  | Timesheet afterwards operations
[/v1/members/suggestions](apidocs/members/suggestions.md)  | Suggestions from members
