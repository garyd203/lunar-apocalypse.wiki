# Pain Points

* Selenium Grid flakiness in managing browser processes
* Selenium Grid flakiness in getting new browser processes.
* Difficulty/ambiguity configuring selenium grid nodes
* Difficulty managing selenium grid on MS Windows
* Java tracebacks when calling remote webdriver
* Behaviour of remote webdriver depends on version of selenium library installed for selenium grid. There shouldn't be any connection there!

# Potential Tasks

* salt/ansible/etc. scripts for creating a selenium grid hub and node
* pre-canned scripts for integration with log watcher (is this trivial?)
* new frontends for grid management/state
* [[fresh implementation of a WebDriver intermediary node|New-WebDriver-Pool]] in Python. Consider a new architecture (eg. contact hub to get webdriver session, then  contact browser directly thereafter. WebDriver sessions continue to be managed explicitly, with idle sessions cleaned up magically)

# Due Diligence

* understand existing selenium grid architecture
* what functionality is available from other 3rd party WebDriver pools? How free are they?
