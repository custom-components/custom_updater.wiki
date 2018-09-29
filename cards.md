### Format of card_urls json

The json can have multiple cards

```json
{
    "awesome-card1": {
      "updated_at": "1970-01-01",
      "version": "0.0.7",
      "remote_location": "https://raw.githubusercontent.com/my-awesome-repo/awesome-card1/master/awesome-card1.js",
      "visit_repo": "https://github.com/my-awesome-repo/awesome-card1",
      "changelog": "https://github.com/my-awesome-repo/awesome-card1/releases/latest"
    },
    "awesome-card2": {
      "updated_at": "1970-01-01",
      "version": "1.2.3",
      "remote_location": "https://raw.githubusercontent.com/my-awesome-repo/awesome-card2/master/awesome-card2.js",
      "visit_repo": "https://github.com/my-awesome-repo/awesome-card2",
      "changelog": "https://github.com/my-awesome-repo/awesome-card2/releases/latest"
    }
}
```