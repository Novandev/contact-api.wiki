# Header Documentation

Each header used in the API is listed here and explained. All headers are presented in the `key: value` format. If you have any questions regarding the headers documented, or you feel they need more explanation, please open an issue and it will be addressed.


***

### `Authorization: [auth_token]`

The `Authorization` header is required for all routes that are protected. This is all of the contacts routes that a given user has access to. The auth_token is a token that is unique to each user and need to be present in order to pull from a users contacts with each request