# New WebDriver Pool

## Requirements
A fault-tolerant easy-to-use implementation of a WebDriver pool.

* Comprehensive API for reporting state
* Logging - just the right amount.
* Don't inject extra tracebacks into WebDriver errors (eg. Like the java tracebacks added by Selenium Grid).
* Create sensible messages about error conditions it knows about (eg. browser process down/stalled)
* Monitor all traffic?
* Closely monitor browser processes

## Existing Resources

* Selenium Grid
* WebDriver spec (intermediary nodes)

## Architecture Ideas
Just a brain dump of things that may or may not be good