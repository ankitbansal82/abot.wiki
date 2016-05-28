Plugins must include a plugin.json file that contains the following required and optional fields.

```json
{
    "Name": "Unique Plugin Name",  **Required**
    "Maintainer": "Your Name <youremail@example.com>",  **Required**
    "Description": "A brief description of your plugin.",
    "Icon": "https://yourdomain.com/icon/path.{svg,png,jpg}"
}
```

Plugin names must be unique, and their uniqueness is guaranteed through the itsabot.org index. Plugin names should be short.

Maintainer must include the same email you used to register on itsabot.org in order to publish the plugin. The format must be either `Name <email>` or `email`. In order to train a plugin, you'll need to be listed as the Maintainer on that plugin, or the plugin's maintainer will have to add you as a trainer on itsabot.org.

Description is a brief, one or two sentence description of the functionality of your plugin.

Icon is visible through the Admin Panel and on https://www.itsabot.org. To be eligible to be featured in the Popular Plugins section at https://www.itsabot.org/plugins, you must declare a valid Icon URL.