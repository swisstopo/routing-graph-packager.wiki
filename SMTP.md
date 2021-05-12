# SMTP

The app will notify a user when a graph package was successfully created or failed to create.

For this to work, you'll have to configure the SMTP environment variables, see the [Configuration list](https://github.com/gis-ops/routing-graph-packager/wiki/Configuration#complete-list). Ideally, you set up a dedicated email account for the notifier.

**Note**, some email providers consider this usage as "less secure" (which it is) and you'll have to create app-specific authentication tokens and/or 2-Factor verification (e.g. Gmail needs you to enable both).
