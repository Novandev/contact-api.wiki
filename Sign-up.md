# `POST` /signup

This endpoint is used for signing up a new user. It is an unprotected route and therefore requires nothing except the payload required to create the new user.

***

### Request:

+ Headers:
    No specific headers needed.

+ Url Params:
    No specific query parameters needed.

+ Body:
```
{
    "name": "Steve",
    "email": "steve@mail.com",
    "password": "123456",
    "confirm_password": "123456",
}
```



***

### Response:

+ Status: **200**

+ Body:
```
{
    "status": "Success",
    "messages": [
        "User created successfully"
    ],
    "data": {
        "auth_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NDA5NDU1MDgsImV4cCI6MTU0NjEyOTUwOH0.gz379sD9N31RlNaO7V8HkWct0b0KIhdTNiZueUvF8ZI",
    }
}

```
***

### Response:

+ Status: **422**

+ Body:
```
{
    "messages": [
        "User with that email already exist"
    ]
}
```
***