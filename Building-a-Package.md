Packages provide all of the functionality of Abot. Whether you want to add a feature to your Abot, support a new conversation topic, or drive a purchase, you'll probably want to build a package.

Before you start, you should search for existing packages on [itsabot.org/packages](https://www.itsabot.org/packages), as it's possible someone in the community has already built what you're setting out to do. Add whatever package you need there to your `packages.json` file and run `abotp` to pull it in. Be sure to follow its README for instructions on integrating the package too, as some packages require some minor code changes to use.

If you can't find a relevant package on [itsabot.org/packages](https://www.itsabot.org/packages), then you'll want to build a package. This guide will walk you through the basic components of packages and show you how to achieve advanced features like branching conversations easily.

## Package basics

Packages consist of the following three parts:

1. **Package setup:** Allows for communication between the package and Abot.
1. **Vocab handler:** Triggers functions when specific Commands and Objects are used, like "checkout" or "see cart"
1. **State machine:** Run the user through a multi-step process, like adding items to a cart, collecting credit card details, and purchasing the items

All packages have a setup section, and most packages will have both vocab handlers and a state machine.

## Package setup

Packages are individual processes that run completely independently of Abot. This design allows your packages to run on any server, or, with some minor modifications, enables you to host packages that can be used by multiple Abots.

Packages communicate with Abot using RPC, which is an alternative to HTTP. We chose RPC because it:
* Allows for faster (and therefore more scalable) communication between Abot and its packages, since RPC has lower overhead than HTTP.
* Enforces that packages use Go since we use a Go-specific encoding called gob. When all packages are written in the same language, using and building upon shared packages is easier.
* Ensures packages all look similar to one another. It should be easy for someone who's written several packages to look at another developer's package and instantly understand what's going on. Here the lack of flexibility in an RPC API is an advantage.

## Vocab handler

## State machine

## Advanced state machine features

### Tasks

### Branching conversations

### Jumping to specific states