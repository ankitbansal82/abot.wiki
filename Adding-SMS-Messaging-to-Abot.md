Abot provides a simple HTTP interface to send messages. There's built-in support for SMS, but it's easy to add support for other communication methods as well. In this guide, we'll focus on adding support for SMS text messaging.

## Adding SMS Messaging to Abot

We'll use Twilio to provide SMS services in this guide. First create a [Twilio](https://www.twilio.com/) account, then find and take note of your Twilio-provided phone number and both your account SID and auth token. Be sure to add the following the following to either your `~/.bash_profile` or `~/.bashrc` file:

```
export TWILIO_PHONE=REPLACE
export TWILIO_ACCOUNT_SID=REPLACE
export TWILIO_AUTH_TOKEN=REPLACE
```

Ensure you've replaced the REPLACE above with the relevant values from your Twilio account. When you've done that, type the following into your terminal:

`$ source ~/.bash*`

Then on the Twilio phone numbers page, click the Twilio phone number you wish to use (the same phone number as `TWILIO_PHONE`), go to the **Messaging** tab, and set **Configure with: URL.** Then set the **Request URL** to YOUR_DOMAIN.com/twilio, replacing YOUR_DOMAIN with whatever URL you're hosting Abot from. Set the request type to HTTP POST. Hit **Save,** and you should have working text messaging with Abot.

Try sending a test message to Abot at the phone number provided, and you should see the message arrive and be processed in your server logs. Abot should reply with a text message to you as well.