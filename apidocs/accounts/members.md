## [API DOCS](../../Home.md) >> Account Members


People you are tracking time

#### RESOURCE

- Endpoint: `/v1/accounts/members`
- Methods : **GET**, **POST**
- Auth    : **user_token**

-------------------------

#### GET

List your members

###### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
username   | string | yes | the username for login
password   | string | yes | the password for login

- [Paging parameters](../common/paging.md)

###### RESPONSE

- [Paging response](../common/paging.md#response)


#### EXAMPLE

```
#!/bin/bash
###############################
######### GET MEMBERS #########
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer aXGfPgsqQIlb7tBeIs2GgUELas1UUazx" -X GET "https://timetracker-catenae.rhcloud.com/v1/accounts/members"


## HTTP/1.1 200 OK
## {
##   "data": [
##     {
##       "_id": "57a49a1805913e4f06b3d22b",
##       "labels": [],
##       "email": "a.adler@shrink.it",
##       "last": "Alfred",
##       "first": "Adler"
##     }
##   ],
##   "total": 1,
##   "page": 1,
##   "perPage": 20
## }
```

----------------------



#### POST

Create a new member

###### PARAMETERS

Name       | 	Type  |	Required   | Description
-----------|------- |------------|----------------
member     | Object | yes        | the member entity


###### RESPONSE

Code | Payload
-----|-------------------
201  | { "member": Object}


#### EXAMPLE

```
#!/bin/bash
#################################
######### CREATE MEMBER #########
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer aXGfPgsqQIlb7tBeIs2GgUELas1UUazx" -X POST "https://timetracker-catenae.rhcloud.com/v1/accounts/members" -d '{ "member": {"first": "Carl Gustav", "last": "Jung", "email": "cgj@"}}'

## HTTP/1.1 201 Created
## {
##   "member": {
##     "_id": "57a49b5105913e4f06b3d22c",
##     "email": "cgj@shrink.it",
##     "first": "Carl Gustav",
##     "last": "Jung"
##   }
## }
```
