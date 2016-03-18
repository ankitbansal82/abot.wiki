Plugins must include a plugin.json file that contains the following required and optional fields.

```json
{
    "Name": "Unique Plugin Name",  **Required**
    "AbotVersions": ["0.1.0", "0.2.x"],
    "Type": "{action,admin,driver}",
    "Icon": "relative/path/to/icon.{svg,png,jpg}"
}
```

Plugin names must be unique, and their uniqueness is guaranteed through the itsabot.org index. Plugin names should be short.

AbotVersions are used to facilitate automatic updates and are required to be automatically updated. Abot-Versions must contain valid version tags from the github.com/itsabot/abot repo. An "x" may be substituted for a minor (non-API breaking) version. This informs Abot whether this plugin may be automatically installed or requires manual effort on the developer's part.

Type specifies the type of plugin and can be one of the following: action, admin, or driver.

* **Action plugins** are designed to *do* something in response to a user's request. They have the Run/FollowUp structure found in the [Building a Plugin](https://github.com/itsabot/abot/wiki/Building-a-Plugin) guide.
* **Admin plugins** are found in the admin panel (http://localhost:4200/admin) and enable admin-only features like analytics, notifications, and more.
* **Driver plugins** connect Abot to an external service, like using Twilio to send SMS, SendGrid to send emails, or Stripe to process payments. They must implement a driver interface found in shared/interface.

Icon is visible through the Admin Panel.