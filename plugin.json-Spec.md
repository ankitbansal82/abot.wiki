Plugins must include a plugin.json file that contains the following required and optional fields.

```
{
    "Name": "Unique Plugin Name",  **Required**
    "AbotVersions": ["0.1.0", "0.2.x"],
    "Maintainer": {
        "Name": String,
        "Email": String **Recommended**
    },
    "AdminPanel": {
        "Icon": "path/to/icon.{svg,png,jpg}"
    }
}
```

Plugin names must be unique, and their uniqueness is guaranteed through the itsabot.org index. Plugin names should be short.

Abot-Versions are used to facilitate automatic updates and are required to be automatically updated. Abot-Versions must contain valid version tags from the github.com/itsabot/abot repo. An "x" may be substituted for a minor (non-API breaking) version. This informs Abot whether this plugin may be automatically installed or requires manual effort on the developer's part.

The Maintainer Email is required to notify the maintainer of any breaking changes in Abot's API, so the maintainer is able to update their plugin to be compatible.

Icon is visible through the Admin Panel.