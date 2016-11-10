## [API DOCS](../../Home.md) >> Member Timesheet Operations




#### RESOURCE

- Endpoint: `/v1/members/timesheet/:timesheetId`
- Methods : **GET**, **PUT**, **DELETE**
- Auth    : **member_token**

-------------------------

#### GET

Read Member

###### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
timesheetId   | string | yes | the timesheetId


###### RESPONSE

Code | Payload
-----|----------------------
200  | { "timesheet": Object}



#### EXAMPLE

```
#!/bin/bash
##############################
######### GET MEMBER #########
curl -v -H "Content-Type: application/json" -H "Authorization: Token M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG" -X GET "https://timetracker-catenae.rhcloud.com/v1/members/timesheet/57a748526294b49ea22297a4"

## HTTP/1.1 200 OK
## {
##    "timesheet" : {
##       "duration" : -1,
##       "to" : null,
##       "from" : "2016-08-07T14:40:18.700Z",
##       "_id" : "57a748526294b49ea22297a4",
##       "createdAt" : "2016-08-07T14:40:18.700Z",
##       "status" : "started"
##    }
## }
```

----------------------



#### PUT

Close a timesheet

###### PARAMETERS

Name          | 	Type |	Required 	| Description
--------------|--------|------------|----------------
timesheetId   | string | yes        | the timesheetId
to            | Date   | no         | the end date if different from `now`


###### RESPONSE

Code | Payload
-----|-------------------
200  | { "timesheet": Object}


#### EXAMPLE

```
#!/bin/bash
#####################################
######### CLOSE A TIMESHEET #########
curl -v -H "Content-Type: application/json" -H "Authorization: Token M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG" -X PUT "https://timetracker-catenae.rhcloud.com/v1/members/timesheet/57a748526294b49ea22297a4"

## HTTP/1.1 200 OK
## {
##   "timesheet": {
##     "_id": "57a748526294b49ea22297a4",
##     "from": "2016-08-07T14:40:18.700Z",
##     "to": "2016-08-07T14:44:39.471Z",
##     "duration": 260,
##     "status": "closed"
##   }
## }
```





----------------------



#### DELETE

Delete a timesheet

###### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
timesheetId   | string | yes | the timesheetId


###### RESPONSE

Code | Payload
-----|-------------------
204  | empty


#### EXAMPLE

```
#!/bin/bash
###################################
######### DELETE A MEMBER #########
curl -v -H "Content-Type: application/json" -H "Authorization: Token M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG" -X DELETE "https://timetracker-catenae.rhcloud.com/v1/members/timesheet/57a748526294b49ea22297a4"

## HTTP/1.1 204 No Content
```
