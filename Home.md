# NetBox Oxidized Plugin

Welcome to the NetBox Oxidized Plugin documentation!

This plugin displays [Oxidized](https://github.com/ytti/oxidized) device configuration backups directly in [NetBox](https://netbox.dev/) Device detail pages, providing quick access to network device configs without leaving NetBox.

## Quick Links

- [Installation](Installation)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
- [Changelog](https://github.com/sieteunoseis/netbox-oxidized/blob/main/CHANGELOG.md)

## Features

### Config Tab
- **Device Integration**: Adds an "Oxidized" tab to Device detail pages
- **Latest Config**: Displays the most recent device configuration as code
- **Copy Button**: One-click copy of the full configuration
- **Link to Oxidized**: Direct link to the device's version history in Oxidized

### Node Status
- **Backup Status**: Shows last backup time and success/failure status
- **Model Info**: Displays the Oxidized model type (IOS, etc.)
- **Status Badges**: Color-coded badges for success, failure, timeout, etc.

### Performance
- **HTMX Async Loading**: Tab content loads asynchronously without blocking the page
- **Caching**: Reduces API calls to Oxidized with configurable timeout
- **Error Handling**: Graceful degradation when Oxidized is unavailable

### Filtering
- **Device Roles**: Configurable list of device role slugs to show the tab for
- **Manufacturers**: Configurable list of manufacturer slugs to filter by
- **Flexible**: Empty lists mean show for all devices

## Requirements

| Component | Version |
|-----------|---------|
| NetBox | 4.0+ |
| Python | 3.10+ |
| Oxidized | 0.28+ |

> **Note:** This plugin is developed and tested on NetBox 4.x. It is **not compatible** with NetBox 3.x.

## Quick Start

1. Install the plugin:
   ```bash
   pip install netbox-oxidized
   ```

2. Add to NetBox configuration:
   ```python
   PLUGINS = ['netbox_oxidized']

   PLUGINS_CONFIG = {
       'netbox_oxidized': {
           'oxidized_url': 'http://oxidized:8888',
           'oxidized_external_url': 'https://oxidized.example.com',
       }
   }
   ```

3. Restart NetBox

4. Navigate to any Device and click the **Oxidized** tab

## Oxidized REST API

This plugin uses the Oxidized REST API:
- `GET /nodes.json` - List all managed nodes with status
- `GET /node/fetch/<name>` - Get latest configuration for a node

Ensure the REST API is enabled in your Oxidized config:
```yaml
rest: 0.0.0.0:8888
```

## Support

- **Issues**: [GitHub Issues](https://github.com/sieteunoseis/netbox-oxidized/issues)
- **Discussions**: [GitHub Discussions](https://github.com/sieteunoseis/netbox-oxidized/discussions)

## License

This plugin is licensed under the [Apache License 2.0](https://github.com/sieteunoseis/netbox-oxidized/blob/main/LICENSE).
