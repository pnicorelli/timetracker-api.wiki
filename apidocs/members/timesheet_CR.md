## [API DOCS](../../Home.md) >> Members Timesheet


People you are tracking time

#### RESOURCE

- Endpoint: `/v1/members/timesheet`
- Methods : **GET**, **POST**
- Auth    : **member_token**

-------------------------

#### GET

List your timesheet

###### PARAMETERS

- [Paging parameters](../common/paging.md)

###### RESPONSE

- [Paging response](../common/paging.md#response)


#### EXAMPLE

```
#!/bin/bash
#################################
######### GET TIMESHEET #########
curl -v -H "Content-Type: application/json" -H "Authorization: Token M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG" -X GET "https://timetracker-catenae.rhcloud.com/v1/members/timesheet"


## HTTP/1.1 200 OK
## {
##    "data" : [
##       {
##          "status" : "started",
##          "from" : "2016-08-07T14:27:03.175Z",
##          "duration" : 0,
##          "_id" : "57a74537c097e3b37d256bc1",
##          "to" : null
##       },
##       {
##          "from" : "2016-08-07T14:27:06.540Z",
##          "duration" : 22.031,
##          "status" : "closed",
##          "to" : "2016-08-07T14:27:28.571Z",
##          "_id" : "57a7453ac097e3b37d256bc2"
##       }
##    ],
##    "perPage" : 20,
##    "total" : 2,
##    "page" : 1
## }
```

----------------------



#### POST

Create a new timesheet

###### PARAMETERS


###### RESPONSE

Code | Payload
-----|-------------------
201  | { "timesheet": Object}


#### EXAMPLE

```
#!/bin/bash
####################################
######### CREATE TIMESHEET #########
curl -v -H "Content-Type: application/json" -H "Authorization: Token M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG" -X POST "https://timetracker-catenae.rhcloud.com/v1/members/timesheet"

## HTTP/1.1 201 Created
## {
##   "timesheet": {
##     "_id": "57a748526294b49ea22297a4",
##     "from": "2016-08-07T14:40:18.700Z",
##     "to": null,
##     "status": "started"
##   }
## }
```
