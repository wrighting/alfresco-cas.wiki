#Filter Configuration#

The CAS filters are defined by editing the Share web.xml file (and Repo web.xml although that may not be necessary depending on whether you want to enable SSO access to the repo or if the share proxy access is sufficient).

A better solution would be to use a web-fragment.xml file (e.g. in filtered/META-INF) and this does work to some extent however there is one problem.

The problem is that the CAS filters need to be applied before the Alfresco filters or deep linking won't work i.e. if you link to a URL within Share and have to login first then you will not be taken to the correct URL after logging in, if you use the web-fragment then those filter will be applied after the Alfresco filters.

This wouldn't be difficult to remedy, as the order of web-fragments can be defined, but would require some refactoring of the authentication components in Share (and Repo).

