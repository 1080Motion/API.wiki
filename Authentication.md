The API uses a custom token based authentication scheme.

## Token access
To obtain a new token make an unauthenticated call to the api endpoint below.  

`rpc GetToken (GetTokenRequest) returns (GetTokenResponse);`

For the request to be valid GetTokenRequest needs to contain a valid API Key (manually distributed by 1080Motion). The GetTokenResponse contains the token. Using this token clients are able to make authenticated calls to protected api endpoints. By default the token is valid for 1 hour.


To construct an authenticated client you need to create an authentication header according to the following:

`Authorization: 1080Motion <token>`

Using this token clients are able to query data related to one instructor account at a time.