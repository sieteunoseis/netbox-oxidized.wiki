# Installation

## PyPI Install

```bash
pip install netbox-oxidized
```

## Add to NetBox Configuration

Edit your `configuration.py` (or `plugins.py` for Docker):

```python
PLUGINS = [
    'netbox_oxidized',
    # ... other plugins
]
```

## Restart NetBox

```bash
# Standard install
sudo systemctl restart netbox netbox-rq

# Docker
docker compose restart netbox
```

## Verify Installation

1. Log into NetBox
2. Navigate to **Plugins** in the bottom of the left sidebar
3. Confirm "NetBox Oxidized" appears in the list
4. Navigate to a device and check for the "Oxidized" tab

## Docker Notes

If using [netbox-docker](https://github.com/netbox-community/netbox-docker), add to your `requirements-extra.txt`:

```
netbox-oxidized>=0.1.0
```

Then rebuild or restart:

```bash
docker compose down && docker compose up -d
```

## Development Install

For plugin development, mount the source directly:

```yaml
# docker-compose.override.yml
services:
  netbox:
    volumes:
      - /path/to/netbox-oxidized/netbox_oxidized:/opt/netbox/netbox/netbox_oxidized:ro
```
