# Step 1

Install this component by copying the file [`/custom_components/custom_updater.py`](https://github.com/custom-components/custom_updater/blob/master/custom_components/custom_updater.py) from this repo.  
Place it here `<config directory>/custom_components/custom_updater.py` on your Home Assistant instance.

# Step 2

Add this to your `configuration.yaml`

```yaml
custom_updater:
```

# Optional config options

| key | default | type | description
| --- | --- | --- | ---
| **track** | components| list | A list of what you want this component to track, possible values are `cards`/`components`/`python_scripts`.
| **hide_sensor** | False | boolean | Option to set the sensors to be `hidden`, possible values are `True` / `False`.
| **show_installable** | False | boolean | Option show installable components/cards, possible values are `True` / `False`.
| **card_urls** | Empty | list | A list of additional urls to json with card info.
| **component_urls** | Empty | list | A list of additional urls to json with component info.

***
