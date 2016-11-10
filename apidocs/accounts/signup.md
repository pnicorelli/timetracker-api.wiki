## [API DOCS](../../Home.md) >> Account Signup


Register a new user

#### RESOURCE

- Endpoint: `/v1/accounts/signup`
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
curl -v -H "Content-Type: application/json" -X POST "https://timetracker-catenae.rhcloud.com/v1/accounts/signup" -d '{"username": "p.nicorelli@gmail.com", "password": "succede"}'

## HTTP/1.1 201 Created
## {
##  "token":"ylnvuhgdb3g7475je97ssv3e6cfola21aoo4wmhw"
## }
```
