## [API DOCS](../../Home.md) >> Member Profile




Get member profile



#### RESOURCE

- Endpoint: `/v1/members/profile`
- Methods : **GET**
- Auth    : **member_token**


#### PARAMETERS

none

#### RESPONSE

Code | Payload
-----|-------------------
201  | { "profile": Object}


#### EXAMPLE

```
#!/bin/bash
curl -v -H "Content-Type: application/json" -H "Authorization: Token M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG" -X GET "https://timetracker-catenae.rhcloud.com/v1/members/profile"

## HTTP/1.1 200 OK
## {
##   "profile": {
##     "first": "Sigmundo",
##     "last": "Freud",
##     "email": "something@granma.it"
##   }
## }
```
