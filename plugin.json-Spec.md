Plugins must include a plugin.json file that contains the following required and optional fields.

```json
{
    "Name": "Unique Plugin Name",  **Required**
    "AbotVersions": ["0.1.0", "0.2.x"],
    "Icon": "relative/path/to/icon.{svg,png,jpg}"
}
```

Plugin names must be unique, and their uniqueness is guaranteed through the itsabot.org index. Plugin names should be short.

AbotVersions are used to facilitate automatic updates and are required to be automatically updated. Abot-Versions must contain valid version tags from the github.com/itsabot/abot repo. An "x" may be substituted for a minor (non-API breaking) version. This informs Abot whether this plugin may be automatically installed or requires manual effort on the developer's part.

Icon is visible through the Admin Panel.