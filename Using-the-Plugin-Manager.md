## Finding Plugins

![Searching for Plugins](http://i.imgur.com/hzWV9Ac.png)

Go to [itsabot.org/plugins](https://www.itsabot.org/plugins) to search for
plugins. Try searching by what you want to achieve. For instance, if we want to
add the ability for Abot to tell us the weather, search for "weather."

## Downloading and Installing Plugins

Abot manages plugins for you automatically. To download and install the plugin
we want, just add it to your `plugins.json`. In this case, we'll add a weather
plugin we found on [itsabot.org/plugins](https://www.itsabot.org/plugins):

```json
{
	"Dependencies": {
		"github.com/itsabot/plugin_onboard": "*",
		"github.com/itsabot/plugin_weather": "*"
	}
}
```

Then run the following in the terminal:

```bash
$ abot plugin install
Fetching 2 plugins...
Installing plugins...
Success!
```

This will delete your `/plugins` directory and rebuild it, fetching each plugin
and installing them into your Abot. Now let's try testing out our change. With
`abot server` running in one terminal, try the following:

```bash
$ abot console +YOURPHONE
> What's the weather in SF?
It's 58 and cloudy in SF right now.
```