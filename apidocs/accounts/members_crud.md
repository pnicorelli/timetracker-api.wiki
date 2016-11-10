## [API DOCS](../../Home.md) >> Account Member Operations




#### RESOURCE

- Endpoint: `/v1/accounts/members/:memberId`
- Methods : **GET**, **PUT**, **DELETE**
- Auth    : **user_token**

-------------------------

#### GET

Read Member

###### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
memberId   | string | yes | the memberId


###### RESPONSE

Code | Payload
-----|----------------------
200  | { "member": Object}



#### EXAMPLE

```
#!/bin/bash
##############################
######### GET MEMBER #########
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer aXGfPgsqQIlb7tBeIs2GgUELas1UUazx" -X GET "https://timetracker-catenae.rhcloud.com/v1/accounts/members/57a49b5105913e4f06b3d22c"

## HTTP/1.1 200 OK
## {
##   "member": {
##     "_id": "57a49b5105913e4f06b3d22c",
##     "password": "Krs6IHZGgeCe7IeRg5hMmnvreT1ZKT33",
##     "labels": [],
##     "email": "cgj@shrink.it",
##     "last": "Jung",
##     "first": "Carl Gustav"
##   }
## }
```

----------------------



#### PUT

Update a member

###### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
memberId   | string | yes | the memberId


###### RESPONSE

Code | Payload
-----|-------------------
200  | { "member": Object}


#### EXAMPLE

```
#!/bin/bash
###################################
######### UPDATE A MEMBER #########
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer aXGfPgsqQIlb7tBeIs2GgUELas1UUazx" -X PUT "https://timetracker-catenae.rhcloud.com/v1/accounts/members/57a49b5105913e4f06b3d22c" -d '{ "member": {"first": "Sigmund"}}'

## HTTP/1.1 200 OK
## {
##   "member": {
##     "_id": "57a49b5105913e4f06b3d22c",
##     "password": "Krs6IHZGgeCe7IeRg5hMmnvreT1ZKT33",
##     "labels": [],
##     "email": "cgj@shrink.it",
##     "last": "Jung",
##     "first": "Sigmund"
##   }
## }
```





----------------------



#### DELETE

Delete a member

###### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
memberId   | string | yes | the memberId


###### RESPONSE

Code | Payload
-----|-------------------
204  | empty


#### EXAMPLE

```
#!/bin/bash
###################################
######### DELETE A MEMBER #########
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer aXGfPgsqQIlb7tBeIs2GgUELas1UUazx" -X DELETE "https://timetracker-catenae.rhcloud.com/v1/accounts/members/57a49b5105913e4f06b3d22c"

## HTTP/1.1 204 No Content
```
