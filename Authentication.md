The API uses token based authentication using the JWT Bearer scheme. 

## Token access
To obtain a new token make an unauthenticated call to the below api endpoint:  

`rpc GetInstructorToken (GetInstructorTokenRequest) returns (AuthToken);`

The AuthToken response contains the the bearer token. Using this token clients are able to make authenticated calls to protected api endpoints. By default the token is valid for 1 hour.


To construct an authenticated client you need to create an authentication header according to the following:

`Authorization: Bearer <token>`




https://jwt.io/