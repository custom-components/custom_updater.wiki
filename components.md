### Format of component_urls json

The json can have multiple components

```json
{
    "awesome-component1": {
      "updated_at": "1970-01-01",
      "version": "0.0.7",
      "remote_location": "https://raw.githubusercontent.com/my-awesome-repo/awesome-component1/master/awesome-component1.js",
      "visit_repo": "https://github.com/my-awesome-repo/awesome-component1",
      "changelog": "https://github.com/my-awesome-repo/awesome-component1/releases/latest"
    },
    "awesome-component2": {
      "updated_at": "1970-01-01",
      "version": "1.2.3",
      "remote_location": "https://raw.githubusercontent.com/my-awesome-repo/awesome-component2/master/awesome-component2.js",
      "visit_repo": "https://github.com/my-awesome-repo/awesome-component2",
      "changelog": "https://github.com/my-awesome-repo/awesome-component2/releases/latest"
    }
}
```