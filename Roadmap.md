## v0.1

**Shipping March 16, 2016**

1. ~~Final touches, bugfixes, improvements~~
    * ~~Fix Heroku buildpack~~
    * ~~Run through Getting Started guide, ensure it's correct from beginning to end~~
1. ~~Split abot into smaller pieces: break off anything outside core into packages~~
1. ~~Migrate logging to `shared/logger`~~
1. ~~Move abotp, abotc into abot executable~~
1. ~~Split hard dependencies on external tools (e.g. Stripe, Twilio, SendGrid) into interfaces with optional plugin-based implementations (see golang's `pkg/database/sql` and the driver interface)~~
1. ~~Make Heroku buildpack to automatically deploy Abots~~
1. ~~Implement security throughout with HMAC, CSRF, etc.~~
1. ~~Break out training interface into a separate plugin~~
1. ~~Improve plugin manager to auto-sync plugins when downloaded~~
1. ~~Rename packages to plugins across abot and itsabot.org repos to prevent confusion with Go's concept of a package~~
1. ~~Build working admin interface similar to CPanel enabling plugins to offer admin tools in one central location (e.g. deep learning training tools, analytics, inventory monitoring, CRMs).~~
1. ~~Improve initial setup for developers (devops)~~
    * ~~Ensure Postgres is installed, migrate the database~~
    * ~~Create a local admin User account in the database, ask the user for their email, password~~
    * ~~Update bash exports to include required vars (ABOT_SECRET, etc.)~~
    * ~~Install Onboard plugin~~
1. ~~Fix itsabot.org to work in Safari~~
1. ~~Ensure metagolinter passes without key warnings.~~
1. ~~Ensure one simple plugin works from beginning to end along its "happy path." (https://github.com/itsabot/abot/plugin_weather)~~
1. ~~Improve inline (godoc) documentation~~
1. ~~Complete introductory developer guides~~

## v0.2

**Shipping June 1, 2016**

1. Refactor handlers.json into core package to enable initRoutes for plugins in testing.
1. Write a one-line installer script in the form of `wget -O- https://www.itsabot.org/install.sh | sh`
1. Write several "core" Abot plugins covering common use cases: ~~weather~~, stocks, restaurant recommendations, reminders, shopping lists
1. Write automated tests, use continuous integration for Abot core as well as all plugins indexed on itsabot.org.
1. Design automated plugin install and removal processes similar to but more effective than Wordpress
1. Enforce code standards, successful compilation for plugins indexed on itsabot.org
1. Support additional communication methods: email, web
1. Write plugins for lightweight performance monitoring, usage analytics, and error tracking with notifications
1. Distribute and share training efforts of the Abot community with opt-in centralized training
1. Support plugins hosted off github
1. Complete training plugin
    * Build output logs of all actions performed within the training interface to be consumed by a neural network
    * Design said neural network. Given some human input (e.g. "find someone to walk my dogs") output a log of actions to be performed
    * Write an interpreter for those logs, running functions with the correct args/params (probably want tests on this as well)
1. Enable non-users to message Abot with onboarding only forced after completing a conversation.
1. Add plugin search and installation to Abot itself.
1. Run automated tests on plugins prior to indexing them for search on itsabot.org. Ensure plugin.json exists and is valid, that the plugin uses a GLOCKFILE, and that the plugin compiles.
1. Add a deploy command to Abot, `abot deploy`
1. Build in support for plugins to register to listen to events: Post-Receive (message comes in), Post-Processing, Pre-Response, Post-Response, Post-{{handlerName}}. This enables easy and automatic integration with analytics plugins, training, etc.
1. Design and launch mentorship program.
1. Improve styling of default Abot front-end
1. ~~Set up Travis CI~~

## v0.3

**Shipping August 1, 2016**

1. Explore ways to make plugin development possible without editing code directly (visual editor, flow charts)
1. Design and implement a user-preferences system enabling permanent global memory and learning over time across plugins
1. Cryptographically sign and verify plugins are from their original author (similar to Google Play Store).
1. Allow for Amazon Alexa-style trigger definitions (simply write out types of phrases that should act as triggers and have Abot break them down into Command/Object combinations)
1. Improve NER using a combination of hashmaps and n-gram Bayesian Classifiers with shared globally available models (or another approach). This should reduce false positives dramatically with a negligible increase in false negatives.
1. Evaluate ways to add context to messages in core/message, filling in pronouns (e.g. "him" -> "Jim"), timezones ("at 10" -> "10:00AM PST"), etc. with standardized forms for easy processing by plugins.
1. Expand Structured Input/NER to find Times, Places, and People in addition to Commands and Objects.
1. Handle multiple requests in the same message by detecting/splitting messages into multiple independent clauses

## v1.0

**Shipping December 1, 2016**

1. Offer simple deployment and hosting options for Abots with pre-configured defaults
1. Provide automatic upgrades and plugin installs through hosting solution with generated tests
1. Support pre-compiled, binary (closed-source) plugins
1. Build an online storefront at itsabot.org that allows charging for closed-source plugins on a monthly basis (similar to Heroku)
1. Build additional interfaces to make it easy to perform common tasks across multiple services using an API similar to Go's SQL drivers. Services could include ordering a car, having a courier make a delivery, etc.