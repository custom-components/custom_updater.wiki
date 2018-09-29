This component can also be used to track your components, for this to be possible you need to host a json file in your repo that your users can add to this component.

**Format example:**

```json
{
    "camera.combined": {
      "version": "0.0.7",
      "local_location": "/custom_components/camera/combined.py",
      "remote_location": "https://raw.githubusercontent.com/awesome-developer/my-awesome-repo/master/custom_components/camera/combined.py",
      "visit_repo": "https://github.com/awesome-developer/my-awesome-repo",
      "changelog": "https://github.com/awesome-developer/my-awesome-repo/releases/latest"
    },
    "mail_daemon": {
      "version": "0.0.7",
      "local_location": "/custom_components/mail_daemon.py",
      "remote_location": "https://raw.githubusercontent.com/awesome-developer/my-awesome-repo/master/custom_components/mail_daemon.py",
      "visit_repo": "https://github.com/awesome-developer/my-awesome-repo",
      "changelog": "https://github.com/awesome-developer/my-awesome-repo/releases/latest"
    }
}
```
**NB!: All the keys in this example must be present in the file!**

***

The user needs to add the raw file to the component under the optional option `component_urls`
configuration example:
```yaml
custom_updater:
  track:
    - components
  component_urls:
    - https://raw.githubusercontent.com/awesome-developer/my-awesome-repo/master/custom_components.json
```