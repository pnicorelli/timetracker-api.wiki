## [API DOCS](../../Home.md) >> Member Login




Get a new member token



#### RESOURCE

- Endpoint: `/v1/members/login/password`
- Methods : **POST**
- Auth    : **none**


#### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
password   | string | yes | the password for login

#### RESPONSE

Code | Payload
-----|-------------------
201  | { "token": string}


#### EXAMPLE

```
#!/bin/bash
curl -v -H "Content-Type: application/json" -X POST "https://timetracker-catenae.rhcloud.com/v1/members/login/password" -d '{"password": "yBqKOpUz6KK8WTJ93IeL9UeznHz8HncL"}'

## HTTP/1.1 201 Created
## {
##  "token":"M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG"
## }
```
