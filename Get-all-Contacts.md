# `GET` /contacts

This endpoint retrieve all the contacts stored in the database for a given user. This is a protected endpoint, so auth token is required.
***

### Request:

+ Headers:
    + `Authorization`: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiJmNjg4ZmQ4MC05M2YwLTRlOTQtYWZmNS0xMzIzYWVlNTkyZmQiLCJpYXQiOjE1NDEzNjg2MTAsImV4cCI6MTU0NjU1MjYxMH0.ufR8YWh49393uuOPtorTnp37dqaxYP3Vht_P3sln_lw
    
    *For more information check [[Headers]]*

+ Url Params:
    No specific query parameters needed.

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
        "Returning all products"
    ],
    "data": {
        "contacts": [
            {
                "id": "5587c5fc-8cfd-4905-9d3e-b32725a465b4",
                "name":"Betty",
                "number":"405-405-5555"
                }
            },
            {
               "id": "5587c5fc-8cfd-4905-9d3e-b32725a465b4",
                "name":"Betty",
                "number":"405-405-5555"
                }
            }
        ]
    }
}
```
***
### Response:

+ Status: **500**

+ Body:
```
{