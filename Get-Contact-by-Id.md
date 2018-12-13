# `GET` /contacts/:id

This endpoint retrieve a given contact data by id. This is a protected endpoint, so auth token is required.
***

### Request:

+ Headers:
    + `Authorization`: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiJmNjg4ZmQ4MC05M2YwLTRlOTQtYWZmNS0xMzIzYWVlNTkyZmQiLCJpYXQiOjE1NDEzNjg2MTAsImV4cCI6MTU0NjU1MjYxMH0.ufR8YWh49393uuOPtorTnp37dqaxYP3Vht_P3sln_lw
    
    *For more information check [[Headers]]*

+ Url Params:
    Product id is a required parameter.

+ Body:
	No specific body payload needed. 

***


### Response:

+ Status: **200**

+ Body:
```
{
    "status": "Success",
    "message": [
        "Contact found"
    ],
    "data": {
        "product": {
            "id": "a3b61ad8-e7cd-436f-b7cb-f0bb2841e80f",
            "name":"betty",
            "number":"405-555-5555"
            }
        }
    }
}
```
***
### Response:

+ Status: **404**

+ Body:
```
{
    "status": "Not found",
    "messages": [
        "Contact not found."
    ]
}
```
***