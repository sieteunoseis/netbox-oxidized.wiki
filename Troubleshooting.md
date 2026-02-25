# Troubleshooting

## Tab Not Showing

### Plugin not loaded
Check that `netbox_oxidized` is in your `PLUGINS` list and restart NetBox.

```python
PLUGINS = ['netbox_oxidized']
```

### Device doesn't match filters
The tab only shows for devices matching `device_roles` and `manufacturers` in your config. Check the device's role slug and manufacturer slug match.

To show for all devices temporarily:
```python
'device_roles': [],
'manufacturers': [],
```

### Docker volume not mounted (dev)
For development installs, ensure the volume mount exists in `docker-compose.yml`:
```yaml
- /path/to/netbox-oxidized/netbox_oxidized:/opt/netbox/netbox/netbox_oxidized:ro
```
After adding a volume mount, you must **recreate** the container (not just restart):
```bash
docker compose up -d netbox
```

## "Node not found in Oxidized"

The device hostname in NetBox must match the node name in Oxidized exactly. Check:

```bash
# List all Oxidized nodes
curl http://oxidized:8888/nodes.json | jq '.[].name'
```

Compare with the device name in NetBox.

## "Plugin not configured"

Ensure `oxidized_url` is set in `PLUGINS_CONFIG`:
```python
PLUGINS_CONFIG = {
    'netbox_oxidized': {
        'oxidized_url': 'http://oxidized:8888',
    }
}
```

## Connection Test Fails

### Network connectivity
Verify the NetBox server can reach Oxidized:
```bash
curl http://oxidized:8888/nodes.json
```

### SSL issues
If using HTTPS, try setting `'verify_ssl': False` to rule out certificate problems.

### Timeout
Increase the timeout if Oxidized is slow to respond:
```python
'timeout': 60,
```

## Config Not Loading (spinner hangs)

Check the NetBox logs for errors:
```bash
docker compose logs netbox | grep -i oxidized
```

Common causes:
- Oxidized API unreachable from the NetBox container
- Node exists but has never been backed up (no config to fetch)
- Large config files causing timeout

## Dark Mode Issues

The config display uses Bootstrap's theme-aware styling. If you see contrast issues, ensure you're running the latest version of the plugin.
