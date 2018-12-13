# `POST` /contacts/:id/edit

***

### Request:

+ Headers:
    + `Authorization`: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiJmNjg4ZmQ4MC05M2YwLTRlOTQtYWZmNS0xMzIzYWVlNTkyZmQiLCJpYXQiOjE1NDEzNjg2MTAsImV4cCI6MTU0NjU1MjYxMH0.ufR8YWh49393uuOPtorTnp37dqaxYP3Vht_P3sln_lw
    
    *For more information check [[Headers]]*

+ Url Params:
    No specific query parameters needed.

+ Body:
```
{
	"name": "Betty",
        "number":"555-555-5555",
}

```

***


### Response:

+ Status: **200**

+ Body:
```
{
    "status": "Success",
    "message": [
        "Created Updated successfuly."
    ],
    "data": {
        "brand": {
            "id": "e34455ef-6ed7-47af-b539-10ca4c8f710c",
            "name": "Betty",
            "number":"555-555-5555",
            "updatedAt": "2018-11-27T17:04:08.297Z",
            "createdAt": "2018-11-27T17:04:08.297Z"
        }
    }
}
```
***
### Response:

+ Status: **500**

+ Body:
```
{
    "status": "Internal Server Error",
    "messages": [
        "An error occurred while creating Brand."
    ]
}
```
***