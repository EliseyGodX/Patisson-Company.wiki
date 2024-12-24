# **Patisson Company**: Launcher

[AppLauncher](https://github.com/Patisson-Company/_AppLauncher) is used to launch microservices.

## Core Methods:
[patisson_appLauncher.base_app_launcher](https://github.com/Patisson-Company/_AppLauncher/blob/main/patisson_appLauncher/base_app_launcher.py)

- `__post_init__` - Initializes the port by calling the `get_socket` method.
- `get_socket` - Reserves the selected port, preventing other applications from using it. If no port is specified during initialization, a random one is chosen.
- `close_socket` - Releases the reserved port, making it available for application startup.
- `consul_register` - Registers the service in Consul.
- `app_run` - Starts the application by invoking a specific method from the `AppStarter` mixin class.

## FastAPI Launcher Methods:
[patisson_appLauncher.fastapi_app_launcher](https://github.com/Patisson-Company/_AppLauncher/blob/main/patisson_appLauncher/fastapi_app_launcher.py)

- `add_route` - Adds a route to the specified router by calling `self.router.add_api_route(**kwargs)`.
- `add_token_middleware` - Adds `BaseHTTPMiddleware` to include an authentication token in all responses, excluding the routes listed in `excluded_paths`.
- `add_jaeger` - Registers the service in the telemetry tool `Jaeger`.
- `add_sync_consul_health_path` - Adds a synchronous endpoint for Consul to perform health checks on the service.
- `include_router` - Calls `self.app.include_router(self.router, *args, prefix=prefix, **kwargs)`. This is a mandatory method; without it, the router will not be added to the application.
