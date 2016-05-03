Plugins must include a plugin.json file that contains the following required and optional fields.

```json
{
    "Name": "Unique Plugin Name",  **Required**
    "Maintainers": ["Your Name <youremail@example.com>"],  **Required**
    "AbotVersions": ["0.1.0", "0.2.x"],
    "Icon": "https://yourdomain.com/icon/path.{svg,png,jpg}"
}
```

Plugin names must be unique, and their uniqueness is guaranteed through the itsabot.org index. Plugin names should be short.

Maintainers is an array must include the same email you used to register on itsabot.org in order to publish the plugin. The format must be either `Name <email>` or `email`. In order to train a plugin, you'll need to be listed as a Maintainer on that plugin.

AbotVersions are used to facilitate automatic updates and are required to be automatically updated. Abot-Versions must contain valid version tags from the github.com/itsabot/abot repo. An "x" may be substituted for a minor (non-API breaking) version. This informs Abot whether this plugin may be automatically installed or requires manual effort on the developer's part.

Icon is visible through the Admin Panel.