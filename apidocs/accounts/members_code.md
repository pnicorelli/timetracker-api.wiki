## [API DOCS](../../Home.md) >> Account Member Code




#### RESOURCE

- Endpoint: `/v1/accounts/members/:memberId/code`
- Methods : **POST**
- Auth    : **user_token**

-------------------------

#### POST

Create an ephemeral 5 digits code for the member login

###### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
memberId   | string | yes | the memberId


###### RESPONSE

Code | Payload                             | Description
-----|-------------------------------------|
200  | { "code": number, "last": number}   | `code` is the ephemeral password, `last` is the duration (in seconds)



#### EXAMPLE

```
#!/bin/bash
######################################
######### CREATE MEMBER CODE #########
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer aXGfPgsqQIlb7tBeIs2GgUELas1UUazx" -X POST "https://timetracker-catenae.rhcloud.com/v1/accounts/members/57a49a1805913e4f06b3d22b/code"


## HTTP/1.1 201 Created
## {
##  "code":"21765","last":900
## }
```
