The API uses token based authentication, more specifically JWT Bearer. To construct an authenticated client you need to create an authentication header according to the following:

`Authorization: Bearer <token>`

`rpc GetInstructorToken (GetInstructorTokenRequest) returns (AuthToken);`


https://jwt.io/