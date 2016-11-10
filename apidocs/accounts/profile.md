## [API DOCS](../../Home.md) >> Member Profile




Get member profile



#### RESOURCE

- Endpoint: `/v1/accounts/profile`
- Methods : **GET**
- Auth    : **user_token**


#### PARAMETERS

none

#### RESPONSE

Code | Payload
-----|-------------------
201  | { "user": Object}


#### EXAMPLE

```
#!/bin/bash
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG" -X GET "https://timetracker-catenae.rhcloud.com/v1/accounts/profile"

## HTTP/1.1 200 OK
## {
##   "profile": {
##     "_id": "57a499de05913e4f06b3d228",
##     "username": "cgj@shrink.it"
##   }
## }
```
