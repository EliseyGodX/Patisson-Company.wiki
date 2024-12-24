# **Patisson Company**: Request

Microservices within the internal contour communicate using the [Request](https://github.com/Patisson-Company/_Request) library. When using this library, all routes, input, and output data are predefined.
Responses are cached (applicable only to GET and POST GraphQL requests).

---

- [Core Request Logic](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/core.py)
- [Service Routes](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/service_routes.py)
- [Request Data for Services](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/service_requests.py)
- [Response Data from Services](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/service_responses.py)
- [Error Responses](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/errors.py)
- [Response Caching Mechanisms](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/cache.py)

---

## Configuration of the Requesting Service Object

```python
from patisson_request.core import SelfAsyncService
from patisson_request.services import Service

SelfService = SelfAsyncService(
    self_service=Service.AUTHENTICATION,  # Internal service being represented
    login="your_service_login",          # Login credentials for the service
    password="your_service_password",    # Password credentials
    external_services=[Service.BOOKS],   # External services interacted with
    headers={"Custom-Header": "value"},  # Custom headers for requests
    cache_type=RedisAsyncCache,          # Cache type (default: RedisAsyncCache)
    cache_kwargs={"default_cache_lifetime": 300}, # Cache configuration
    access_token="example_access_token", # Authentication token
    refresh_token="example_refresh_token",# Token for refreshing authentication
    update_tokens_time=14400,            # Interval for token refresh in seconds (4 hours)
    default_max_reconnections=3,         # Max reconnection attempts
    default_timeout=3.0,                 # Request timeout in seconds
    default_protocol="https://",         # Protocol for requests
    default_host="example.com",          # Default host
    default_use_auth_token=True,         # Whether to use an auth token
    default_header_auth_format="Bearer {}", # Format for authorization header
    default_use_cache=True,              # Use caching by default
    default_use_graphql_cache=True,      # Use GraphQL caching by default
    default_users_auth_service=Service.USERS, # Default user auth service
    use_telemetry=True,                  # Enable telemetry
    logger_object=None,                  # Logger instance
    logging_level=logging.DEBUG          # Logging level
)
```

---

## Example Request

```python
response = await SelfService.post_request(
    *-AuthenticationRoute.api.v1.service.jwt.create(
        login=SelfService.login,
        password=SelfService.password
    ),
    use_auth_token=False
)
```

In this example:
- The service sends a POST request to the authentication route to create a JWT.
- The `use_auth_token=False` parameter disables the use of an authentication token for this request.

### Note: Converting an Object to a Tuple

The symbol `-` is used to convert a route object (e.g., `AuthenticationRoute.api.v1.service.jwt.create`) into a tuple where elements are arranged in the sequence expected by request methods.
The resulting tuple must be unpacked using `*` before being passed to the request method.
