# Goal

A fault-tolerant, easy-to-use, distributed resource pool of lazily-instantiated, WebDriver-compatible browser instances.

# Rationale

What is the value add compared to Selenium Grid?
* Increased reliability and robustness
* Ease of use. Low configuration required (due to sensible defaults + automatically determined configuration)
* Decouple pool API/implementation from WebDriver API
* Try a different approach and an independent implementation to see if it provides a better outcome.

# Terminology

* WebDriver: See the [W3C WebDriver specification](http://www.w3.org/TR/webdriver/)
* WebDriver Session: A WebDriver session representing a live browser instance implementing some version of the WebDriver protocol.
* Pool Session (rename to avoid confusion): A wrapper around a WebDriver Session, with additional metadata and management information.
* Pool Node: A service on a specific machine.
* Pool: A collection of at least one Pool Node that are connected. 

# Requirements

* Comprehensive API for reporting session state
* New API for creating webdriver sessions (adapt the relevant parts of WebDriver, or just start from scratch?). problems with existing API include
    - Client needs to select the endpoint/port before POST'ing to create a new session.
    - Capabilities are vague (this is just documentation)
    - Coupling to WebDriver API is unnecessary
* Logging - just the right amount.
    - don't drown in unnecessarily repeated exceptions
    - do log state changes
    - do log requests
    - don;t 
* Don't inject extra tracebacks into WebDriver errors (eg. Like the java tracebacks added by Selenium Grid nodes).
* Create sensible messages about error conditions it knows about (eg. browser process down/stalled)
* Monitor all traffic?
* Closely monitor browser processes and respond quickly

# Existing Resources

* Selenium Grid
* WebDriver spec (intermediary nodes)

# Architecture Ideas
Just a brain dump of things that may or may not be any good

* new system to create a session, independent of webdriver API. redirect to communicate directly with the real remote webdriver instance.
* new port per live session/ segregate by ports
* want to monitor traffic - standard firewall implementation to spy on traffic for live sessions
* Completely decentralised service. One instance per machine. Decentralised network topology (no central node), automatically re-balanced when necessary
* Use DB for definitive storage. Dump some crucial config out to a read-only file for information purposes only (easier to read than a DB). ?
* Authentication (?)
    - user licencing model

Automate as much configuration as possible.
* Connection to other instances, and coordination with them,  exchange of state, etc 
* finding installed and supported browsers on machine, downloading new driver's as necessary.
* Sensible defaults for browser configuration .
* managing load on machine - number of browsers, etc
* store state and cached config for fast initialisation on next startup

Characteristics of the network of nodes
* One node instance per machine.
* network of nodes on multiple machines.
* Completely decentralised service. A session could be hosted on any node, and you can contact any node for information about the whole network or to access a session.
* Nodes automatically detect and connect with each other.
    - listen for webdriver traffic on TCP
    - spit out UDP packets for other nodes to respond to
* Policies for how to form the node network. Limits on IP/domain, network distance, etc.
* Nodes connect to a limited set of other arbitrarily selected nodes. Can re-balance the network if necessary if it becomes a weird topology.
* Automatically detect when a connected node leaves the network, and self-heal.
* Decentralised network topology (no central node), automatically re-balanced when necessary
* Need to do some research on how to do this well, what structures/algorithms would work well.
* Firewalls. ugh!
* Beware - this kind of thing looks fun, and kinda useful,m but is a strong distraction from the core goal.

# Technology

* Language: Python **3**
* unit tests and integration tests
* test runner: py.test? attest??
* Twisted?
* basic message queue for inter-node communication?
* in-memory db: sqlite/mongo/etc. must be transactional, relational
* Need some node network tools/algorithms
