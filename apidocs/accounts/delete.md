## [API DOCS](../../Home.md) >> Account Delete

Delete an account

#### RESOURCE

- Endpoint: `/v1/accounts/delete`
- Methods : **DELETE**
- Auth    : **user_token**


###### PARAMETERS

none

#### RESPONSE

Code | Payload
-----|-------------------
204  | empty


#### EXAMPLE

```
#!/bin/bash
curl -v -H "Content-Type: application/json" -H "Authorization: Bearer aXGfPgsqQIlb7tBeIs2GgUELas1UUazx" -X DELETE "https://timetracker-catenae.rhcloud.com/v1/accounts/delete"

## HTTP/1.1 204 No Content
```
