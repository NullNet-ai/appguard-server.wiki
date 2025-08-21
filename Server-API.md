## AppGuard Server API

### Endpoints

#### 1. Authorize Device
`POST` to `/appguard/api/v1/authorize_device`

Authorizes a pending device.

```json
{
    "device_id": "<string>"
}
```

Responds with `200 OK` if the request has been processed successfully.

#### 2. Update Server Configurations
`POST` to `/appguard/api/v1/update_config`

Updates AppGuard configurations.

```json
{
    "log_request": "<boolean>",
    "log_response": "<boolean>",
    "retention_sec": "<integer>",
    "ip_info_cache_size": "<integer>",
}
```

Responds with `200 OK` if the request has been processed successfully.

#### 3. Update Application Firewall for a Device
`POST` to `/appguard/api/v1/update_client_firewall`

Updates the application firewall for an AppGuard client.

```json
{
    "device_id": "<string>"
    "firewall": "<string>"
}
```

Where `firewall` is a JSON-formatted string of the application firewall, as described [here](https://github.com/NullNet-ai/appguard-server/wiki/Application-Firewall-Definition).

Responds with `200 OK` if the request has been processed successfully.