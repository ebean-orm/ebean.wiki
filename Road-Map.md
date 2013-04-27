# Near term desired changes:
* Rob: Now that users must use Enhancement there are some improvements that can be made there which could simplify some aspects (loaded/changed properties) which would in turn simplify code for 'stateless update'
* PULL Requests: Catch up with all pull requests (I know there are more coming)

# Maybe nice:
* Support direct JSON output from SqlQuery

# Code that needs some love/attention:
* The SqlQuery internals could be better/faster
* L2 cache internals for Embedded beans

# General Changes
* BUGS: Move bugs all over to the built in githuh issue tracker
* DOCS: Move documentation to Github Wiki (and Wikibooks perhaps)?

# Changes in 3.2.1
* Change to use SLF4J API (from java util Logging)
* Refactor / simplify transaction logging to just use SLF4J
* Remove support for "Dynamic Subclass Generation" (ie. Must use enhancement)
* Merge API and Server into a single artifact
* Add support for EbeanServer#shutdown()
* Pull request  