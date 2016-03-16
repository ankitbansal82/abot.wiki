This guide covers setting up and running Abot.

You'll learn:

*   How to install Abot and connect your assistant to a database.
*   How Abot thinks and processes messages.
*   How to build a simple plugin for Abot.

But before we begin, it's pronounced _Eh-Bot_, like the Canadians, not _uh-bot._


## Guide assumptions

This guide is designed for developers that want to build a digital assistant
from scratch. It does not assume any prior experience with Abot or A.I. or
machine learning. Abot is a digital assistant framework built using the [Go
programming language](https://golang.org/). To learn Go, please read through
some of the available resources:

*   [A Tour of Go](https://tour.golang.org/basics/1)
*   [The Little Go Book](http://openmymind.net/assets/go/go.pdf)

If you at any time get stuck or need help with Abot, feel free to message
[abot-discussion@googlegroups.com](mailto:abot-discussion@googlegroups.com) and
someone will help you right away.


## What is Abot?

Abot is a digital assistant framework written in the Go programming language.
It's designed to make it possible for anyone to build and customize digital
assistants for themselves and for their businesses, whether that's a computer
that answers phones and intelligently routes calls, schedules your business
travel, or is just a better take on Siri that orders Ubers and does your
laundry.

Abot exposes a simple HTTP API, so you can easily connect it to send, process,
and respond to texts, emails, and more.


## Downloading, installing and running an Abot server

Ensure you've installed Go and PostgreSQL is running, then open your terminal
and type:

```bash
$ mkdir -p $GOPATH/src/github.com/itsabot && cd $GOPATH/src/github.com/itsabot
$ git clone git@github.com:itsabot/abot.git && cd abot
$ cmd/setup.sh
$ abot server
```

This will download Abot, set up your database, create an admin user, and
install Abot with a user onboarding plugin. The port Abot runs on can be
configured through the PORT environment variable in your ~/.bashrc or
~/.bash_profile.


## Communicating with Abot

To communicate with Abot locally, talk to her using `abot console`. But to
communicate with Abot, we'll first need to sign up. Go to http://localhost:4200
and click `Sign up` in the header. Fill in appropriate information, and
remember the phone number you use (which should be in the format of
`+13105555555` -- no spaces with a leading +1). In another terminal (ensure
`abot server` is still running), type:

```bash
$ abot console +13105555555
> Hi
**Hi there. :)**
```

Replace the phone number above with the number you used for Sign Up to connect
to the console.

You should see Abot's response! Abot won't do much at this point--we'll add
plugins to add functionality. In the next 40 minutes, you'll learn how to
customize these commands, integrate with SMS, and create your own.


## Understanding how Abot works

Abot's core consists of three parts:

1. An API that accepts natural language inputs.
1. A state machine that tracks grammar and context across inputs, enabling the
chaining of commands.
1. A router that selects the appropriate plugins to send the input based on the
current command and past context.

It combines those three parts with tools and libraries designed to make
programming a digital assistant as quick and fun as possible.

For every message Abot receives, Abot processes, routes, and responds to the
message. Actually deciding what to say is the role of plugins. Let's take a
look at an example:

**1\. User sends a message via the console, SMS, email, etc.:**
`Show me Indian restaurants nearby.`

**2\. Abot pre-processes the message, breaking the message into key components:**
*   Commands: `[Show]`
*   Objects: `[me, Indian restaurants nearby]`

**3\. Abot routes the message to the correct plugin:**
*   Route: `find_indian`
*   Plugin: `restaurant`

**4\. The plugin generates a response:**
`Sure, how does Newab of India sound? It's nearby.`

**5\. Abot sends the response to the user.**

Abot sends the response through the same channel the user chose, so if the user
sends Abot a text, Abot will respond in text automatically. Thus, every message
goes from User -> Abot -> Plugin -> Abot -> User.


## Installing plugins

Plugins are tiny executable servers written in Go. When Abot boots, it starts
every plugin listed in your `plugins.json` file.

Open up `plugins.json` in your text editor of choice, and add to the
Dependencies, so it looks like:

```json
{
    "Dependencies": {
        "github.com/itsabot/plugin_onboard": "*",
        "github.com/itsabot/plugin_weather": "*"
    }
}
```

Then in your terminal run:

```bash
$ abot plugin install
Fetching 2 plugins...
Fetching dependencies...
Installing plugins...
Success!
$ abot server
```


## Your first plugin

Abot provides all the tools you need to quickly and easily write these plugins
through its shared library, which we'll learn about below.

Let's build a "Hello World" plugin, which will introduce you to the plugin API.
First, let's create our plugin directory:

```bash
$ mkdir -p $GOPATH/src/github.com/{{YOUR_GITHUB_USERNAME}}/abot_hello
$ cd $GOPATH/src/github.com{{YOUR_GITHUB_USERNAME}}/abot_hello
```

Now let's take a look at the contents of a simple plugin. You should download
and copy this working version and save it to
plugins/abot_hello/[abot_hello.go](http://pastebin.com/raw/zPY2sTuT). Be sure
to read through the comments in the file, as the comments will explain the API
as its introduced and used.


### Plugin Setup

At this point, you've downloaded the complete Hello World plugin from above
([abot_hello.go](http://pastebin.com/raw/zPY2sTuT)) and saved it to
`$GOPATH/src/github.com{{YOUR_GITHUB_USERNAME}}/abot_hello`.

Let's create a simple `plugin.json` file for Abot according to the [plugin.json
spec](https://github.com/itsabot/abot/wiki/plugin.json-Spec):

```json
{
    "Name": "HelloAbot"
}
```

Note that the name must be globally unique among all plugins, so be sure to
change the name above to something unique.

Finally let's lock our dependencies, so we can reproduce builds. Run the
following:

```bash
$ glock save github.com/{{YOUR_USERNAME}}/abot_hello
```

That should create a `GLOCKFILE`, which we'll commit to git. First go to
https://github.com and create a new public repo for our plugin.
The name should match the folder we've created so far: `abot_hello`.

```bash
$ git add . && git commit -m "Initial commit"
$ git remote origin add git@github.com:{{YOUR_USERNAME}}/abot_hello.git
$ git push origin -u master
```

Now let's ensure that Abot knows about the new plugin by adding it to the
plugins.json file in your Abot folder. After you change directory back into
your Abot folder, edit `plugins.json` like so:

```json
{
	"Dependencies": {
		"github.com/itsabot/plugin_onboard": "*",
		"github.com/{{YOUR_GITHUB_USERNAME}}/abot_hello": "*"
	}
}
```

Now we'll fetch our plugin from Github and run it. From your terminal in the
Abot directory, type:

```bash
$ abot plugin install && abot server
```

You should see Abot boot with a line or two mentioning our new plugin,
abot_hello. Let's test it out. Open another terminal while `abot server` is
still running, and type:

```bash
$ abot console +13105555555
> Hello
Hi there. :)
```

Abot just routed your message to the plugin based on the trigger defined in our
abot_hello.go. The state machine told it to respond with "Hello World!" when it
entered its first state, and since there were no other states, that state is
replayed every time a new message matching abot_hello.go's trigger is sent to
Abot.


## Deploying your Abot

To make Abot available to the outside world, we'll have deploy it to a server.
Eventually https://www.itsabot.org will offer easy deployment ([see the
roadmap](https://github.com/itsabot/abot/wiki/Roadmap)) but for now we'll
deploy our Abot on [Heroku](https://heroku.com) to keep things simple. Go and
Abot do make it easy to deploy on any web server, though.

To learn about deploying a Go project on Heroku, first familiarize yourself
with this tutorial from Heroku: [Getting Started with Go on
Heroku](https://devcenter.heroku.com/articles/getting-started-with-go). Once
you have a grasp of what we're doing, open a terminal and run:

```bash
$ echo 'web: abot server' > Procfile
$ heroku create --buildpack https://github.com/itsabot/heroku-buildpack-go
$ heroku addons:create heroku-postgresql:hobby-dev --version 9.5
$ cat db/migrations/up/*.sql | heroku pg:psql
$ cat data/cities.csv | heroku pg:psql -c "COPY cities(name, countrycode) FROM stdin DELIMITER ',' CSV;"
$ heroku config:add ABOT_ENV=production \
ABOT_URL="https://YOURURL" \
ABOT_SECRET=$(< /dev/urandom tr -dc _A-Z-a-z-0-9 | head -c${1:-64};echo;)
$ git push heroku master
$ heroku open
```

Be sure to replace YOURURL above with a user-presentable URL. If everything
booted correctly, you'll see the *"Congratulations, you're running Abot!"*
screen. If not, you can track down any issues with `heroku logs --tail`.

Once you see the *Congratulations* screen, let's try communicating with our
Abot. Sign up for an account using the web interface, then:

```bash
$ abot console yourapp.herokuapp.com +yourphone
> Hi
Hello there!
```

Replace **yourapp** and **yourphone** with the appropriate values, then you
should see Abot respond to your message!


## Configuring SMS

Abot makes it easy to add support for multiple communication tools, including
SMS, phone, email, Slack, etc. In this guide, we'll learn how to set up SMS, so
we can communicate with this new digital assistant via text messages.

First we'll need an SMS provider. We'll use Twilio since we've already written
a driver for that, but you can use any provider in the same way as here by
fulfilling the interface defined in `itsabot/abot/shared/interface/sms/driver`

Sign up for Twilio here: https://www.twilio.com.  Take note of your assigned
account SID, auth token, and Twilio phone number.  You'll want to set the
following environment variables in your ~/.bash_profile or ~/.bashrc:

```bash
export TWILIO_ACCOUNT_SID="REPLACE"
export TWILIO_AUTH_TOKEN="REPLACE"
export TWILIO_PHONE="REPLACE"
```

Be sure your TWILIO_PHONE is in the form of +13105551234\. The leading plus
symbol is required.

We'll also want to update our environment variables on Heroku, so run the
following in your terminal:

```bash
$ heroku config:set TWILIO_ACCOUNT_SID=REPLACE \
TWILIO_AUTH_TOKEN=REPLACE \
TWILIO_PHONE=REPLACE
```

Now we'll add the Twilio driver. Since it implements an interface in the same
way that `database/sql` does, adding Twilio support is just like adding Postgres
support. We'll want to add this line to our imports in abot.go.

```go
import (
	// many other imports
	_ "github.com/itsabot/twilio" // Use Twilio for SMS
)
```

By adding that import statement, `itsabot/twilio` will automatically add a
special `POST /twilio` route to Abot.

Let's also make sure that Twilio knows how to communicate with our app.
Configure your Twilio account to POST to that route every time Twilio receives
a message. To do that, go to
https://www.twilio.com/user/account/messaging/phone-numbers and modify
**Request URL** to be `your-url.com/twilio` set to HTTP POST. If you don't have
a URL yet, don't worry; we'll get you one in the next step, Deploying your
Abot.


## Testing out Abot

To try Abot, let's first create an Abot account. Go to the site (`heroku open`)
and click on Sign Up in the header at the top right. When entering your phone
number, be sure to enter it in the format of +13105551234, or Twilio will
reject it.

Once you've signed up, send Abot a text at your TWILIO_PHONE number from
before:

`Say hi`

Sometimes responses via Twilio take a few seconds, but you should get a reply
back soon,

`Hello World!`


## Next steps

As next steps, try:

*   [Building a Plugin](https://github.com/itsabot/abot/wiki/Building-a-Plugin)
*   Learning [How to Contribute](https://github.com/itsabot/abot/wiki/How-to-Contribute)
*   Seeing what's on our [Roadmap](https://github.com/itsabot/abot/wiki/Roadmap)