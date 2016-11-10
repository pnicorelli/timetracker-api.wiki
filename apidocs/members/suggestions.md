## [API DOCS](../../Home.md) >> Suggestions from Members


What people suggest to you

#### RESOURCE

- Endpoint: `/v1/members/suggestions`
- Methods : **POST**
- Auth    : **member_token**

-------------------------


#### POST

Create a new suggestion

###### PARAMETERS

Name       | 	Type  |	Required 	| Description
-----------|--------|------------|----------------
message    | String | yes        | the body message



###### RESPONSE

Code | Payload
-----|-------------------
201  | { "timesheet": Object}


#### EXAMPLE

```
#!/bin/bash
#####################################
######### SUBMIT SUGGESTION #########
curl -v -H "Content-Type: application/json" -H "Authorization: Token M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG" -X POST "https://timetracker-catenae.rhcloud.com/v1/members/suggestions" -d '{"message": "Your app does not work on my very very very old rotary dial telephone"}'

## HTTP/1.1 201 Created
## {
##  "message":"thank you"
## }
```
