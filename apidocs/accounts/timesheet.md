## [API DOCS](../../Home.md) >> Account Timesheets


Timesheets from your members

#### RESOURCE

- Endpoint: `/v1/accounts/timesheet`
- Methods : **GET**
- Auth    : **user_token**

-------------------------

#### GET

List your Timesheets

###### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
withMembers   | string | yes | the username for login
from   | string | yes | the password for login
to   | string | yes | the password for login
memberId   | string | yes | the password for login
status   | string | yes | the password for login

- [Paging parameters](../common/paging.md)

###### RESPONSE

- [Paging response](../common/paging.md#response)


#### EXAMPLE

```
#!/bin/bash
#################################
######### GET TIMESHEET #########
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer aXGfPgsqQIlb7tBeIs2GgUELas1UUazx" -X GET "https://timetracker-catenae.rhcloud.com/v1/accounts/timesheet?withMembers=true&from=2016-08-22"


## HTTP/1.1 200 OK
## {
##   "data": [
##     {
##       "_id": "57bb09f15ba831546e78a1e0",
##       "status": "started",
##       "memberId": {
##         "_id": "57a49a1805913e4f06b3d22b",
##         "email": "freaud@psyco.org",
##         "last": "Sigmund",
##         "first": "Freud"
##       },
##       "duration": -1,
##       "to": null,
##       "from": "2016-08-22T14:19:29.490Z"
##     },
##     {
##       "_id": "57bb07bb5ba831546e78a1dd",
##       "status": "closed",
##       "memberId": {
##         "_id": "57a4baa1795acda22f0112a9",
##         "email": "adler@psyco.org",
##         "last": "Adler",
##         "first": "Alfred"
##       },
##       "duration": 198,
##       "to": "2016-08-22T14:13:22.873Z",
##       "from": "2016-08-22T14:10:03.906Z"
##     }
##   ],
##   "total": 2,
##   "page": 1,
##   "perPage": 20
## }
```
