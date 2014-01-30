As at 31 Jan 2014

# 4.x Planned changes:
* The Enhancement is changing for performance and in order to simplify stateless updates and Embedded bean handling
* Stateless updates will be refactored and API simplified
* Embedded beans 
* Support for ConcurrencyMode.ALL is dropped so if you don't have a version property there will be no optimistic concurrency checking
* Review L2 cache internals (for Embedded beans especially)

# Maybe nice:
* Potential to use JSON Streaming API
* Better integration with Jackson (external JSON tools)
* Support direct JSON output from SqlQuery

# General Changes
* BUGS: Move bugs all over to the built in githuh issue tracker
* DOCS: Move documentation to Github Wiki (and Wikibooks perhaps)?

# Main changes in 3.3.1
* Refactoring of lazy loading
* Fixing issue in Connection pool (Azure cloud deployment)
* New API for gathering/monitoring query execution statistics

# Main changes in 3.2.1
* Change to use SLF4J API (from java util Logging)
* Refactor / simplify transaction logging to just use SLF4J
* Remove support for "Dynamic Subclass Generation" (ie. Must use enhancement)
* Merge API and Server into a single artifact
* Add support for EbeanServer#shutdown() 