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

Packages all share the basic structure below. Wherever you see **{{Package}}** you should substitute your own package name in camel-case with the first letter in uppercase. In the case of **{{package}}** (with a lowercase 'p'), substitute your package name in camel-case with the first letter lowercase.

```go
package main

// The rest of the import statements can be added automatically, but we want
// this specific logging package to override Go's default.
import log "github.com/Sirupsen/logrus"

type {{Package}} string

var p *pkg.Pkg
var l *log.Entry

const pkgName string = {{package}}

func main() {
    // Enable communication with Abot's core
    var coreaddr string
    flag.StringVar(&coreaddr, "coreaddr", "",
        "Port used to communicate with Abot.")
    flag.Parse()

    // Ensure logs have the same format across all packages
    log.SetLevel(log.DebugLevel)
    l = log.WithFields(log.Fields{"pkg": pkgName})

    // Randomize the seed in case we generate randomized answers
    // (e.g. "hey" vs "hello")
    rand.Seed(time.Now().UnixNano())

    // Notify Abot that the package has booted and is listening for
    // incoming user messages
    {{package}} := new({{Package}})
    if err := p.Register({{package}}); err != nil {
        l.Fatalln("registering", err)
    }
}

// Abot calls Run the first time a user interacts with a package
func (t *{{Package}}) Run(in *dt.Msg, resp *string) error {
    return t.FollowUp(in, resp)
}

// Abot calls FollowUp every subsequent time a user interacts with the
// package as long as the messages hit this package consecutively. As
// soon as Abot sends a message for this user to a different package,
// this package's Run function will be called the next it's triggered.
// This Run/FollowUp design allows us to reset a package's state when a
// user changes conversations.
func (t *{{Package}}) FollowUp(in *dt.Msg, resp *string) error {
    return nil
}
```

## Vocab handler

## State machine

## Advanced state machine features

### Tasks

### Branching conversations

### Jumping to specific states