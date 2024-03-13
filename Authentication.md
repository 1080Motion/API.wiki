Authentication with the API (both gRPC and Web API) is done using a 1080 motion API key that you get by contacting 1080 motion support.

Each API key grants (_read only_) access to a single instructor. 

The key should be included in the request headers of all requests to the API or the request will be rejected.

## Web API
Include the key in the `X-1080-API-Key` header. See [Authentication (Web API)](Authentication-(web)) for details

## Grpc API
Exchange the key for a temporary token.  See [Authentication (Grpc API)](Authentication-(grpc)) for details