# Configuration

## Plugin Settings

Add the following to your NetBox `configuration.py` (or `plugins.py` for Docker):

```python
PLUGINS_CONFIG = {
    'netbox_oxidized': {
        # Required: Oxidized REST API URL (used for API calls from the server)
        'oxidized_url': 'http://oxidized:8888',

        # Optional: External URL for browser links (defaults to oxidized_url)
        # Use this if Oxidized is behind a reverse proxy
        'oxidized_external_url': 'https://oxidized.example.com',

        # API timeout in seconds (default: 30)
        'timeout': 30,

        # Cache duration in seconds (default: 300)
        'cache_timeout': 300,

        # SSL certificate verification (default: False)
        'verify_ssl': False,

        # Device role slugs to show tab for (default: [] = all roles)
        'device_roles': ['voice-gateway'],

        # Manufacturer slugs to show tab for (default: [] = all manufacturers)
        'manufacturers': ['cisco'],
    }
}
```

## Settings Reference

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `oxidized_url` | string | `""` | Oxidized REST API URL (required) |
| `oxidized_external_url` | string | `""` | External URL for browser links |
| `timeout` | int | `30` | API request timeout in seconds |
| `cache_timeout` | int | `300` | Cache duration in seconds |
| `verify_ssl` | bool | `False` | Verify SSL certificates |
| `device_roles` | list | `[]` | Device role slugs to filter (empty = all) |
| `manufacturers` | list | `[]` | Manufacturer slugs to filter (empty = all) |

## Device Filtering

The `device_roles` and `manufacturers` settings control which devices show the Oxidized tab.

### Show for all devices
```python
'device_roles': [],
'manufacturers': [],
```

### Show only for Cisco voice gateways
```python
'device_roles': ['voice-gateway'],
'manufacturers': ['cisco'],
```

### Show for all Cisco devices
```python
'device_roles': [],
'manufacturers': ['cisco'],
```

## Oxidized Setup

Ensure the Oxidized REST API is enabled. In your Oxidized config:

```yaml
rest: 0.0.0.0:8888
```

### API Endpoints Used

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/nodes.json` | GET | List all nodes with status info |
| `/node/fetch/<name>` | GET | Get latest config for a node |

## Settings Page

The plugin includes a settings page accessible from the NetBox sidebar under **Plugins > Oxidized Settings**.

This page shows:
- Current configuration values
- Connection status
- **Test Connection** button to verify Oxidized API connectivity

## Caching

The plugin caches two types of data:
1. **Node list** (`/nodes.json`) - Cached for `cache_timeout` seconds
2. **Device configs** (`/node/fetch/<name>`) - Cached per-device for `cache_timeout` seconds

To clear the cache, restart NetBox or wait for the timeout to expire.
