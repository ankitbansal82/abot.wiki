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

    // Abot should route messages to this package that contain any
    // combination of the below words. The stems of the words below
    // are used, so you don't need to include duplicates (e.g. there's
    // no need to include both "stock" and "stocks"). Everything will
    // be lowercased as well, so there's no difference between "ETF"
    // and "etf".
    trigger := &nlp.StructuredInput{
        Commands: []string{"find", "show"},
        Objects: []string{"stocks", "portfolio", "etf"},
    }

    // Create the package setting its name, address, and trigger
    var err error
    p, err = pkg.NewPackage(pkgName, coreaddr, trigger)
    if err != nil {
        l.Fatalln("building", err)
    }

    // Notify Abot that the package has booted and is listening for
    // incoming user messages
    {{package}} := new({{Package}})
    if err = p.Register({{package}}); err != nil {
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

Currently packages must be open-source and available on Github to be pulled in by the package manager from your packages.json file. We intend to support additional hosting services as well as local packages and closed-source package binaries, but that's still on our roadmap. If you'd like to see that support added soon, we encourage you to contribute!

## Vocab handler

The vocab handler allows you to respond to specific Commands and Objects in user messages, so they're useful when you want to immediately perform some function as a response to a user's message. Vocab handlers alone allow you to replicate a great deal of a digital assistant's functionality, like Siri.

For example, let's have Abot check stocks for us. Given the triggers set above, Abot will call this package when a user says, "show me my portfolio" or "buy an ETF", but not "buy", "portfolio", or "show" by themselves. For a trigger to occur, it always requires a combination of Commands and Objects.

With that in mind, let's add a few vocab handlers to our package. We'll use the same package setup as before, showing only the lines that changed and the lines immediately before them to provide some context as to where these new lines go.

```go
func main() {
    ...
    p, err = pkg.NewPackage(...)
    if err != nil {
        l.Fatalln("building", err)
    }

    // Add vocab handlers to the package
    p.Vocab = dt.NewVocab(
        dt.VocabHandler{
            Fn: kwFindStocks,
            Trigger: &nlp.StructuredInput{
                Commands: []string{"find"},
                Objects: []string{"stocks", "etf"},
            },
        },
        dt.VocabHandler{
            Fn: kwShowPortfolio,
            Trigger: &nlp.StructuredInput{
                Commands: []string{"show"},
                Objects: []string{"stocks", "portfolio"},
            },
        },
    )
    ...
}

func (t *{{Package}}) FollowUp(in *dt.Msg, resp *string) error {
    *resp = p.Vocab.HandleKeywords(in)
    return nil
}

// This function will run whenever a user says "find stocks" or "find ETFs".
// In this case we expect a ticker symbol, e.g. "GOOG" or "AAPL", but the
// below implementation could easily be extended to remove that requirement.
func kwFindStocks(in *dt.Msg, _ int) (resp string) {
    // Perform some lookup. We'll leave the implementation of this
    // as an exercise to reader.
    var s *stock.Stock
    for _, obj := range in.StructuredInput.Objects {
        // Ticker symbols can be at most 5 letters long
        if len(obj) > 5 {
            continue
        }
        s = stock.Get(obj)
    }
    // In the case of no stock found, return an error message.
    // If you return an empty string, Abot will respond to the
    // user with confusion, like "I'm not sure what you mean."
    if s == nil {
        return "I couldn't find any stocks like that."
    }
    return s.Name + " is trading at " + s.Price
}

// This function will run whenever a user says "show stocks" or "show portfolio".
// Real packages should use more comprehensive triggers that contain more words.
func kwShowPortfolio(in dt.Msg, _ int) string {
    // Look up stocks here, again left as exercise to the reader
    s := stock.GetPortfolioForUser(in.User)
    return fmt.Sprintf("Your portfolio is doing %s, having moved %.2f today",
        s.Status, s.Movement)
}
```

## State machine

Packages use state machines to run users through some step-by-step process from beginning to end. For example, we might use a state machine to allow for buying stocks, where the states would be (simplified):

1. Ask the user which stock they'd like to purchase
1. Confirm how many shares they'd like to buy and at what price
1. Confirm you have the user's bank account or debit card on file.
1. Make the purchase, charging the card on file and notifying the user.

Doing this with a simple `switch` statement would be fine, but as packages and the states they control grow, a switch statement becomes unwieldy quickly. The state machine API described below is designed after our first-hand experience trying other solutions. We've built the easiest state machine we were able to for this specific problem domain.

### Setting up a state machine

Setting up a state machine involves adding several lines of code. It's important to note that a state machine and vocab handlers can exist side-by-side (and often do) within a package, but for brevity we will show a package that's been set up with an added state machine but no keyword handler.

```go
var db *sqlx.DB

func main() {
    ...
    rand.Seed(time.Now().UnixNano())

    var err error
    db, err = pkg.ConnectDB()
    if err != nil {
        l.Fatalln(err)
    }
    ...
}

func (t *{{Package}}) Run(in *dt.Msg, resp *string) error {
    sm := bootStateMachine(in)
    sm.Reset(in)
    return t.FollowUp(in, resp)
}

func (t *{{Package}}) FollowUp(in *dt.Msg, resp *string) error {
    sm := bootStateMachine(in)
    *resp = sm.Next(in)
    return nil
}

func bootStateMachine(in *dt.Msg) *dt.StateMachine {
    sm.NewStateMachine(pkgName)
    sm.SetDBConn(db)
    sm.SetLogger(l)
    sm.LoadState(in)

    // This can be used to clear out any additional memories from Abot
    // between runs.
    sm.SetOnReset(func(in *dt.Msg) {
        sm.SetMemory(in, "stock_selection", "")
        sm.SetMemory(in, "share_count", "")
        sm.SetMemory(in, "per_share_price", "")
    })
    sm.SetStates(
        []dt.State{
            {
                // OnEntry is only run once when the state is first entered.
                OnEntry: func(in *dt.Msg) (resp string) {
                    return "Which stock would you like to purchase"
                },
                // OnInput runs every time the user messages this Abot until
                // Complete returns true.
                OnInput: func(in *dt.Msg) {
                    var s *stock.Stock
                    for _, obj := range in.StructuredInput.Objects {
                        if len(obj) > 5 {
                            continue
                        }
                        s = stock.Get(obj)
                        if s != nil {
                            sm.SetMemory(in, "stock_selection", s)
                        }
                    }
                },
                Complete: func(in *dt.Msg) (complete bool, reasonForFailure string) {
                    if (sm.HasMemory(in, "stock_selection")) {
                        return true, ""
                    }
                    return false, "I couldn't find a stock matching your description. Could you give me the ticker symbol?"
                },
            },
            ...
        },
    )
    return sm
}
```

### Saving and retrieving memories

You saw a new API above called dt.Memory. This is a core component of Abot's library because it enables Abot to recall past transactions and selections within and across packages. It's a global key-value store, and it's shared across all packages for each user. Therefore if one package sets a `shipping_address` for a particular user, another package can just confirm that the `shipping_address` is still valid.

## Advanced state machine features

### Skipping by memory

### Tasks

### Branching conversations

### Jumping to specific states

## Package design

### Naming your package

### Handling errors