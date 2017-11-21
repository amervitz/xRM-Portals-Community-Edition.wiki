The default configuration for exception handling is to only display the details of an exception in the web browser when viewing the website from the local machine the website is hosted on. To see the exception information from a remote server in a development scenario, change the `customErrors` element's `mode` from `RemoteOnly` to `Off` in the Web.config file. For example,

Original:
```xml
<customErrors mode="RemoteOnly" redirectMode="ResponseRewrite">
```
Updated:
```xml
<customErrors mode="Off" redirectMode="ResponseRewrite">
```