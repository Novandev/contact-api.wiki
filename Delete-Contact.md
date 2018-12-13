# `DELETE` /contacts/:id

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
	"id": "e34455ef-6ed7-47af-b539-10ca4c8f710c",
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
        " Contact Deleted successfuly."
    ],
  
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