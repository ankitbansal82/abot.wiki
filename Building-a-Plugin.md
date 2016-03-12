Plugins provide the functionality of Abot. Whether you want to support a new
conversation topic, or drive the user to make a purchase, you'll probably want
to build a plugin.

Before you start, you should search for existing plugins on
[itsabot.org/plugins](https://www.itsabot.org/plugins), as it's possible
someone in the community has already built what you're setting out to do. Add
whatever plugin you need there to your `plugins.json` file and run `abot plugin
install` to pull it in. Be sure to follow its README for instructions on
integrating the plugin too, as some plugins require some minor code changes to
use.

If you can't find a relevant plugin on
[itsabot.org/plugins](https://www.itsabot.org/plugins), then you'll want to
build a plugin. This guide will walk you through the basic components of
plugins and show you how to achieve advanced features like branching
conversations easily.

## Plugin basics

Plugins consist of the following three parts:

1. **Plugin setup:** Allows for communication between the plugin and Abot.
1. **Vocab handler:** Triggers functions when specific Commands and Objects
are used, like "checkout" or "see cart"
1. **State machine:** Run the user through a multi-step process, like adding
items to a cart, collecting credit card details, and purchasing the items

All plugins have a setup section, and most plugins will have both vocab
handlers and a state machine.

## Plugin setup

Plugins are individual processes that run completely independently of Abot.
This design allows your plugins to run on any server, or, with some minor
modifications, enables you to host plugins that can be used by multiple Abots.

Plugins communicate with Abot using RPC, which is an alternative to HTTP. We
chose RPC because it:
* Allows for faster (and therefore more scalable) communication between Abot and
its plugins, since RPC has lower overhead than HTTP.
* Enforces that plugins use Go since we use a Go-specific encoding called gob.
When all plugins are written in the same language, using and building upon
shared plugins is easier.
* Ensures plugins all look similar to one another. It should be easy for someone
who's written several plugins to look at another developer's plugin and
instantly understand what's going on. Here the lack of flexibility in an RPC API
is an advantage.

Plugins all share the basic structure below. Wherever you see **{{Plugin}}**
you should substitute your own plugin name in camel-case with the first letter
in uppercase. In the case of **{{plugin}}** (with a lowercase 'p'), substitute
your plugin name in camel-case with the first letter lowercase.

```go
plugin main

import "github.com/itsabot/abot/shared/log"

type {{Plugin}} string

var p *pkg.Pkg
var l *log.Logger

const pkgName string = {{plugin}}

func main() {
    // Enable communication with Abot's core
    var coreaddr string
    flag.StringVar(&coreaddr, "coreaddr", "",
        "Port used to communicate with Abot.")
    flag.Parse()

    // Ensure logs have the same format across all plugins
    l = log.New(pkgName)
    l.SetDebug(true)

    // Randomize the seed in case we generate randomized answers (e.g. "hey" vs
    // "hello")
    rand.Seed(time.Now().UnixNano())

    // Abot should route messages to this plugin that contain any combination
    // of the below words. The stems of the words below are used, so you don't
    // need to include duplicates (e.g. there's no need to include both "stock"
    // and "stocks"). Everything will be lowercased as well, so there's no
    // difference between "ETF" and "etf".
    trigger := &nlp.StructuredInput{
        Commands: []string{"find", "show"},
        Objects: []string{"stocks", "portfolio", "etf"},
    }

    // Create the plugin setting its name, address, and trigger
    var err error
    p, err = pkg.NewPlugin(pkgName, coreaddr, trigger)
    if err != nil {
        l.Fatalln("building", err)
    }

    // Notify Abot that the plugin has booted and is listening for incoming
    // user messages
    {{plugin}} := new({{Plugin}})
    if err = p.Register({{plugin}}); err != nil {
        l.Fatalln("registering", err)
    }
}

// Abot calls Run the first time a user interacts with a plugin
func (t *{{Plugin}}) Run(in *dt.Msg, resp *string) error {
    return t.FollowUp(in, resp)
}

// Abot calls FollowUp every subsequent time a user interacts with the plugin
// as long as the messages hit this plugin consecutively. As soon as Abot sends
// a message for this user to a different plugin, this plugin's Run function
// will be called the next it's triggered.  This Run/FollowUp design allows us
// to reset a plugin's state when a user changes conversations.
func (t *{{Plugin}}) FollowUp(in *dt.Msg, resp *string) error {
    return nil
}
```

Currently plugins must be open-source and available on Github to be pulled in
by the plugin manager from your plugins.json file. We intend to support
additional hosting services as well as local plugins and closed-source plugin
binaries, but that's still on our roadmap. If you'd like to see that support
added soon, we encourage you to contribute!

## Vocab handler

The vocab handler allows you to respond to specific Commands and Objects in
user messages, so they're useful when you want to immediately perform some
function as a response to a user's message. Vocab handlers alone allow you to
replicate a great deal of a digital assistant's functionality, like Siri.

For example, let's have Abot check stocks for us. Given the triggers set above,
Abot will call this plugin when a user says, "show me my portfolio" or "buy an
ETF", but not "buy", "portfolio", or "show" by themselves. For a trigger to
occur, it always requires a combination of Commands and Objects.

With that in mind, let's add a few vocab handlers to our plugin. We'll use the
same plugin setup as before, showing only the lines that changed and the lines
immediately before them to provide some context as to where these new lines go.

```go
func main() {
    ...
    p, err = pkg.NewPlugin(...)
    if err != nil {
        l.Fatalln("building", err)
    }

    // Add vocab handlers to the plugin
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

func (t *{{Plugin}}) FollowUp(in *dt.Msg, resp *string) error {
    *resp = p.Vocab.HandleKeywords(in)
    return nil
}

// This function will run whenever a user says "find stocks" or "find ETFs".
// In this case we expect a ticker symbol, e.g. "GOOG" or "AAPL", but the below
// implementation could easily be extended to remove that requirement.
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
// Real plugins should use more comprehensive triggers that contain more words.
func kwShowPortfolio(in dt.Msg, _ int) string {
    // Look up stocks here, again left as exercise to the reader
    s := stock.GetPortfolioForUser(in.User)
    return fmt.Sprintf("Your portfolio is doing %s, having moved %.2f today",
        s.Status, s.Movement)
}
```

## State machine

Plugins use state machines to run users through some step-by-step process from
beginning to end. For example, we might use a state machine to allow for buying
stocks, where the states would be (simplified):

1. Ask the user which stock they'd like to purchase
1. Confirm how many shares they'd like to buy and at what price
1. Confirm you have the user's bank account or debit card on file.
1. Make the purchase, charging the card on file and notifying the user.

Doing this with a simple `switch` statement would be fine, but as plugins and
the states they control grow, a switch statement becomes unwieldy quickly. The
state machine API described below is designed after our first-hand experience
trying other solutions. We've built the easiest state machine we were able to
for this specific problem domain.

### Setting up a state machine

Setting up a state machine involves adding several lines of code. It's
important to note that a state machine and vocab handlers can exist
side-by-side (and often do) within a plugin, but for brevity we will show a
plugin that's been set up with an added state machine but no keyword handler.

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

func (t *{{Plugin}}) Run(in *dt.Msg, resp *string) error {
    sm := bootStateMachine(in)
    sm.Reset(in)
    return t.FollowUp(in, resp)
}

func (t *{{Plugin}}) FollowUp(in *dt.Msg, resp *string) error {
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

You saw a new API above called dt.Memory. This is a core component of Abot's
library because it enables Abot to recall past transactions and selections
within and across plugins. It's a global key-value store, and it's shared
across all plugins for each user. Therefore if one plugin sets a
`shipping_address` for a particular user, another plugin can just confirm that
the `shipping_address` is still valid.

## Advanced state machine features

### Skip if Complete

Sometimes you only need to ask a user something once, not everytime they start
using a plugin. For example, if I needed to know a user's name, I should only
need to ask once. We can achieve this using SkipIfComplete like so:

```go
// Within your states
{
	SkipIfComplete: true,
	OnEntry: func(in *dt.Msg) string {
		return "What's your name?"
	},
	OnInput: func(in *dt.Msg) {
		name := extractName(in) // Build this function.
		sm.SetMemory(in, "name", name)
	},
	Complete: func(in *dt.Msg) (bool, string) {
		return sm.HasMemory(in, "name"), ""
	},
}
```

If set to true, the state machine will first check if the state is complete (in
the above case, if Abot has any memory of "name." If it does, then this state is
skipped entirely.

### Tasks

Often you'll want to perform some pretty common task in Abot, like
requesting a user's shipping address or payment information. Tasks make common
requests easy. Simply add one of the predefined
[request types](https://godoc.org/github.com/itsabot/abot/shared/task#Type) to
your states, and Abot will request the information from the user without any
further work on your part.

Let's take a look at how it works.

```go
{
	sm.SetStates(
		[]dt.State{
			{
				// your states here
			},
		}
		task.New(sm, task.RequestAddress, "shipping_address"),
		[]dt.State{
			{
				// your states here
			},
		}
	)
}
```

Note that the label we give our task (here "shipping_address") allows us to
jump to that task as described in the section on
[jumping to specific states](https://github.com/itsabot/abot/wiki/Building-a-Plugin#jumping-to-specific-states).
Finally you can see by
[the documentation for task.New()](https://godoc.org/github.com/itsabot/abot/shared/task#New)
that it's just returning
another predefined []dt.State{}, one designed to do whatever task needs doing.
Have a great idea for a task?
[Suggest we build it](https://groups.google.com/forum/#!forum/abot-discussion),
or [contribute one yourself!](https://github.com/itsabot/abot/wiki/How-to-Contribute)

### Branching conversations

Branching conversations are useful when you're trying to take the user down one
of multiple conversation paths. It's like a "choose your own adventure" book,
where a user's answer to an early question may lead to one of multiple
outcomes.

For example, if we wanted to build a plugin to allow purchasing various
categories of items, we might want to ask different questions if the customer
wants to buy a chair or a sofa. Doing this involves a branching conversation,
and Abot's state machine API makes it easy to do that. Let's take a look at an
example:

```go
// start is our collection of states that are independent of the others.
var start = []dt.State{
	{
		OnEntry: func(in *dt.Msg) string {
			return "Are you looking to buy a chair or a sofa?"
		}, OnInput: func(in *dt.Msg) {
			chair := extractChair(in) // Build this function
			if chair != nil {
				sm.SetMemory(in, "pickedProduct", "sofa")
				return
			}
			sofa := extractSofa(in) // Build this function
			if sofa != nil {
				sm.SetMemory(in, "pickedProduct", "chair")
			}
		},
		Complete: func(in *dt.Msg) (bool, string) {
			return sm.HasMemory(in, "pickedProduct"), ""
		},
	},
}

// First we define our two branches. buyChair is branch one.
var buyChair = []dt.State{
	{
		OnEntry: func(in *dt.Msg) string {
			return "Ok. What kind of chair are you looking for? You "
		}, OnInput: func(in *dt.Msg) {
			chairType := extractChairType(in) // Build this function
			if chairType != nil {
				sm.SetMemory(in, "chair_type", "")
			}
		},
		Complete: func(in *dt.Msg) (bool, string) {
			return sm.HasMemory(in, "chair_type"), ""
		},
	},
	// more chair-specific tasks here
}

// And buySofa is branch two.
var buySofa = []dt.State{
	{
		OnEntry: func(in *dt.Msg) string {
			return "Are you looking for a sectional?"
		}, OnInput: func(in *dt.Msg) {
			sofaType := extractSofaType(in) // Build this function
			if sofaType != nil {
				sm.SetMemory(in, "sofa_type", "")
			}
		},
		Complete: func(in *dt.Msg) (bool, string) {
			return sm.HasMemory(in, "sofa_type"), ""
		},
	},
	// more sofa-specific tasks here
}

// Run will retrieve and reset our state machine before passing it to FollowUp.
// Nothing unusual here.
func (t *Settings) Run(in *dt.Msg, resp *string) error {
	sm := bootStateMachine(in)
	sm.Reset(in)
	return FollowUp(in, resp)
}

// FollowUp here will handle keywords, then if none of the keywords match, it
// will pass the user's input to the state machine. The state machine will set
// the conversation branch based on the "pickedProduct" in memory.
func (t *Settings) FollowUp(in *dt.Msg, resp *string) error {
	*resp = p.Vocab.HandleKeywords(in)
	if len(*resp) > 0 {
		return nil
	}
	sm := bootStateMachine(in)
	state := sm.GetMemory(in, "pickedProduct").String()
	switch state {
	case "":
		sm.SetStates(start)
	case "chair":
		sm.SetStates(buyChair)
	case "sofa":
		sm.SetStates(buySofa)
	default:
		l.Debug("could not recognize state", state)
		sm.SetStates(start)
	}
	*resp = sm.Next(in)
	return nil
}

// bootStateMachine is a shortcut that prevents us from repeating the code in
// two places.
func bootStateMachine(in *dt.Msg) *dt.StateMachine {
	sm := dt.NewStateMachine(pkgName)
	sm.SetDBConn(db)
	sm.SetLogger(l)
	sm.LoadState(in)
	return sm
}

```

### Jumping to specific states

It may not make sense to send the user through required step after step if they
can jump to the end. For instance, a user may want to skip product selection
and jump straight to checkout. To do this, we use `sm.SetState()`.

SetState() will jump as closely to the desired state as possible--it'll stop
when it reaches any state between the current state and the desired state where
Complete != true. Thus you can handle a jump to checkout while still being
certain that the user has items in their cart.

Let's take a look at an example where we allow a user to jump from product
selection to checkout if and only if that user has items in his or her cart.

```go
{
	OnEntry: func(in *dt.Msg) string {
		return "Which car interests you, Mr. Bond?"
	},
	OnInput: func(in *dt.Msg) {
		car := extractCar(in) // Write this function
		if car != nil {
			sm.SetMemory(in, "selected_car", car)
		}
	},
	Complete: func(in *dt.Msg) (bool, string) {
		return sm.HasMemory(in, "selected_car")
	},
},
{
	Label: "checkout",
	OnEntry: func(in *dt.Msg) string {
		return "Ok, let's checkout. I'll just need to confirm some information."
	},
	OnInput: func(in *dt.Msg) {
		// Authorize user and confirm payment
		if () {
		}
	},
	Complete: func(in *dt.Msg) (bool, string) {
		return sm.HasMemory(in, "purchase_complete")
	},
},
```

Then we'll modify our Vocab Handler to support a checkout trigger.

```go
dt.VocabHandler{
	Fn: kwCheckout,
	WordType: "Command",
	Words: []string{"checkout", "check out", "done", "ready", "ship"},
},
```

Then we'll enable our user to jump to the labeled state as follows:

```go
func kwCheckout(in *dt.Msg, _ int) string {
	return sm.SetState(in, "checkout")
}
```

Notice that SetState returns a string. This enables us to immediately return the
correct state machine response given the user's completed states and where we'd
like for the user to be.

Finally we'll update our sm.Reset function wherever we build our state machine.
We need to be sure we're starting from a clean slate, so wipe any memories
before the user leaves like so:

```go
sm.SetOnReset(func(in *dt.Msg) {
	sm.SetMemory("selected_car", nil)
	sm.SetMemory("purchase_complete", nil)
})
```

### Combining state machines with vocab handlers

Using a state machine with a vocab handler is simple. For pretty natural
behavior for users, implement the following pattern:

```go
func (t *Purchase) Run(in *dt.Msg, resp *string) error {
	sm.Reset(in)
	return t.FollowUp(in, resp)
}

func (t *Purchase) FollowUp(in *dt.Msg, resp *string) error {
	*resp = p.Vocab.HandleKeywords(in)
	// If the response from our keyword handler is empty, we'll attempt to
	// get a response from the state machine. If the keyword handler
	// returned a sentence (meaning it worked), we'll pass that back to the
	// user without touching the state machine on that request. This enables
	// you to e.g. allow a user to jump straight to checkout.
	if len(*resp) == 0 {
		*resp = sm.Next(in)
	}
	return nil
}
```

## Plugin design

### Naming your plugin

Plugins must have unique names which are enforced by itsabot.org. Names and
other plugin customizations are defined in the
[plugin.json spec](https://github.com/itsabot/abot/wiki/plugin.json-Spec).

### Handling errors

Plugins always respond to Abot with a string. If a plugin sets the value of
`*resp` in Run() or FollowUp(), that exact response will be returned to the user.

Notice that there's no way to bubble an error up to the main Abot function. Any
errors encountered by a plugin must be logged and handled internally, and the
plugin should reply to the user with a humanized explaination of what went
wrong. It's important to provide the user actionable feedback as to how the
problem can be corrected whenever possible, and every effort should be made to
prevent cryptic errors from being presented to the user.

**Do:**	It looks like I couldn't reach the weather service. We should try again later.

**Don't:** Err 404. Page not found.
