This guide covers setting up and running Abot.

You'll learn:

*   How to install Abot and connect your assistant to a database.
*   How Abot thinks and processes messages.
*   How to build a simple package for Abot.

But before we begin, it's pronounced _Eh-Bot_, like the Canadians, not _uh-bot._

## Guide assumptions

This guide is designed for developers that want to build a digital assistant from scratch. It does not assume any prior experience with Abot or A.I. or machine learning. Abot is a digital assistant framework built using the [Go programming language](https://golang.org/). To learn Go, please read through some of the available resources:

*   [A Tour of Go](https://tour.golang.org/basics/1)
*   [The Little Go Book](http://openmymind.net/assets/go/go.pdf)

If you at any time get stuck or need help with Abot, feel free to message [abot-discussion@googlegroups.com](mailto:abot-discussion@googlegroups.com) and someone will help you right away.

## What is Abot?

Abot is a digital assistant framework written in the Go programming language. It's designed to make it possible for anyone to build and customize digital assistants for themselves and for their businesses, whether that's a computer that answers phones and intelligently routes calls, schedules your business travel, or is just a better take on Siri that orders Ubers and does your laundry.

Abot exposes a simple HTTP API, so you can easily connect it to send, process, and respond to texts, emails, and more.

## Downloading, installing and running an Abot server

Ensure you've installed Go and PostgreSQL is running, then open your terminal and type:

```
$ git clone git@www.itsabot.org:abot.git
$ cd abot
$ createdb abot
$ chmod +x cmd/*.sh
$ cmd/migrateup.sh
```

This will download Abot and set up your database. Then run:

```
$ go install ./...
$ abot -s
```

to start your server. The `-s` flag stands for "server", and it will run by default on port 4200, though that can be set through the PORT environment variable.

## Communicating with Abot

To communicate with Abot locally, talk to her using `abotc`, the Abot console. In another terminal (ensure `abot -s` is still running), type:

```
$ abotc localhost:4200 +13105555555
> Hi
**Hi there!**
```

You should see Abot's response! Go ahead and play around with some commands to get a feel for Abot's default behaviors:

1.  Find me a nice, French wine
1.  What's a good restaurant nearby?
1.  My car broke down!

In the next 40 minutes, you'll learn how to customize these commands, integrate with SMS, and create your own.

## Understanding how Abot works

Abot's core consists of three parts:

1. An API that accepts natural language inputs.
1. A state machine that tracks grammar and context across inputs, enabling the chaining of commands.
1. A router that selects the appropriate packages to send the input based on the current command and past context.

It combines those three parts with tools and libraries designed to make programming a digital assistant as quick and fun as possible.

For every message Abot receives, Abot processes, routes, and responds to the message. Actually deciding what to say is the role of packages. Let's take a look at an example:

**1\. User sends a message via the console, SMS, email, etc.:**
`Show me Indian restaurants nearby.`

**2\. Abot pre-processes the message, breaking the message into key components:**
*   Commands: `[Show]`
*   Objects: `[me, Indian restaurants nearby]`

**3\. Abot routes the message to the correct package:**
*   Route: `find_indian`
*   Package: `ava_restaurant`

**4\. The package generates a response:** `Sure, how does Newab of India sound? It's nearby.`

**5\. Abot sends the response to the user.**

Abot sends the response through the same channel the user chose, so if the user sends Abot a text, Abot will respond in text automatically. Thus, every message goes from User -> Abot -> Package -> Abot -> User.

>**What are packages?** Packages are tiny executable servers written in Go. When Abot boots, it starts every package listed in your `packages.json` file. Abot provides all the tools you need to quickly and easily write these packages through its shared library, which we'll learn about below.

## Your first package

Let's build a "Hello World" package, which will introduce you to the package API. First, let's create our package directory:

```
$ mkdir packages/abot_hello
```

Now let's take a look at the contents of a simple package. You should download and copy this working version and save it to packages/abot_hello/[abot_hello.go](http://pastebin.com/raw/zPY2sTuT). Be sure to read through the comments in the file, as the comments will explain the API as its introduced and used.

### Package Setup

At this point, you've downloaded the complete Hello World package from above ([abot_hello.go](http://pastebin.com/raw/zPY2sTuT)) and saved it to packages/abot_hello/abot_hello.go. Let's ensure that Abot knows about the new package by adding it to the packages.json file.

```
{
	"name": "abot",
	"version": "0.0.1",
	"dependencies": {
		"abot_hello": "*"
	}
}
```

Now we'll recompile and install Abot and run it. From your terminal, type:

`$ go install ./... && abot -s`

You should see Abot boot with a line or two mentioning our new package, abot_hello. Let's test it out. Open another terminal while abot -s is still running, and type:

```
$ abotc localhost:4200 +13105555555
> Say something
Hello World!
```

Abot just routed your message to the package based on the trigger defined in our abot_hello.go. The state machine told it to respond with "Hello World!" when it entered its first state, and since there were no other states, that state is replayed every time a new message matching abot_hello.go's trigger is sent to Abot. Now let's try to connect Abot to SMS, so it responds to our text messages.

## Configuring SMS

Abot makes it easy to add support for multiple communication tools, including SMS, phone, email, Slack, etc. In this guide, we'll learn how to set up SMS, so we can communicate with this new digital assistant via text messages.

First we'll need an SMS provider. We'll use Twilio, but you can use any provider with some modifications to Abot's code.

Sign up for Twilio here: [https://www.twilio.com/](https://www.twilio.com/). Take note of your assigned account SID, auth token, and Twilio phone number. You'll want to set the following environment variables in your ~/.bash_profile or ~/.bashrc:

```
export TWILIO_ACCOUNT_SID="REPLACE"
export TWILIO_AUTH_TOKEN="REPLACE"
export TWILIO_PHONE="REPLACE"
```

Be sure your TWILIO_PHONE is in the form of +13105551234\. The leading plus symbol is required.

In order to communicate with Abot over SMS, Twilio has to be able to reach Abot, but until this point, we've been testing Abot locally on your machine--and Twilio has no way to reach that. Thus, we'll deploy Abot to make it accessible to the world.

## Deploying your Abot

For this guide we'll deploy to Heroku to keep things simple, but Go and Abot make it easy to deploy on any web server. To learn about deploying a Go project on Heroku, first familiarize yourself with this tutorial from Heroku: [Getting Started with Go on Heroku](https://devcenter.heroku.com/articles/getting-started-with-go). Once you have a grasp of what we're doing, open a terminal and run:

```
$ echo 'web: abot -s' > Procfile
$ heroku create
$ heroku config:set TWILIO_ACCOUNT_SID=REPLACE \
TWILIO_AUTH_TOKEN=REPLACE \
TWILIO_PHONE=REPLACE
$ heroku addons:create heroku-postgresql:hobby-dev --version 9.5
$ heroku pg:psql < db/migrations/up/*.sql
$ git push heroku master
$ heroku open
```

Be sure to replace REPLACE above with your values from before. If everything booted correctly, you'll see the "Congratulations, you're running Abot!" screen. If not, you can track down any issues with `heroku logs --tail`.

## Testing out Abot

To try Abot, let's first create an Abot account. Go to the site (`heroku open`) and click on Sign Up in the header at the top right. When entering your phone number, be sure to enter it in the format of +13105551234, or Twilio will reject it.

Once you've signed up, send Abot a text at your TWILIO_PHONE number from before:

`Say hi`

Sometimes responses via Twilio take a few seconds, but you should get a reply back soon,

`Hello World!`

## Next steps

As next steps, try:

*   Building [Advanced Packages](/guides/advanced_packages)
*   Learning [How to Contribute](#/)
*   See what's on our [Roadmap](#/)