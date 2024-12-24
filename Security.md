# **Patisson Company**: Security

## Tokens

Each microservice has its own JWT authentication token, which it receives from the authentication service and includes in each of its responses (excluding specific cases, such as requests to `/health`). Users are also authenticated using tokens. [Code defining the tokens](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/jwt_tokens.py).
To verify service and client tokens, as well as to automate the addition of spans with attributes to telemetry tools, use the module [patisson_request.depends](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/depends.py).

### Service Access JWT Payload

```python
class ServiceAccessTokenPayload(BaseModel):
    type: Literal[TokenType.ACCESS]  # access token
    iss: str  # service issuing the token
    sub: Literal[ServiceSub]  # Enum class Service object
    exp: int  # token expiration time
    iat: int  # token issuance time
    bearer: Literal[TokenBearer.SERVICE]  # indicates the token belongs to a service
    role: Literal[Role[ServicePermissions]]  # defines the service's role and permissions
```

### Client Access JWT Payload

```python
class ClientAccessTokenPayload(BaseModel):
    type: Literal[TokenType.ACCESS]  # access token
    iss: str  # service issuing the token
    sub: Literal[UserId]  # user ID, str
    exp: int  # token expiration time
    iat: int  # token issuance time
    bearer: Literal[TokenBearer.CLIENT]  # indicates the token belongs to a client
    role: Literal[Role[ClientPermissions]]  # defines the client's role and permissions
```

### Refresh Token Payload

```python
class RefreshTokenPayload(BaseModel):
    type: Literal[TokenType.REFRESH]
    iss: str  # service issuing the token
    sub: Literal[ServiceSub | UserId]  # token owner
    exp: int  # token expiration time
    iat: int  # token issuance time
```

___

## Roles and Permissions

Both clients and services have roles. A role contains a list of permissions defining the functionality the entity is authorized to use. [Code defining the roles](https://github.com/Patisson-Company/_Request/blob/main/patisson_request/roles.py).

### Permissions

```python
class ServicePermissions:
    users_auth: bool
    user_reg: bool
    media_access: bool
    forum_access: bool

class ClientPermissions:
    create_lib: bool
    create_ban: bool
    use_chat: bool
```

### Roles

A role has a name and associated permissions, which are instances of either `ServicePermissions` or `ClientPermissions`.

```python
class Role:
    def __init__(self, name: str, permissions: Permissions) -> None:
        self.__name = name
        self.__permissions = permissions

    @cached_property
    def permissions(self) -> Permissions:
        return self.__permissions

    @cached_property
    def name(self) -> str:
        return self.__name
```

Roles are stored in immutable classes that protect attributes from being modified or deleted. They also provide a `__call__` method for retrieving roles by name. Use only the `ServiceRole` and `ClientRole` objects.

```python
from patisson_request import ServiceRole, ClientRole

service_role = ServiceRole.MINIMUM
service_role.name  # -> "MINIMUM"
service_role.permissions  # -> Instance of ServicePermissions
service_role.permissions.forum_access  # -> False
service_role == ServiceRole("MINIMUM")  # -> True

# Similarly for ClientRole
```

#### Service Roles

- **_TEST**:
  - `users_auth`: **True**
  - `user_reg`: **True**
  - `media_access`: **True**
  - `forum_access`: **True**

- **MINIMUM**:
  - `users_auth`: **False**
  - `user_reg`: **False**
  - `media_access`: **False**
  - `forum_access`: **False**

- **SERVES_USERS**:
  - `users_auth`: **True**
  - `user_reg`: **True**
  - `media_access`: **True**
  - `forum_access`: **False**

- **MEDIA_ACCESS**:
  - `users_auth`: **True**
  - `user_reg`: **False**
  - `media_access`: **False**
  - `forum_access`: **False**

- **PROXY**:
  - `users_auth`: **True**
  - `user_reg`: **False**
  - `media_access`: **True**
  - `forum_access`: **True**

#### Client Roles

- **_TEST**:
  - `create_lib`: **True**
  - `create_ban`: **True**
  - `use_chat`: **True**

- **MEMBER**:
  - `create_lib`: **True**
  - `create_ban`: **False**
  - `use_chat`: **True**

- **ADMIN**:
  - `create_lib`: **True**
  - `create_ban`: **True**
  - `use_chat`: **True**

- **OWNER**:
  - `create_lib`: **True**
  - `create_ban`: **True**
  - `use_chat`: **True**
