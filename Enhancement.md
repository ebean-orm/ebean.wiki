# No Subclassing from version 3.2 onwards
From EbeanORM version 3.2 onwards 'Dynamic Proxies/Dynamic Subclasses' are no longer supported. You must use enhancement. This change was done in order to simplify EbeanORM removing some added complexities in supporting 'Dynamic Proxies/Dynamic Subclasses'.

# avaje-agentloader
Refer to https://github.com/avaje-common/avaje-agentloader
You can use the avaje-agentloader to load the EbeanORM agent to a running process. What this means is that you can use this in the bootup process of your TestCases and/or application bootup to in order to do the EbeanORM enhancement as an alternative to specifying the agent on the command line or using build time enhancement via maven or ant.

# Command line java agent
You can use the standard command line mechanism to specify the EbeanORM java agent when starting the java process.

# Maven build time enhancement


# Ant build time enhancement



 
