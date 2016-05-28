## Releases

* v0.1.0: March 15, 2016 ([Download](https://github.com/itsabot/abot/releases/tag/v0.1.0)) ([Change log](https://github.com/itsabot/abot/wiki/v0.1.0))


## Upcoming

### v0.2.0 - Shipping June 1, 2016

**Plugins:**

1. Stocks, price movement updates
1. Restaurant recommendations
1. Shopping lists
1. Sports scores, game updates
1. Driver: voice
1. [~~Driver: email~~](https://github.com/DaleWebb/mailgun)
1. [~~Weather~~](https://www.github.com/itsabot/plugin_weather)
1. [~~Reminders~~](https://www.github.com/itsabot/plugin_reminders)

**Front-end:**

1. [Abot website integration](https://github.com/DaleWebb/abot-widget) (JavaScript plugin to easily enable inline chat with Abot on the web)
1. ~~Improve styling of default Abot front-end~~

**Devops:**

1. [Write a one-line installer script](https://github.com/itsabot/abot/pull/47) in the form of `wget -O- https://www.itsabot.org/install.sh | sh`
1. ~~Write automated tests, use continuous integration for Abot core as well as all plugins indexed on itsabot.org.~~
    * ~~Run automated tests on plugins prior to indexing them for search on itsabot.org~~
    * ~~Ensure plugin.json exists and is valid~~
    * ~~Ensure that the plugin compiles, passes all tests, and has no warnings in `go vet`~~
    * ~~Mark any plugins using outdated APIs~~
1. ~~Improve itsabot.org/plugins page~~
1. ~~Set up Travis CI~~

**Core:**

1. ~~Admin: Training interface~~
1. ~~Fix Heroku deploys.~~
1. ~~Enable non-users to message Abot with onboarding only forced after completing a conversation.~~
1. ~~Add plugin search and installation to Abot itself.~~
1. ~~Build support for plugins to register to listen to events: Post-Receive (message comes in), Post-Processing, etc.~~
1. ~~Refactor handlers.json into core package to enable initRoutes for plugins in testing.~~
1. ~~Support plugins hosted off github~~
1. ~~Switch from Echo to httprouter~~
1. ~~Extend core to support additional use cases for these plugins, e.g. scheduled tasks~~

**Community:**

1. Design and launch mentorship program.
1. ~~Launch #abot-dev IRC channel.~~


### v0.3.0 - Shipping August 1, 2016

1. Explore ways to make plugin development possible without editing code directly (visual editor, flow charts)
1. Design and implement a user-preferences system enabling permanent global memory and learning over time across plugins
1. Cryptographically sign and verify plugins are from their original author (similar to Google Play Store).
1. Allow for Amazon Alexa-style trigger definitions (simply write out types of phrases that should act as triggers and have Abot break them down into Command/Object combinations)
1. Improve NER using a combination of hashmaps and n-gram Bayesian Classifiers with shared globally available models (or another approach). This should reduce false positives dramatically with a negligible increase in false negatives.
1. Evaluate ways to add context to messages in core/message, filling in pronouns (e.g. "him" -> "Jim"), timezones ("at 10" -> "10:00AM PST"), etc. with standardized forms for easy processing by plugins.
1. Expand Structured Input/NER to find Times, Places, and People in addition to Commands and Objects.
1. Handle multiple requests in the same message by detecting/splitting messages into multiple independent clauses
1. Expand the training interface
1. Admin: Add an optional human-fallback in the case a plugin can't resolve a user request
1. Add a visual install process similar to Wordpress to provision an admin account, walk through Abot
1. Expand triggers automatically to include similar words that users may use in requesting a plugin (not just synonyms), e.g. {"what"} -> {"what","how","show","tell"}
1. Expand confused responses based on the type of statement. Was it a question? "I'm not sure I understand what you're asking." Was it a statement? "I don't understand that."
1. Add in-place signed updates of the binary.
1. Improve tooling for plugin developers: generation/scaffolding, testing tools, feedback on plugin publishing if there's an error, and automatic alerts when breaking API changes occur included steps needed to fix those issues.
1. Implement tests throughout, including fuzz testing on core.

### v1.0.0 - Shipping December 1, 2016

1. Offer simple deployment and hosting options for Abots with pre-configured defaults
1. Provide automatic upgrades and one-click plugin installs through hosting solution with generated tests
1. Support pre-compiled, binary (closed-source) plugins
1. Build an online storefront at itsabot.org that allows charging for closed-source plugins on a monthly basis (similar to Heroku)
1. Build additional interfaces to make it easy to perform common tasks across multiple services using an API similar to Go's SQL drivers. Services could include ordering a car, having a courier make a delivery, etc.