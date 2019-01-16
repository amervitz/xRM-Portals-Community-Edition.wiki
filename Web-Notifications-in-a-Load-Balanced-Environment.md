Cache invalidation in a load balanced environment has to be configured accordingly based on the hosting environment.

When hosting with Azure web apps, the invalidation across multiple instances is handled automatically. There is a portal bus cache invalidation feature that detects that the code is executing in an Azure web app, and upon one of the web apps receiving the web notification request from the Dynamics 365 web notification functionality, the receiving website write files to the file system in the App_Data folder to propagate cache invalidation messages to other instances of the web app that detect changes form the same folder.

When hosting in any other type of hosting environment, a web notification URL needs to be configured for each web server via its own URL that the CRM server can connect to. In a DMZ scenario, the web notification URL of each website does not have to be externally accessible, however each website URL must be accessible within the internal network by the CRM server.

