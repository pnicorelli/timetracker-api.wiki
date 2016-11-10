## [API DOCS](../../Home.md) >> Account Login


Get a new user token



#### RESOURCE

- Endpoint: `/v1/accounts/login`
- Methods : **POST**
- Auth    : **none**


#### PARAMETERS

Name       | 	Type |	Required 	| Description
-----------|-------|------------|----------------
username   | string | yes | the username for login
password   | string | yes | the password for login

#### RESPONSE

Code | Payload
-----|-------------------
201  | { "token": string}


#### EXAMPLE

```
#!/bin/bash
curl -v -H "Content-Type: application/json" -X POST "https://timetracker-catenae.rhcloud.com/v1/accounts/login" -d '{"username": "p.nicorelli@gmail.com", "password": "succede"}'

## HTTP/1.1 201 Created
## {
##  "token":"3811ibgmryly3k60yo9803cf6ssq2uaudnqu2u22"
## }
```
