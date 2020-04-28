# Using this app in production I would:
> **NOT allow** users to connect to any API domain they want to (I would set that within the .env config and build it into the app). The code makes use of the 'new Function()' javascript method so we can dynamically work with our API data without the need to hard-code the data forms into the front-end app. This app is more of a framework for working with API data to allow more flexibility when changes are made to the data API.
****
> Use OAuth2 or similar data API tokens to talk to the data server.