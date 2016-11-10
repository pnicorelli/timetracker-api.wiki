## [API DOCS](../../Home.md) >> Members Timesheet Afterwards


People you are tracking time

#### RESOURCE

- Endpoint: `/v1/members/afterwards`
- Methods : **POST**
- Auth    : **member_token**

-------------------------


#### POST

Create a new timesheet on a past time. The status of the job is set to `afterwards`

###### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
from       | Date  | yes        | the start datetime
to         | Date  | yes        | the end datetime


###### RESPONSE

Code | Payload
-----|-------------------
201  | { "timesheet": Object}


#### EXAMPLE

```
#!/bin/bash
####################################
######### CREATE TIMESHEET #########
curl -v -H "Content-Type: application/json" -H "Authorization: Token M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG" -X POST "https://timetracker-catenae.rhcloud.com/v1/members/afterwards" -d '{"from": "2016-08-21T10:00:00Z", "to":"2016-08-21T12:00:00Z"}'

## HTTP/1.1 201 Created
## {
##   "timesheet": {
##     "_id": "57bb13d75ba831546e78a1e3",
##     "from": "2016-08-21T10:00:00.000Z",
##     "to": "2016-08-21T12:00:00.000Z",
##     "duration": 7200,
##     "status": "afterwards"
##   }
## }
```
