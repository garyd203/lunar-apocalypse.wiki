# Functionality Required

Pool Sessions
* Create new WebDriver Session. Params
    - browser type
    - browser version
    - classic Selenium options, [document the known ones, but feel free to just pass them through to WebDriver?].
    - only allow session to be created on this node.
    - (optional, but recommended) client-specific metadata about the caller, as a JSON dict (single level?). This can be used in a installation-specific manner to search for particular usages, log context-specific information, debug broken/stalled sessions, etc.
* Get info on a specific Pool/WebDriver Session
* Close Pool/WebDriver session (The WebDriver Session can also be closed directly, and the Pool will detect and clean up the Pool Session)

Pool Node
* List live sessions on Pool Node

Pool
* List live sessions in the Pool
* List Pool Nodes
* List network topology of Pool Nodes