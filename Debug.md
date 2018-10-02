# Activate Debug logging

Put this in your `configuration.yaml`

```yaml
logger: # https://www.home-assistant.io/components/logger/
  default: critical
  logs:
    custom_components: debug
    pyupdate: debug
```