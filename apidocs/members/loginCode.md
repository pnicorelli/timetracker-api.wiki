## [API DOCS](../../Home.md) >> Member Login with Code




Get a new member token



#### RESOURCE

- Endpoint: `/v1/members/login/code`
- Methods : **POST**
- Auth    : **none**


#### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
code   | string | yes | the code for login

#### RESPONSE

Code | Payload
-----|-------------------
201  | { "token": string}


#### EXAMPLE

```
#!/bin/bash
curl -v -H "Content-Type: application/json" -X POST "https://timetracker-catenae.rhcloud.com/v1/members/login/code" -d '{"code": "12345"}'

## HTTP/1.1 201 Created
## {
##  "token":"M8wXn3XBgPHBVhYzfO0HdDOu2meHEBwG"
## }
```
