1. Split abot into smaller pieces: break off anything outside core into packages.
1. Improve inline (godoc) documentation
1. Complete introductory developer guides
1. Fix training interface UI
1. Split hard dependencies on external tools (e.g. Stripe, Twilio, SendGrid) into interfaces with optional package-based implementations (see golang's `pkg/database/sql` and the driver interface)
1. Improve initial setup for developers (devops)
1. Implement security throughout with HMAC, CSRF, etc.
1. Build output logs of all actions performed within the training interface to be consumed by a neural network
1. Design said neural network. Given some human input (e.g. "find someone to walk my dogs") output a log of actions to be performed.
1. Write an interpreter for those logs, running functions with the correct args/params (probably want tests on this as well)
1. Implement Performance monitoring via Go.