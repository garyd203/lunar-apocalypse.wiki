# New WebDriver Pool

## Requirements
A fault-tolerant easy-to-use implementation of a WebDriver pool.

* Comprehensive API for reporting state
* New API for creating webdriver sessions (adapt the relevant parts of WebDriver, or just start from scratch?). problems with existing API
    - Client needs to select the endpoint/port before POST'ing to create a new session.
    - Capabilities are vague (this is just documentation)
* Logging - just the right amount.
* Don't inject extra tracebacks into WebDriver errors (eg. Like the java tracebacks added by Selenium Grid nodes).
* Create sensible messages about error conditions it knows about (eg. browser process down/stalled)
* Monitor all traffic?
* Closely monitor browser processes and respond quickly

## Existing Resources

* Selenium Grid
* WebDriver spec (intermediary nodes)

## Architecture Ideas
Just a brain dump of things that may or may not be any good

* new system to create a session, independent of webdriver API. redirect to communicate directly with the real remote webdriver instance.
* new port per live session/ segregate by ports
* want to monitor traffic - standard firewall implementation to spy on traffic for live sessions
* Completely decentralised service. One instance per machine. Decentralised network topology (no central node), automatically re-balanced when necessary
* Use DB for definitive storage. Dump some crucial config out to a read-only file for information purposes only (easier to read than a DB). ?

Automate as much configuration as possible.
* Connection to other instances, and coordination with them,  exchange of state, etc 
* finding installed and supported browsers on machine, downloading new driver's as necessary.
* Sensible defaults for browser configuration .
* managing load on machine - number of browsers, etc
* store state and cached config for fast initialisation on next startup

What is the value add compared to selenium?
* Increased reliability and robustness
* Ease of use. Low configuration
* Decouple pool API/implementation from WebDriver API
* A new implementation with a different approach to see if it provides  abetter outcome.

## Technology

* Language: Python **3**
* unit tests and integration tests
* test runner: py.test? attest??
* Twisted?
* basic message queue for inter-node communication?
* in-memory db: sqlite/mongo/etc. must be transactional, relational
