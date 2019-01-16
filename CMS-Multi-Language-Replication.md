CMS multi-language replication creates localized content web pages for alternate languages when a new web page is created.

The solutions provided by Microsoft include a plugin assembly named `Adoxio.Xrm.Plugins` with a plugin step named `Adoxio.Xrm.Plugins.MultiLanguage.WebPagePlugin` - this plugin step is responsible for creating the localized content web page when the root web page is created.

This plugin only creates the localized content web page for the language that is denoted on the website record as the default language, and doesn't create web pages for any of the other supported languages related to the website.

We aren't able to do anything in this project to change this behavior because Microsoft controls the distribution of the plugin. To work around this limitation, it is necessary to create a workflow that creates the additional content web page record for the additional language(s).